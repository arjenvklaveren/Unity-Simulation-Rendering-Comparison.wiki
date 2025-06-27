<div><img src="https://github.com/user-attachments/assets/5b90d319-f559-4d56-a0db-c9275e75bb88" alt="imageAlt"></div>

# Description
Achieving a balance between performance and particle quantity is a significant challenge when rendering a particle simulation in Unity. Particle simulations are thereby often kept in small amounts, rendered in 2d, or utilize efficient native performance techniques such as instancing, combined with compute shaders. An upcoming framework, Unity DOTS (Data-Oriented Technology Stack), offers an alternative approach to managing and manipulating objects, aimed at scaling processing in a highly performant manner. The framework is a combination of several technologies, including its ECS (Entity Component System), burst compiler, and job system. Understanding and measuring its performance results compared to native Unity approaches can help developers decide whether DOTS is a suitable alternative for large-scale simulations. FPS (Frames Per Second) is the measurement.

### Technical Research
The experimentation prototypes are created using several tutorials on DOTS and official documentation provided by Unity. Personal experience with compute shaders and instancing was already present, requiring little additional research, although a few code samples were directly referenced from existing projects.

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
The tests are all performed using the following hardware: 
* GPU: MSI GeForce RTX 2060 SUPER
* CPU: AMD Ryzen 5 3600
* Motherboard: MSI B450M-A PRO MAX
* RAM: Corsair DDR4 LPX 2x8GB 3200

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

* Lorem ipsum
* Lorem ipsum
* Lorem ipsum

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.

### Paragraph
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

<div><img src="https://github.com/user-attachments/assets/5b90d319-f559-4d56-a0db-c9275e75bb88" alt="imageAlt"></div>

# Test Results
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

## 1. Lorem Ipsum
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

<div><img src="https://github.com/user-attachments/assets/5b90d319-f559-4d56-a0db-c9275e75bb88" alt="imageAlt"></div>

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

## 2. Lorem Ipsum
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

<div><img src="https://github.com/user-attachments/assets/5b90d319-f559-4d56-a0db-c9275e75bb88" alt="imageAlt"></div>

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

# Conclusion
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.


