![tigle_1](https://user-images.githubusercontent.com/60900273/233838053-c140ff0d-056d-4fda-bc4f-aa3e79784e2c.png)

## Brief Description
On this page, I will directly compare shadow mapping and cascaded shadow mapping based on their impact on performance and visual quality. This comparison will focus on frame time, a crucial aspect of game performance, and the use of percentage closer filtering (PCF) for creating soft shadows with various sample area sizes.

Shadow mapping is a widely used technique in computer graphics for rendering shadows. It involves creating a depth map from the perspective of the light source, which stores the distance from the light to the nearest object in the scene. By comparing these distances during the rendering process, shadows can be efficiently calculated and rendered.

Cascaded shadow mapping is an extension of the basic shadow mapping technique, aiming to address some of its limitations, such as resolution constraints and aliasing artifacts. It achieves this by dividing the camera's view frustum into multiple slices or cascades, each with its own shadow map. This results in improved shadow quality for objects closer to the camera while maintaining acceptable performance levels.

**Relevance:**
Besides other emerging technologies, shadow mapping and cascaded shadow mapping are still the go-to techniques to create efficient and believable shadows in rasterized graphics. Even the most recent games use cascaded shadow mapping to a great extent, though it is important to mention that these implementations are more advanced than what is presented here. These games include Red Dead Redemption 2 (Linneman, 2018) and Metro Exodus (4A Games, 2021).
There is a great range of approaches and practical solutions that were developed to tackle the subtle issues that arise when using shadow mapping, like the way the view frustum is split, shadow filtering techniques, and how soft shadows are produced, such as convolution or exponential soft shadows (Shen et al., 2013).

**Other shadow rendering techniques include:**

* **Stencil shadow volumes:** This method uses the geometry of the scene to create shadow volumes, which are extrusions of the object's silhouette away from the light source. The stencil buffer is then used to determine whether a pixel is inside or outside the shadow volume, creating precise shadows. However, this technique can be computationally expensive, especially for complex scenes.

* **Ray tracing:** Ray tracing simulates the physics of light by tracing rays from the camera through the scene, calculating the interaction of the rays with the scene's objects. This method produces highly realistic shadows and global illumination but often comes with significant computational costs, making it less suitable for real-time applications.

**Evaluation Proposal:** Implement shadow mapping and cascaded shadow mapping in the already existing rendering framework I have worked on during the ACMGT minor. I plan to compare both techniques based on visual quality, performance impacts, and necessary resources and their scaling behavior on (1) complex scenes and varying map resolutions and (2) when softening shadows using percentage-closer filtering (PCF).

**References:**
The current implementation is based on a multitude of tutorials such as [Cascaded Shadowmapping on LearnOpenGL](https://learnopengl.com/Guest-Articles/2021/CSM) and [Tutorial 16: Shadow mapping on opengl-tutorial](https://www.opengl-tutorial.org/intermediate-tutorials/tutorial-16-shadow-mapping/) and [Common Techniques to Improve Shadow Depth Maps by Mircosoft](https://learn.microsoft.com/en-us/windows/win32/dxtecharts/common-techniques-to-improve-shadow-depth-maps)

* Linneman, J. (2018, October 25). Red Dead Redemption 2 analysis: A once-in-a-generation technological achievement. Eurogamer.net. Retrieved April 23, 2023, from https://www.eurogamer.net/digitalfoundry-2018-red-dead-redemption-2-tech-analysis

* 4A Games. (2021, November 2). In-depth technical dive into Metro Exodus PC Enhanced Edition. 4A Games. Retrieved April 23, 2023, from https://www.4a-games.com.mt/4a-dna/in-depth-technical-dive-into-metro-exodus-pc-enhanced-edition

* Shen, L., Feng, J., &amp; Yang, B. (2013). Exponential soft shadow mapping - Zhejiang University. Exponential Soft Shadow Mapping. Retrieved April 24, 2023, from http://www.cad.zju.edu.cn/home/jqfeng/papers/Exponential%20Soft%20Shadow%20Mapping.pdf 

## Comparing Frametimes of Shadowmapping and CSM
The goal of this test was the compare the difference in frame times between using conventional shadow mapping and cascaded shadow mapping. For this, all relevant code of the other method was excluded during compilation. For testing purposes, a camera fly-through was added and other metrics remained unchanged during testing, to create valid results. The resolution of the shadow maps was adjusted the create a similar visual fidelity of shadows using both methods. For conventional shadow mapping, one big shadow map with a resolution of 8192x8192 was used in order to provide detailed enough information to sample from.

Using cascaded shadow mapping five different maps were used. One for each cascade with a resolution of 2048x2048.

![Frametimes](https://user-images.githubusercontent.com/60900273/233839612-edf6c0a7-5689-41f8-b4e3-2888a6ca7c3c.png)

### Analysis
As can be seen above, conventional shadow mapping had an average frame time of about **6.7ms**, whereas cascaded shadow mapping was evaluated to an average of about **7.07ms**. This leads to a total absolute difference of about  **0.37ms per frame**. Given the advantages cascaded shadow mapping provides, it is safe to say that CSM is a valid and performance-efficient extension of conventional shadow mapping. Furthermore, it is important to mention that this is a relatively small and simple scene. A bigger scene would potentially require an even higher resolution for a conventional shadow map up to a point where it is no longer reasonable.

## Comparing PCF using Shadowmapping and CSM
The goal of the second test was to measure the impact of percentage-closer filtering, which is used to smooth the shadows to prevent hard edges, that would otherwise be visible. The ultimate quality of this method is mostly determined by three factors:
* Shadow map resolution
* Sample area
* Texel size/offset

The first test uses no PCF, the second uses a 3x3 sample area with an offset of one texel, and the third uses a 5x5 sample area with an offset of one texel. It is also important to note that the PCF does not differ in the way it is implemented in both techniques, since the sampling is done on one map and, using CSM, is done on the selected shadow map based on the fragment's depth value. It was done to get an overall estimate and to visually see the impact of the filtering on less detailed shadow maps.

### Shadowmapping
<img src="https://user-images.githubusercontent.com/60900273/233839455-885e0645-089f-4cb0-94d8-5d846573e08b.png" width="600">
<img src="https://user-images.githubusercontent.com/60900273/233839461-06cb8808-130b-4e1e-abae-d0bf7aaf4271.png" width="600">

### Cascaded Shadowmapping
<img src="https://user-images.githubusercontent.com/60900273/233839513-a50044b2-a04b-4952-9626-915191d7abee.png" width="600">
<img src="https://user-images.githubusercontent.com/60900273/233839543-c4afd851-50df-4d3f-8380-616e5bad27f0.png" width="600">

### Analysis
As empirically evident, the change in framerates using conventional shadow mapping, compared to CSM is virtually identical. In both methods increasing the sample area resulted in a drop of ~2 FPS for the 3x3 sample area and an additional ~4 FPS using the 5x5 area. The expected time complexity of PCF is **O(n^2)**.
In practice, a sampling area of 3x3 or 5x5 is often sufficient for most cases as larger sampling areas may not provide significant improvements in shadow quality. In fact, using excessively large sampling areas can increase the computational cost of rendering the shadows without providing any noticeable improvement in the final result.

## Conclusion
Based on the tests conducted comparing conventional shadow mapping and cascaded shadow mapping, it was found that while conventional shadow mapping provided slightly better performance, cascaded shadow mapping still provided a reasonable level of performance while also offering advantages such as the ability to provide high-quality shadows for larger and more complex scenes. It is also important to note, that CSM will shine especially in scenes with higher complexity and bigger sizes, such as open-world games.

Furthermore, the impact of percentage-closer filtering (PCF) was also tested, with the results indicating that larger sampling areas for PCF will improve the quality of the shadows, but may not always provide significant improvements and can result in a drop in frame rates.