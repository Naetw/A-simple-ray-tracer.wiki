# System Architecture

> This page details the system architecture, physics/optics background knowledge, and several parts of code.

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/system-architecture.png]]

A-simple-ray-tracer is basically built on top of 3 different core modules - `Hittable` (base class of object), `Material`, and `Camera`.

How is the image rendered? Let's go through each module of the ray tracer in the top-down manner.

## Camera

### What is ray tracing?

In the real world, we use a camera to take a photo; while in the virtual world, we use a virtual camera to take a photo **virtually**. (use "render an image" henceforth for short and more precise since the word "render" holds the flavor of calculation.)

To know why we need a virtual camera to render an image and how a virtual camera works, we first need to have a basic grasp of [ray tracing](https://www.wikiwand.com/en/Ray_tracing_(graphics)).

Ray tracing is a rendering technique for generating an image by tracing the path of light and simulating the effects of its encounters with virtual objects (e.g., reflection, refraction).

What does tracing the path of light mean? Why we need that?

To answer these, we have to understand the mechanism of a real camera and the difficulty of simulating that mechanism.

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/a-real-camera.png]]

A real camera consists of:

- An aperture which controls how many rays can pass into the camera
- A lens which bends the coming rays so that they can focus on the image sensors
- Image sensors which take in rays for image rendering

So, if we want to simulate a real camera which takes in light rays and render an image, we have to simulate the process "light → objects → camera → image".

You may find a **BIG** issue here: The light source emits infinite rays. We won't be able to follow all of the rays to render an image.

And actually, we don't need to.

Most of the rays will **NEVER** reach the camera (as dotted lines show):

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/a-real-camera-with-light-rays.png]]

For the rays that never reach the camera, the effort of tracing them is wasted. We can only trace rays that are *guaranteed* to reach the camera. The neat trick to do so is looking at the process *backwards*.

We trace rays backwards, starting from the camera and passing through the lens and the aperture on its way out into the scene (outside the camera). The two rays, traced from light and traced from camera, will be identical, except for the direction.

> More detailed explanation can be found at [here](http://wwwx.cs.unc.edu/~rademach/xroads-RT/RTarticle.html).

In summary, we implement the `Camera` class which applies ray tracing to simulate a real camera, but in a reverse manner.

### Ray tracing in (virtual) Camera

Before digging deeper, we should have the mapping of components between a real camera and a virtual camera.

A real camera needs image sensors onto which the scene is projected and recorded, while in computer graphics, a virtual camera has a view window on which it draw the scene. 

The difference is that, in a real camera, the image sensors are placed *behind* the aperture, while in a virtual camera, the view window is placed in *front* of the aperture (we can think of it's outside the camera) due to the role of a virtual camera is to **cast** rays. So the color of each point on image sensors is caused by light rays that pass through the aperture and reach the image sensors, while in computer graphics each pixel of the final image is caused by simulated light rays that hit the view window on its path outward the object.

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/comparison-bt-real-n-virtual-camera.png]]

Now we know that the `Camera` class is the core of a ray tracer since it's responsible for sending out rays to the scene. Following is a geometric illustration of what the `Camera` class does for rendering an image:

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/step-by-step-of-rendering.png]]

The involved steps are:

1. Determine the position of the virtual camera, the looking direction, and the size of the view window
2. Erect a plane based on the parameters in Step 1 between objects in scene and the virtual camera. This is the view window through which the rays pass
3. Construct rays from the camera to the pixel on the view window
4. Determine which object each ray intersects and compute the color for that intersection point (reflection and refraction involve)

### Antialiasing

When a real camera takes a photo, you usually see no jaggies along edges. It's because the edge pixels are a blend of colors of some foreground and some background. To remove jaggies in the ray tracer, we average a bunch of samples inside each pixel.

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/samples-in-pixel.png]]

- The constructor of the `Camera` class determines the number of samples inside each pixel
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
- The `Camera` class then averages the colors of these 4 rays and the result of it is the final color of this pixel
   ```cpp
   for (uint32_t s = 0; s < m_samples_per_pixel; ++s) {
       auto u = (i + getRandomDouble01()) / (image_width - 1);
       auto v = (j + getRandomDouble01()) / (image_height - 1);
       const Ray &ray = getRay(u, v);
       pixel_colors[i] += ray.generateRayColor(world, m_max_depth);
   }
   ```
   - `getRandomDouble01()` is used for generating arbitrary points inside the pixel

