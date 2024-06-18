
![image](https://github.com/yanniboii/RayMarch/assets/125374308/dc735e5b-5015-4b1e-82d8-0e3275396221)

# Description
Ray marching is a rendering technique that renders an image by sending out a ray for each pixel on the screen. For each ray, you measure the distance it has to the nearest object in the scene, and if that distance is smaller than some arbitrary number(epsilon) you give the pixel the color of the object. 
Otherwise, you keep checking until the distance exceeds the maximum distance that you have defined.

One of the advantages of using raymarching is that it's more efficient than raytracing and whilst it is more expensive than rasterization initially it is very cheap to extend and manipulate it. Because of this, it is the best way to render fractals. A procedural terrain is just a complex fractal thus a ray marcher is one of the least expensive ways to generate and render a procedural terrain.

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

Bittner, K. (2018-unkown). The Current State of the Art in Real-Time Cloud
Rendering With Raymarching.
[https://www.researchgate.net/profile/Karl-Bittner/publication/343404421_The_Current_State_of_the_Art_in_Real-Time_Cloud_Rendering_With_Raymarching/links/5f2894e992851cd302d84be6/The-Current-State-of-the-Art-in-Real-Time-Cloud-Rendering-With-Raymarching.pdf](https://www.researchgate.net/profile/Karl-Bittner/publication/343404421_The_Current_State_of_the_Art_in_Real-Time_Cloud_Rendering_With_Raymarching/links/5f2894e992851cd302d84be6/The-Current-State-of-the-Art-in-Real-Time-Cloud-Rendering-With-Raymarching.pdf)
* Fractal renderering. 

Semrau, A., Sawicki D.(2024). Efficiency of 3D Fractal Generation Through Raymarching 
[https://www.scitepress.org/Papers/2024/123805/123805.pdf](https://www.scitepress.org/Papers/2024/123805/123805.pdf)



***


**Evaluation Proposal:** Make a raymarcher in unity and compare the fps using [different parameters](Number of cubes, number of spheres number of spheres, and cubes, with normal calculation).

## Evaluation
### Hardware
The results that I got with the following tests were done using the following setup:
* CPU: Intel Core i9 10900K
* GPU: NVIDIA Geforce RTX 3060
* RAM: 32 GB DDR4
### Testing
At first, I wanted to use the Unity profiler to measure the fps but that was harder than I thought because the data I get from the profiler is in a .data file thus I couldn't use it in Excel to make a graph. I measured the amount of cubes and spheres that my ray marcher can render and how much impact the normal calculation has on the performance. To get the measurements I wanted from these tests I made a script that logs the fps every second into a csv file. This CSV file I then took to Excel and made a graph out of it and took the average fps of the current file and then I made another graph with the averages to make a graph that shows the differences in fps between the amount of cubes and spheres with or without normals. I noticed that the first fps measured was also way higher than the rest even though I was skipping the first 5 frames so I omitted the first fps measurement out of all my tests. 

### Analysis
In total, I did 54 tests and took the measurements the different variables were Sphere/Cube amount, normal calculation and smoothing. I took the average fps of those tests and made 3 graphs out of them:

![image](https://github.com/yanniboii/RayMarch/assets/125374308/5fddf574-acf4-4177-97c0-1ee0a420ccad)

The First graph shows the impact the number of spheres, normal calculations, and smoothing have on the fps. As you can see the fps is the highest for the normal and smoothed versions until we get to 16 and 32 spheres.

![image](https://github.com/yanniboii/RayMarch/assets/125374308/9bdea0e3-0198-4479-b73e-0fab9b8832da)

The second graph clearly shows that the cubes have worse performance than the spheres but it also shows that the 3 variables are more aligned than in the first graph. Through this, we can determine that the first one wasn't slower because it took longer but because the computer was busy with something else.

![image](https://github.com/yanniboii/RayMarch/assets/125374308/143e3811-0b69-4600-8b1f-da84e35d3a23)

The third graph shows that performance is even lower than with the first two this is due to it having to do both cubes and spheres at once thus there are 2 times as many objects in the scene. You can also clearly see that the smoothing operation is dealing the heaviest toll on the fps.


## Conclusion
Currently, the ray marcher loses a lot of frames once it has to load more than 8 objects. This can be improved by adding domain repetition so that I can generate an infinite amount of objects in the scene.

## Sources

* Quilez, I. (1998-2024). computer graphics, mathematics, shaders, fractals and more. Retrieved from Inigo Quilez.
[https://iquilezles.org/articles/](https://iquilezles.org/articles/)
* Wong, J. (2016, July 15). Ray Marching and Signed Distance Functions. Retrieved from Jamie Wong.
[https://jamie-wong.com/2016/07/15/ray-marching-signed-distance-functions/#the-raymarching-algorithm](https://jamie-wong.com/2016/07/15/ray-marching-signed-distance-functions/#the-raymarching-algorithm)
* Brown, M.R. (2017, December). PERFORMANCE TECHNIQUES FOR RENDERING PROCEDURALLY
GENERATED TERRAIN IN VIRTUAL REALITY USING RAY MARCHING. [https://www.michaelrichardbrown.com/Performance%20Techniques%20for%20Rendering%20Procedurally%20Generated%20Terrain%20in%20Virtual%20Reality%20using%20Ray%20Marching.pdf](https://www.michaelrichardbrown.com/Performance%20Techniques%20for%20Rendering%20Procedurally%20Generated%20Terrain%20in%20Virtual%20Reality%20using%20Ray%20Marching.pdf)
