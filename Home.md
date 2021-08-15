## Welcome to the Garaj Engine wiki!

After cloning the repository:

* You have add a new folder and rename it to be "Libraries".
* Inside "Libraries" folder, you have to paste [SDL2](https://www.libsdl.org/download-2.0.php) development libraries for Visual C++ folder.
* You can copy and paste [SDL2_image](https://www.libsdl.org/projects/SDL_image/), [SDL2_mixer](https://www.libsdl.org/projects/SDL_mixer/), [SDL2_ttf](https://www.libsdl.org/projects/SDL_ttf/) library files inside that SDL2 folder.
* You can copy paste SDL2.dll for both x86 and x64 libs inside GarajEngine/GarajEngine/Exports/(Debug/Release)/(x86/x64)/ folders and create these folders if you don't have them already.
* Folder structure should look like this:
    * GarajEngine
        * GarajEngine
            * Source
            * Exports
                * Debug
                    * x86
                    * x64
                * Release
                    * x86
                    * x64
        * Libraries
            * SDL2
                * include
                    * lib
                        * x86
                        * x64