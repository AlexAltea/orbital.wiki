## Windows

1. Install [MSYS2](https://www.msys2.org/).

2. Open MSYS2 and install the following dependencies:
    ```
    pacman -S git
    ```

3. Clone this repository and initialize its submodules:
    ```
    git clone https://github.com/AlexAltea/orbital
    git submodule update --init
    ```

4. Run `./build.sh`.