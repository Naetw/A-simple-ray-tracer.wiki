# System Architecture

> This page describes the system architecture and some background or detailed information of code.

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/system-architecture.png]]

A-simple-ray-tracer is basically built on top of 3 different core modules - `Hittable` (base class of object), `Material`, and `Camera`.

How is the image rendered? Let's go through each module of the system architecture in the top-down manner.

## Camera

### What is ray tracing?

To know why we need a virtual camera to render an image and how it works, we need to have a basic grasp of [ray tracing](https://www.wikiwand.com/en/Ray_tracing_(graphics)).

Ray tracing is a rendering technique for generating an image by tracing the path of light and simulating the effects of its encounters with virtual objects (e.g., reflection, refraction).

What does tracing the path of light mean? Why we need that?

To answer these, we have to understand the difficulty of simulating a real camera.

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/a-real-camera.png]]

A real camera contains:

- An aperture which controls how many rays can pass into the camera
- A lens which bends the coming rays so that they can focus on the image sensors
- Image sensors which takes in rays for image rendering

So, if we want to simulate a real camera which takes in light rays and generate an image, we have to simulate the process of light -> objects -> camera -> image.

There's a BIG issue here: there are infinite rays coming from the light source. We won't be able to follow all of them to render an image.

And actually, we don't need to.

Although there're infinite rays emitted from the light source, most of them will NEVER reach the camera (dotted line):

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/a-real-camera-with-light-rays.png]]

For the rays that never reach the camera, the effort tracing them is wasted. We can only trace rays that are *guaranteed* to reach the camera. The neat trick to do so is looking at the process *backwards*. We trace rays backwards, starting from the camera and passing through the lens and the aperture on its way out into the scene (outside the camera). The two rays, traced from light and traced from camera will be identical, except for the direction.

> More detailed explanation can be found at [here](http://wwwx.cs.unc.edu/~rademach/xroads-RT/RTarticle.html).

In summary, we implement a class `Camera` which applies ray tracing to simulate a real camera, but in a reverse direction.

### Ray tracing in (virtual) Camera

Before presenting the following description, we should have the mapping of component between a real camera and a virtual camera.

A real camera needs image sensors onto which the scene is projected and recorded, in computer graphics a virtual camera have a view window on which it draw the scene.

The difference is that while in a real cameras the image sensors is placed *behind* the aperture, in a virtual cameras the view window is in *front* of the aperture (we can think of it's outside the camera). (we'll talk about the reason for the difference later) So the color of each point on image sensors is caused by light rays that pass through the aperture and reach the image sensors, while in computer graphics each pixel of the final image is caused by simulated light rays that hit the view window on its path outward the object.

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/comparison-bt-real-n-virtual-camera.png]]

Now we know that class `Camera` is the core of a ray tracer since it's responsible for sending out rays to the scene. Following is a geometric illustration of what class `Camera` does for rendering an image:

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/step-by-step-of-rendering.png]]

The involved steps are:

1. Determine the position of the virtual camera, the looking direction and size of view window
2. Erect a plane based on the parameters in Step 1 between objects in scene and the virtual camera. This is a view window through which to pass the rays
3. Construct rays from the camera to the pixel on view window
4. Determine which object each ray intersects and compute the color for that intersection point (reflection and refraction involve)

### Antialiasing

When a real camera takes a picture, there are usually no jaggies along edges because the edge pixels are a blend of some foreground and some background. To remove jaggies, we average a bunch of samples inside each pixel.

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/samples-in-pixel.png]]

- The number of samples inside each pixel is determined in the constructor of class `Camera`
    - In the case above, 4 samples per pixel
    ```cpp
    Camera::Camera(const Point3 &origin, const Point3 &look_at,
               /* some parameters */
               const uint32_t samples_per_pixel, const uint32_t max_depth)
    : m_origin(origin), m_lens_radius(aperture / 2),
      m_samples_per_pixel(samples_per_pixel), m_max_depth(max_depth) {
      // ...
    }
    ```
- The colors of these 4 rays are then averaged and the result of it would be the final color of this pixel
   ```cpp
   for (uint32_t s = 0; s < m_samples_per_pixel; ++s) {
       auto u = (i + getRandomDouble01()) / (image_width - 1);
       auto v = (j + getRandomDouble01()) / (image_height - 1);
       const Ray &ray = getRay(u, v);
       pixel_colors[i] += ray.generateRayColor(world, m_max_depth);
   }
   ```
   - The use of `getRandomDouble01()` is for generating arbitrary points in the pixel

The effect of antialiasing:

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/antialias-before-after.png]]

