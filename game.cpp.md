# Description
This is the main class where game elements are stored and managed.

# Variables
The variables change often so I won't list them here. These are usually pointers to objects and Textures.

Pointers to objects can either be simply an [Object](https://github.com/CinTheDev/BPUS/wiki/Object) or the derived type. Setting the type to [Object](https://github.com/CinTheDev/BPUS/wiki/Object) has the interesting effect, that when the object is newly constructed, you can change its type. It doesn't have to be readded to [Obj_M](https://github.com/CinTheDev/BPUS/wiki/Object_Manager). *Use this at your own risk.*

# Functions
    BPUS_Game(GLFWwindow* window, Shader shader)
    update(UpdateArguments args)
* *BPUS_Game()* is the constructor and is called when the game starts (duh). *loadTextures()* should be called at the very beginning
* *update()* is called every frame. The arguments are equal to the ones in the [object update functions](https://github.com/CinTheDev/BPUS/wiki/Object_behavior.cpp#object-layout)