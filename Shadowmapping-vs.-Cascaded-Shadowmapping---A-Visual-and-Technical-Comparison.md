![tigle_1](https://user-images.githubusercontent.com/60900273/233838053-c140ff0d-056d-4fda-bc4f-aa3e79784e2c.png)

## Brief Description
Shadows play a crucial role in enhancing the realism and immersion of 3D environments, contributing to the overall visual quality of a game or simulation. However, achieving accurate and performant shadow rendering remains a challenge, with various techniques emerging to address different issues and limitations.

Shadow mapping, introduced by Lance Williams in 1978, is a widely adopted technique that allows for efficient shadow rendering. It relies on a depth buffer to store the distance from the light source to the nearest object in the scene. Despite its popularity, shadow mapping comes with some inherent issues, such as aliasing artifacts and limited resolution.

Cascaded shadow mapping, an extension of the basic shadow mapping technique, seeks to address these limitations by dividing the camera's view frustum into multiple slices or cascades, each with its own shadow map. This results in more precise shadows for objects closer to the camera while maintaining acceptable performance.

In addition to these techniques, other approaches to creating shadows, such as ray tracing, have emerged. Ray tracing simulates the physics of light to produce realistic shadows and global illumination but often comes with significant computational costs.

This wiki page will delve into the rationale behind the development of shadow mapping and cascaded shadow mapping, discuss the challenges and drawbacks associated with each technique, and provide a brief overview of alternative shadow rendering methods. Our goal is to offer a comprehensive comparison of these approaches within the TiGLE Engine, highlighting their visual and performance impacts on your game or simulation.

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
