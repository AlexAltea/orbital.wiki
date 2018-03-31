## Windows

1. Install [MSYS2](https://www.msys2.org/).

2. Open MSYS2 and install the following dependencies:
    ```
    pacman -S git
    pacman -S mingw-w64-x86_64-toolchain base-devel
    pacman -S mingw-w64-x86_64-glib2 mingw64/mingw-w64-x86_64-SDL2
    ```

3. Clone this repository and initialize its submodules:
    ```
    git clone https://github.com/AlexAltea/orbital
    git submodule update --init
    ```

4. Run `./build.sh`.