The effect of antialiasing:

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/antialias-before-after.png]]

- source: https://github.com/RayTracing/raytracing.github.io/blob/master/images/img-1.06-antialias-before-after.png

### Defocus blur

Before talking about defocus blur, let's review some physics, the effect of

- The curvature of the lens
- The size of the aperture

A converging lens converges the light into a single point. And the curvature affects the position of the point where light rays converge.

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/different-curvature-lens-illustration.png]]

Here introduces another terminology - focus distance. It's the distance between the projection point and the plane (where the focus point is) where everything is in perfect focus.

The blurriness shows up when a source of light is not at the focus distance which causes the light rays converge at the position behind/in front of the focus point:

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/blurriness-illustration.png]]

As you can see, the light ray converges behind the focus point and consequently affects an area instead of a single point (pixel) of image sensors. The blurriness stems from this behavior.

Besides the curvature of the lens, the size of the aperture also affects the blurriness:

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/effect-of-aperture-size.png]]

The smaller the aperture is, the smaller the affected area is. So, the effect of defocus blur (depth of field, in photography) is an effect of the combination of

- The curvature of the lens
- The size of the aperture

Focus distance at the bigger sphere with a bigger aperture:

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/blur-10-5.png]]

Focus distance at the bigger sphere with a smaller aperture:

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/blur-10-1.png]]

As you can see, the picture with a smaller aperture shows less blurriness.

Focus distance at the smaller sphere with a bigger aperture:

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/blur-6-5.png]]

---

To achieve the same effect of defocus blur (depth of field) in the ray tracer, we simulate the functionalities of the aperture and the curvature of the lens.

#### Aperture

The aperture is the key factor to generate the blurriness. By increasing the size of aperture, we can get more light rays from the other places which blur the pixel.

To control the size of aperture, we add a new member in the `Camera` class - `m_lens_radius`. When a `Camera` object emits a ray, the radius is used to generate an arbitrary point around the origin of the camera. In this way, we can simulate the effect of taking in more light rays when the radius (aperture) is bigger, as the following picture illustrates:

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/effect-of-aperture-in-real-virtual-camera.png]]

- The constructor of the `Camera` class determines the size of aperture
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

---

#### Curvature of the lens

Curvature of the lens determines the distance between the center of the virtual camera and the plane where everything is in perfect focus. Instead of simulating a real lens, in computer graphics, we take advantage of the thin lens approximation and the way we render images - sending rays outward from a single point.

Thin lens approximation is an approximation that help us to simulate the real lens without the need of complicated calculations. Thin lens approximation establish a few rules and one of them, the most important one, is that "any ray that pass through the center of the lens will not change its direction". And since the virtual camera sends rays outward from a single point, we can first illustrate the image formation with a real camera which aperture shrinks into a tiny hole:

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/image-formation-in-pinhole-camera.png]]

Here, we have our camera focus on the plane at the distance `fd` and the image plane is formed at the plane at the distance `f`. Then we want to transform this into the same structure of the virtual camera, which can be achieved by applying similar triangles:

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/image-formation-in-pinhole-camera-with-similar-triangles.png]]

Now you can see that we don't have to care about the situation inside of the camera (left side of the lens). By placing the virtual image plane outside the camera (right side of the lens) using similar triangles, we have the same structure as the virtual camera.

Next, we have to achieve the effect of the curvature of the lens with the help of the aperture. If we want everything is in perfect focus on the plane at the `fd` distance, we need to place the virtual image plane at there.

When the virtual image plane is at the focus plane (the plane where everything is in perfect focus), the rays generated by the arbitrary points around the origin of the camera will have less chance to encounter the different object. And that means the color of the different object won't blur the pixel of some part of the focused object.

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/image-plane-at-focus-plane.png]]

As you can see, rays from different points will still encounter the adjacent parts of the object. And that's what the focus is.

If we DO NOT place the image plane at the focus plane:

[[https://github.com/Naetw/A-simple-ray-tracer/blob/main/images/image-plane-not-at-focus-plane.png]]

The green color at the leg will be blended with the orange color at the head. And that causes the blurriness.

In summary, the distance where we place the virtual image plane do play the role of the curvature of the lens, which determines that the objects at the specific distance will be in perfect focus.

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
- https://www.cs.ubc.ca/~lsigal/teaching08/LS07_Cameras_Part1.pdf
    - Great illustration of combination of thin lens approximation and the pinhole camera