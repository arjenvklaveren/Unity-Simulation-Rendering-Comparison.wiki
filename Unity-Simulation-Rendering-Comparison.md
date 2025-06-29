<div><img src="https://github.com/user-attachments/assets/c01efa05-6e64-4e6f-b055-8ee0b52d3b89" alt="imageAlt"></div>

# Description
Achieving a balance between performance and particle quantity is a significant challenge when rendering a particle simulation in Unity. Particle simulations are thereby often kept in small amounts, rendered in 2d, or utilize efficient native performance techniques such as indirect instancing, combined with compute shaders. An upcoming framework, Unity DOTS (Data-Oriented Technology Stack), offers an alternative approach to managing and manipulating objects, aimed at scaling processing in a highly performant manner. The framework is a combination of several technologies, including its ECS (Entity Component System), burst compiler, and job system. DOTS also utilizes a custom rendering framework for increased performance, called Entity Graphics. Understanding and measuring DOTS performance results compared to native Unity approaches can help developers decide whether DOTS is a suitable alternative for large-scale simulations. FPS (Frames Per Second) is the measurement metric.

### Technical Research
The experimentation prototypes are created using several tutorials on DOTS and official documentation provided by Unity. Personal experience with compute shaders and indirect instancing was already present, requiring little additional research, although a few code samples were directly referenced from existing projects.

* Unity API - Graphics.DrawMeshInstancedIndirect - https://docs.unity3d.com/ScriptReference/Graphics.DrawMeshInstancedIndirect.html
* Unity API - Graphics.RenderMeshIndirect https://docs.unity3d.com/6000.1/Documentation/ScriptReference/Graphics.RenderMeshIndirect.html)
* Freedom Coding - UNITY DOTS (ECS) Beginners Guide - https://www.youtube.com/watch?v=18f2LeIXGo4
* Code Monkey - Learn Unity DOTS! (FREE Tutorial Course) - https://www.youtube.com/watch?v=1gSnTlUjs-s
* Tarodev - How to Render 2 Million Objects At 120 FPS - https://www.youtube.com/watch?v=6mNj3M1il_c

### Evaluation Proposal
Compare the performance between native Unity rendering techniques and Unity DOTS for rendering a particle simulation involving extremely large quantities of particles.

### Relevance
When DOTS was announced and released in 2018, it was still in its early and experimental stage. At that time, it was promising, but not yet fully complete or without issues. It has received many updates over the last few years and reached a production-ready state in June 2023, releasing DOTS version 1.0. Along with this release, they replaced their official graphics solution from Hybrid Renderer to Entity Graphics, claiming to significantly improve performance. These updates are good reasons for a deep investigation.

* GDCVault - Connecting the DOTS: The Unity Data-Oriented Technology Stack - https://gdcvault.com/browse/gdc-19/play/1026171 
* LucieGelinas - ECS development status/milestones - https://discussions.unity.com/t/ecs-development-status-milestones-march-2025/1615810

# Test Setup

### Test Environment
The tests were performed using the following hardware: 
* GPU: MSI GeForce RTX 2060 SUPER
* CPU: AMD Ryzen 5 3600
* Motherboard: MSI B450M-A PRO MAX
* RAM: Corsair DDR4 LPX 2x8GB 3200

The tests were performed using the following software:
* Windows 10 Student Edition
* Unity 2022.3.33f1 LTS
* Microsoft Visual Studio Community 2022 

The test scene environment is created with the Universal Rendering Pipeline (URP) to align with the preferences of the DOTS Entity Graphics renderer. To keep the focus of the FPS measurements on the intended focus, URP is configured to use the included high-performance settings template, and no post-processing is present. 

### Particle Management
Particles are generated and simulated using the exact same logic in both the DOTS approach and the native Unity approach (indirect instancing). The main difference is in their architecture, DOTS utilizes the burst compiler and job system, while native Unity relies on compute shaders and buffers. Every frame, the particle positions are updated and recalculated. The resulting particle positions are sent to a surface shader, which processes the world space location, particle color, and lighting shading of the particle.

The DOTS surface shader is implemented differently compared to the native Unity shader due to URP restrictions with DOTS, but it functions identically and has no impact on performance. Particles are represented as simple primitive cubes to keep the vertex count as low as possible. 

<div><img src="https://github.com/user-attachments/assets/80c5124d-5e34-4c8c-9a19-6355bc3168e5" alt="imageAlt"></div>

### Data Collecting
Measuring test data was done using a custom script that collects frame data based on the delta time of the application. Once the scene has completely finished compiling, this script records a list of frame data at regular intervals, then calculates the average fps by dividing 1 by the mean delta time. The process was repeated 3 times to debunk inconsistencies. Dedicated library approaches were considered for more detailed results, but this approach seemed the least intrusive on FPS. Additionally, to keep all test cases identical, fixed seeding is used at each random function.

# Test Results

## 1. Broad simulation performance comparison (smaller-scale) 
This test compares the average FPS of rendering and managing simulation systems, that contain a relatively low amount of particles (25k->100k). It measures the total average FPS over a period of time, based on the amount of particles in the simulation, scaling up linearly. A smaller particle sample size than usual was chosen to focus on subtle performance differences. Additionally, to further highlight the increased performance of the rendering techniques, a straightforward gameobject-based simulation environment was also included. It uses an indentical simulation structure, but is managed through the default Unity update loop. 

<div><img src="https://github.com/user-attachments/assets/3e7b2409-c6c3-46e1-b697-8c7e915c9cdc" alt="imageAlt"></div>

The chart clearly shows a big contrast between each simulation environment. While DOTS is still a significant improvement to a straighforward gameobject-based approach, it performse less efficient compared to indirect instancing. The trend of each individual graph is linear, subtly sloping down as the amount of particles increases. Instancing is extremely stable, staying around the 500 FPS range, while DOTS ranges from around 300 to 150 FPS. Even though DOTS is quite reliable in smaller-scale simulation environments, instancing greatly outperforms it. 

## 2. Large-scale simulation performance comparison
This test compares the average FPS of rendering and managing simulation systems, which contain a high amount of particles (100k->1m). It measures the total average FPS over a period of time, based on the amount of particles in the simulation, scaling up linearly. Unlike the previous test, this test focusses on large-scale simulations, and the effect of substantial particle increments. Additionally, highlighting straightforward gameobject-based simulation was not feasable for this test, but also not necessary. 

<div><img src="https://github.com/user-attachments/assets/b62bad81-0262-4ed0-85da-a9c7a0fcc049" alt="imageAlt"></div>

The chart shows results identical to those in the smaller-scale test, with linear performance trends scaling downwards. Instancing still greatly outperforms DOTS, but the trend of its graph is much steeper. Especially when compared to trend of the first test, where it was extremely subtle. Instancing lays between the 500 and 100 FPS mark, whereas DOTS falls between 150 and 15 FPS. Even though DOTS scales better in larger simulations, instancing is able to remain at a stable overal FPS, when hundreds of thousands of particles are involved.

# Conclusion
From these tests, it can be concluded that DOTS is not (yet) a replacement for the indirect instanced rendering techniques in native Unity. While still a significant improvement compared to no rendering techniques at all, simulating and rendering hundreds of thousands, or even millions of particles using DOTS, has too significant an impact on performance, and is unsuitable for these kinds of scenarios. 

This result comes down to the classic CPU vs GPU trade-off, with DOTS relying more heavily on the CPU instead of the GPU. The severity might be reduced in the future when DOTS is further developed and improved, becoming more reliable.


