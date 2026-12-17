# CS 330: Computational Graphics and Visualization

## 3D Desk Scene

For my final project, I built a 3D desk scene in C++ and OpenGL. It recreates a desk from a photo I took: a coffee mug, a Rubik's Cube, a pencil and a desk lamp on a wooden desk. You can fly around the scene with the keyboard and mouse, and switch between a 3D perspective view and a flat orthographic view.

![The 3D desk scene](scene_screenshot.png)

### What's in this repository

- **CS330_3D_Scene.zip**: the Visual Studio project with the C++ source code, shaders, textures and the EXE
- **Design_Decisions.docx**: how I built the scene, how the navigation works, and the custom functions I wrote
- **scene_screenshot.png**: the scene when it first opens

### How to run it

The project uses the course's CS330Content folder for its libraries and some of its textures. Unzip it into `CS330Content/Projects`, open `7-1_FinalProjectMilestones.sln` in Visual Studio 2022, and press F5.

| Key | Action |
|---|---|
| W, A, S, D | Move forward, left, back and right |
| Q and E | Move up and down |
| Mouse | Look around |
| Scroll wheel | Change movement speed |
| P and O | Perspective or orthographic view |
| Esc | Close the program |

## Reflection

### How do I approach designing software?

**New design skills.** The biggest one was breaking real objects into simple shapes. Before this course, I wouldn't have looked at a coffee mug and seen a cylinder, a disc of coffee and a handle made from three small cylinders. I also learned to design within limits. Each object had to stay under 1,000 triangles, and half a torus alone came out to 1,050, so I planned the mug handle with cylinders instead. Lighting turned out to be a design skill too. I put a warm light in the lamp, a white room light above the desk and a soft blue light behind it, so no side of the scene goes dark.

**My design process.** I started with a photo of my desk and a proposal that listed every object and the shapes I would use for it. Then I built the scene in layers, one milestone at a time: shapes, then the camera, then textures, then lighting. After each step, I compared the scene to the photo and adjusted.

**Using it in future work.** Planning first, splitting a big goal into small parts, and checking each part against the goal works for any project, not just graphics. Designing within a budget like the triangle limit is the same idea as designing around memory or speed limits in other software.

### How do I approach developing programs?

**New development strategies.** I wrote helper functions so I wasn't repeating code. `SetShapeAppearance()` sets a shape's size, rotation, position, material and texture in one call, and each object has its own render function that takes a position, so moving an object means changing one line. I also got better at debugging things I can see. When the lighting looked wrong, I traced it to the shaders, which weren't using the light colors or rotating the surface normals, and fixed my own copies of them.

**Iteration.** Very little worked right the first time. The mug handle went from a torus to cylinders, I moved the camera until all four objects fit in view, and my first orthographic view moved the camera to a fixed spot before I changed it to keep the camera where it was. Running the program after every small change made problems much easier to find.

**How my approach changed.** In the early milestones, a lot of my transform code was repeated in one big function. By the final project, the code was split into functions for textures, materials, lights and each object, with constants for where things go and comments explaining each part. I also started testing each change right away instead of writing a lot of code and hoping it worked.

### How can computer science help me reach my goals?

**Education.** This course put vectors, matrices and transformations into real code, which will help in math-heavy classes and any course that involves games, simulations or data visualization. Learning how the GPU draws a scene also helps me understand why some programs run faster than others.

**Career.** Graphics skills apply to game development, simulations and showing data in a way people can understand at a glance. Even outside graphics, the habits from this project, like writing modular code, reading and fixing code I didn't write, and debugging one step at a time, are things I will use in any software job.
