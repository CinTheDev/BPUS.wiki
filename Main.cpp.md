# Description
This is where the program starts, it includes all sorts of things and sets OpenGL up.

# Includes
* Windows.h
* iostream
* glad.h
* glfw3.h
* [shaderClass.h](https://github.com/CinTheDev/BPUS/wiki/shaderClass)
* [VAO.h](https://github.com/CinTheDev/BPUS/wiki/VAO)
* [VBO.h](https://github.com/CinTheDev/BPUS/wiki/VBO)
* [EBO.h](https://github.com/CinTheDev/BPUS/wiki/EBO)
* [utils.cpp](https://github.com/CinTheDev/BPUS/wiki/utils.cpp)
* [renderer.cpp](https://github.com/CinTheDev/BPUS/wiki/renderer.cpp)
* [game.cpp](https://github.com/CinTheDev/BPUS/wiki/game.cpp)

# The main function
The first thing it does is to set up OpenGL and create the window. There are comments on the important parts so I won't explain everything here.

After giving OpenGL enough hints and creating the window, a few things are enabled like Alpha or Multisampling.

Then the [shader](https://github.com/CinTheDev/BPUS/wiki/shaderClass) is created and activated.

Now the measuring of time has begun, this is used for delta time.

Then the [game class](https://github.com/CinTheDev/BPUS/wiki/game.cpp) is finally created and the constructor is called.

We enter the main loop, every iteration is one frame. Mainly the argument structs are set up and functions are called that need to be run every frame.
The time it took to get from the beginning to the end is measured and stored in `deltatime`.

When the window should close, the variables are destroyed and terminated, and then the program exits.