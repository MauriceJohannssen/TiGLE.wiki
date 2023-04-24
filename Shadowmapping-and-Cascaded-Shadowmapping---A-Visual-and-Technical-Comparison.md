![tigle_1](https://user-images.githubusercontent.com/60900273/233838053-c140ff0d-056d-4fda-bc4f-aa3e79784e2c.png)

## Brief Description
On this page, I will directly compare various shadow rendering techniques, including shadow mapping, cascaded shadow mapping, and other methods based on their impact on performance and visual quality. This comparison will focus on frametime, a crucial aspect of game performance, and the use of percentage closer filtering (PCF) for creating soft shadows with various sample area sizes.

Shadow mapping is a widely used technique in computer graphics for rendering shadows. It involves creating a depth map from the perspective of the light source, which stores the distance from the light to the nearest object in the scene. By comparing these distances during the rendering process, shadows can be efficiently calculated and rendered.

Cascaded shadow mapping is an extension of the basic shadow mapping technique, aiming to address some of its limitations, such as resolution constraints and aliasing artifacts. It achieves this by dividing the camera's view frustum into multiple slices or cascades, each with its own shadow map. This results in improved shadow quality for objects closer to the camera while maintaining acceptable performance levels.

**Other shadow rendering techniques include:**

* **Stencil shadow volumes:** This method uses the geometry of the scene to create shadow volumes, which are extrusions of the object's silhouette away from the light source. The stencil buffer is then used to determine whether a pixel is inside or outside the shadow volume, creating precise shadows. However, this technique can be computationally expensive, especially for complex scenes.

* **Ray tracing:** Ray tracing simulates the physics of light by tracing rays from the camera through the scene, calculating the interaction of the rays with the scene's objects. This method produces highly realistic shadows and global illumination but often comes with significant computational costs, making it less suitable for real-time applications.

**References:**
The current implementation is based on a multitude of tutorials such as [Cascaded Shadowmapping on LearnOpenGL](https://learnopengl.com/Guest-Articles/2021/CSM) and [Tutorial 16: Shadow mapping on opengl-tutorial](https://www.opengl-tutorial.org/intermediate-tutorials/tutorial-16-shadow-mapping/) and [Common Techniques to Improve Shadow Depth Maps by Mircosoft](https://learn.microsoft.com/en-us/windows/win32/dxtecharts/common-techniques-to-improve-shadow-depth-maps)

**Evaluation Proposal:** Implement shadow mapping and cascaded shadow mapping in the already existing rendering framework I have worked on during the ACMGT minor. I plan to compare both techniques based on visual quality, performance impacts, and necessary resources and their scaling behavior on (1) increasingly complex scenes and varying map resolutions and (2) when softening shadows using percentage-closer filtering (PCF) on a variable quantity of lights.

**Relevance:**


## Comparing Frametimes of Shadowmapping and CSM

![Frametimes](https://user-images.githubusercontent.com/60900273/233839612-edf6c0a7-5689-41f8-b4e3-2888a6ca7c3c.png)

## Comparing PCF using Shadowmapping and CSM

### Shadowmapping
![SM_PCF_C](https://user-images.githubusercontent.com/60900273/233839455-885e0645-089f-4cb0-94d8-5d846573e08b.png)
![SM_Types - Copy](https://user-images.githubusercontent.com/60900273/233839461-06cb8808-130b-4e1e-abae-d0bf7aaf4271.png)

### Cascaded Shadowmapping
![CSM_PCF_C](https://user-images.githubusercontent.com/60900273/233839513-a50044b2-a04b-4952-9626-915191d7abee.png)
![CSM_Types](https://user-images.githubusercontent.com/60900273/233839543-c4afd851-50df-4d3f-8380-616e5bad27f0.png)



## Analysis

## Conclusion