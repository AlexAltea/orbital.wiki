## Windows

1. Install [MSYS2](https://www.msys2.org/).

2. Open MSYS2 and install the following dependencies:
    ```
    pacman -Syu
    pacman -S git python2
    pacman -S mingw-w64-x86_64-toolchain base-devel
    pacman -S mingw-w64-x86_64-glib2 mingw-w64-x86_64-gtk3
    pacman -S mingw-w64-x86_64-vulkan mingw-w64-x86_64-SDL2
    ln -s /usr/bin/python2 /usr/bin/python
    ```

3. Add the following lines to `~/.bashrc`:
    ```
    export PATH=$PATH:/mingw64/bin/
    CPPFLAGS=-I/mingw64/include
    LDFLAGS=-L/mingw64/lib
    ```

3. Clone this repository and initialize its submodules:
    ```
    git clone https://github.com/AlexAltea/orbital
    git submodule update --init
    ```

4. Run `./build.sh`.