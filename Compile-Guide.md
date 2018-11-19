Using Visual Studio 2017.

Please configure following things:

- `Solution Platform` is set to `x86`.

- In `solution properties` -> `linker` -> `input`, `opengl32.lib;glfw3.lib;` is added to Additional Dependencies.

- In `solution properties` -> `configuration properties` -> `VC++ Directories`

  - add `$(SolutionDir)\ImageConvert\include;` to Include directories

  - add `$(SolutionDir)\ImageConvert\lib;` to Library directories

If still not working, find `bmp.c`, and delete `#define ALLOW_IMAGE_SHOW` at approx. line 10.