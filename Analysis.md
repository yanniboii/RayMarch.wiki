# Description
Ray marching is a rendering technique that renders an image by sending out a ray for each pixel on the screen. For each ray, you measure the distance it has to the nearest object in the scene, and if that distance is smaller than some arbitrary number(epsilon) you give the pixel the color of the object. 
Otherwise, you keep checking until the distance exceeds the maximum distance that you have defined.

One of the advantages of using raymarching is that is more efficient than raytracing and whilst it is more expensive initially it is very cheap to extend and manipulate it. Because of this, it is the best way to render fractals. A procedural terrain is just a complex fractal thus a ray marcher is one of the least expensive ways to generate and render a procedural terrain.

Ray marching can also be used to combine objects. there are multiple types of combinations such as:
* Subtraction.
* Union.
* Intersection.

These combinations can also be smoothed out using various smoothing functions.

## Applications
The ways in which a ray marcher can be used vary a lot. Here are a few examples:
* Particle-based fluid simulations. 
Müller, M.(2003). Particle-Based Fluid Simulation for Interactive Applications.
[https://matthias-research.github.io/pages/publications/sca03.pdf](https://matthias-research.github.io/pages/publications/sca03.pdf)
* Volumetric lighting.
Pestana, A. (2014, August 16). Volumetric lights.
[https://www.alexandre-pestana.com/volumetric-lights/](https://www.alexandre-pestana.com/volumetric-lights/)
* Volumetric clouds.

* Fractal renderering.



**Evaluation Proposal:** Make a raymarcher in unity and compare the fps using [different parameters](Number of cubes, number of spheres number of spheres, and cubes, with normal calculation).

## Sources

* Quilez, I. (1998-2024). computer graphics, mathematics, shaders, fractals and more. Retrieved from Inigo Quilez.
[https://iquilezles.org/articles/](https://iquilezles.org/articles/)
* Wong, J. (2016, July 15). Ray Marching and Signed Distance Functions. Retrieved from Jamie Wong.
[https://jamie-wong.com/2016/07/15/ray-marching-signed-distance-functions/#the-raymarching-algorithm](https://jamie-wong.com/2016/07/15/ray-marching-signed-distance-functions/#the-raymarching-algorithm)
* Brown, M.R. (2017, December). PERFORMANCE TECHNIQUES FOR RENDERING PROCEDURALLY
GENERATED TERRAIN IN VIRTUAL REALITY USING RAY MARCHING. [https://www.michaelrichardbrown.com/Performance%20Techniques%20for%20Rendering%20Procedurally%20Generated%20Terrain%20in%20Virtual%20Reality%20using%20Ray%20Marching.pdf](https://www.michaelrichardbrown.com/Performance%20Techniques%20for%20Rendering%20Procedurally%20Generated%20Terrain%20in%20Virtual%20Reality%20using%20Ray%20Marching.pdf)
