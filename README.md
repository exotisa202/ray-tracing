# Ray Tracing with OpenGL

A C++ ray tracer with an interactive OpenGL scene preview. It reads geometry,
materials, and lights from `scene.txt` and renders the current camera view to a BMP.

## Build and run on macOS

Install Apple's Command Line Tools if they are not already installed. Then run
these commands from the project directory so the program can find `scene.txt`:

```sh
clang++ -std=c++17 -DGL_SILENCE_DEPRECATION main.cpp -framework OpenGL -framework GLUT -o raytracer
./raytracer
```

Use the arrow keys and Page Up/Page Down to move the camera. Use keys 1–6 to
rotate it. Press **0** to render `output.bmp` in the current directory.

## Project background

Built for CSE 410 Computer Graphics Sessional.

## Third-party code

`bitmap_image.hpp` is by Arash Partow. Its original copyright and license notice
is preserved in the header. The [CPL 1.0 text](third_party/bitmap/CPL-1.0.txt) applies to that dependency only.
