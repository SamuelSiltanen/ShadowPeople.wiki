# Project ShadowPeople

The purpose of this project is to build a minimal game engine for a 3-D adventure game. It is not a general purpose engine, but does only what it required for this specific task.

## Graphics

The graphics part of the project implements a basic 3-D engine using modern graphics algorithms. The back-end of the engine is separated from the rest of the engine, so that is easier to port it on different platforms. The initial back-end implementation is built on DX11.

The following features are currently planned:
* Supported geometry: height field, basic primitives (box, sphere, cylinder, etc.), custom models (*.obj?)
* 