- source: https://github.com/RayTracing/raytracing.github.io/blob/master/images/img-1.06-antialias-before-after.png

### Defocus blur

Before talking about defocus blur, let's review some physics. A converging lens converges the light into a single point. And the curvature affects the position of the point at where light rays converge.

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/different-curvature-lens-illustration.png]]

Here introduces another terminology - focus distance. It's the distance between the projection point and the plane where everything is in perfect focus.

The effect of defocus blur (depth of field, in photography) happens in a real camera because it needs a big hole to gather light rather than a pinhole. The aperture is a hole to control how big the lens is effectively. Following is the illustration of how size of aperture affects the blurriness:

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/effect-of-aperture-size.png]]

As illustrated above, a light ray of a single point which is not at focus distance affects **an area** instead of a single point (pixel) of image sensors. And that causes blurriness. The smaller the aperture is, the smaller the area is. So, defocus blur (depth of field) is an effect of combination of aperture and curvature of lens.

Focus distance at the bigger sphere with bigger aperture:

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/blur-10-5.png]]

Focus distance at the bigger sphere with smaller aperture:

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/blur-10-1.png]]

As you can see, the picture with smaller aperture has less blurriness.

Focus distance at the smaller sphere with bigger aperture:

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/blur-6-5.png]]

To achieve the same effect of defocus blur (depth of field), we simulate the functionalities of curvature of lens and aperture. For the curvature of lens, we can just specify the focus distance which has the same effect of determining the curvature of lens. The reason why we can do this is because of the thin lens approximation and the way we render image (rendering images outside the camera).

Thin lens approximation tells us that the thickness of a thin lens allows rays to refract but does not allow properties such as dispersion and aberrations. So, the normal situation where the object and the image are located at the opposite sides of lens is illustrated below:

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/lens-approximation.png]]

Thin lens equation is $\frac{1}{d_{0}} + \frac{1}{d_{1}} = \frac{1}{f}$. Since we render images outside the camera, we can start rays from the lens. In this way, there's no $d_{0}$ anymore. The $d_{1}$ would be equal to `f` according to the equation. That means we place our view window at the focal point as the focus plane:

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/camera-focus-plane.png]]

- The focus distance is determined in the constructor of class `Camera`

For the aperture, we add a new member in class `Camera` - `m_lens_radius`. When a `Camera` object emits a ray, the radius will be used to generate an arbitrary point around the origin of camera. In this way, we can simulate the effect of taking in more light rays when radius (aperture) is larger, as the following illustration shows:

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/effect-of-aperture-in-real-virtual-camera.png]]

- The size of aperture is determined in the constructor of class `Camera`
    ```cpp
    Camera::Camera(const Point3 &origin, const Point3 &look_at,
               /* some parameters */
               const double aperture, const double focus_distance,
               /* other parameters */ )
    : m_origin(origin), m_lens_radius(aperture / 2),
      m_samples_per_pixel(samples_per_pixel), m_max_depth(max_depth) {
      // ...
    }
    ```
- The aperture takes effect when we try to get a ray emitted by the camera
    ```cpp
    Ray Camera::getRay(double u, double v) const {
        const Vector3 &radius_vector =
            m_lens_radius * Vector3::getRandomVectorInUnitDisk();
        // apply the offset on the coordinate system of the camera
        const Vector3 &offset =
            m_x_axis * radius_vector.x() + m_y_axis * radius_vector.y();
    
        const Point3 &new_origin = m_origin + offset;
        return Ray(new_origin, m_lower_left_corner + u * m_horizontal +
                                   v * m_vertical - new_origin);
    }
    ```

## Reference

- https://raytracing.github.io/books/RayTracingInOneWeekend.html
    - Tutorial of implementing this ray tracer
- http://wwwx.cs.unc.edu/~rademach/xroads-RT/RTarticle.html
    - Great explanation of ray tracing
- https://www.youtube.com/watch?v=xiH1eHcPn8s
    - Great explanation of why images are blurry
- https://phys.libretexts.org/Bookshelves/University_Physics/Book%3A_University_Physics_(OpenStax)/Map%3A_University_Physics_III_-_Optics_and_Modern_Physics_(OpenStax)/02%3A_Geometric_Optics_and_Image_Formation/2.05%3A_Thin_Lenses
    - Great explanation of thin lens (in physics)
- https://www.khanacademy.org/computing/pixar
    - Great series of videos talking about ray tracing in computer graphics
- https://physicssoup.wordpress.com/2012/05/18/why-does-a-small-aperture-increase-depth-of-field/
    - Great explanation of depth of field (in physics)