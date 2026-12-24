# Pop-Up World 🐈🌲

A small 3D platform game made with **C++** and **OpenGL**. You play as a cat walking through a forest to reach the house at the end of the path. At any time, you can turn the 3D world into a flat 2D side view and back again.

Made for the *Graphics and Virtual Reality* course at the University of Patras.

![3D view](screenshots/3d-view.png)

## Features

- **3D ⇔ 2D switch:** the camera rotates smoothly around the scene and changes to orthographic projection for the 2D view
- **Cartoon mode:** colors are reduced to a few fixed levels in the fragment shaders
- **First person view:** the camera moves down to the eyes of the cat
- **Phong lighting** with a directional light (the sun)
- **Skybox** made with a cubemap
- **Jumping and gravity:** the cat falls if it leaves a platform
- **Random placement** of clouds and some mushrooms
- **Help window** and game over message made with Dear ImGui

| 2D view | Cartoon mode |
|---|---|
| ![2D view](screenshots/2d-view.png) | ![Cartoon mode](screenshots/cartoon-mode.png) |

## Controls

| Key | Action |
|---|---|
| `W` | Move forward |
| `Space` | Jump |
| `2` | Switch to 2D view (also turns on cartoon mode) |
| `3` | Return to 3D view |
| `7` | Turn cartoon mode on or off |
| `Numpad 1` | First person view |
| `↑` / `↓` | Zoom in / out |
| `I` `K` `J` `L` `U` `O` | Move the light |
| `Esc` | Quit |

## Build and Run

You need a C++11 compiler, [CMake](https://cmake.org/) 3.x and a GPU with OpenGL support. The libraries are included in the `external/` folder.

```bash
git clone https://github.com/eleftheriaa/pop-up-world.git
cd pop-up-world
mkdir build
cd build
cmake ..
cmake --build .
```

The program must run from the `lab07/` folder, so that it can find the models, textures and shaders. The build copies the executable there.

- **Visual Studio:** open the solution in `build/`, set `lab07` as the startup project and run it.
- **Linux:** run `cd ../lab07 && ./lab07`

## Project Structure

```
pop-up-world/
├── common/      # camera, light, shader, model and texture code
├── external/    # third-party libraries
├── lab07/       # game code, shaders, models and textures
├── CMakeLists.txt
└── report.pdf   # project report (in Greek)
```

## Built With

C++ · OpenGL · GLSL · GLFW · GLEW · GLM · SOIL · Dear ImGui

## References

- [LearnOpenGL: Cubemaps](https://learnopengl.com/Advanced-OpenGL/Cubemaps)
- [LearnOpenGL: Basic Lighting](https://learnopengl.com/Lighting/Basic-Lighting)

## Author

Eleftheria Solomonidi ([@eleftheriaa](https://github.com/eleftheriaa))
