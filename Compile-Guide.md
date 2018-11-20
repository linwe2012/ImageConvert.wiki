#### TOC - Alternatives
- [Compile with VS 2017](#Compile-with-VS2017)

- [Build Yourself](https://github.com/linwe2012/ImageConvert/wiki/Compile-Guide#build-yourself)

- [If everything fails](https://github.com/linwe2012/ImageConvert/wiki/Compile-Guide#if-everything-fails)

If are not on Windows platform or not using VS2017, build the project on your own. See [here](https://github.com/linwe2012/ImageConvert/wiki/Compile-Guide#build-yourself)

## Compile with VS2017

![compiler](https://img.shields.io/badge/Compiler-Visual%20Studio%202017-blue.svg)

Please configure following things:

- `Solution Platform` is set to `x86`. Note that `x86-64` tends to make codes buggy.

![confgure x86](https://github.com/linwe2012/ImageConvert/blob/master/images/configure_0_x86.jpg)

- In `solution properties` -> `linker` -> `input`, Add this one to Additional Dependencies.

```c
opengl32.lib;glfw3.lib;
```

![confgure libs](https://github.com/linwe2012/ImageConvert/blob/master/images/configure_1_linker.jpg)

- In `solution properties` -> `configuration properties` -> `VC++ Directories`

  - add `$(SolutionDir)\ImageConvert\include;` to Include directories

  - add `$(SolutionDir)\ImageConvert\lib;` to Library directories

![configure VC++ Directories](https://github.com/linwe2012/ImageConvert/blob/master/images/configure_2_lib_include.jpg)

## Build Yourself

First you need your very own `glfw3.lib`, the lib included in `/lib` is compiled with Visual Studio 2017 and is x86. See [GLFW download page](http://www.glfw.org/download.html). Follow the doc's instructons and compile it, and replace original `glfw3.lib`.

Add [CMakeLists.txt](https://github.com/linwe2012/ImageConvert/blob/master/ImageConvert/CMakeLists.txt) to root directory. Your dir should look like this:

\- [ROOT]

  &emsp;\- ImageConvert

  &emsp;\- ImageConvert.sln

  &emsp;\- CMakeLists.txt

  &emsp;\- ...

under `[ROOT]` run command

```bash
mkdir build
cd build
cmake ..
```

## If Everything Fails

If it is still not working, find `bmp.c`, and add `#define SUPRESS_OPENGL` before including `glim.h` at approx. line 10. So image display & functions regarding OpenGL will not be compiled. But it is still able to write output ti a file.