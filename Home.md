Welcome to the BPUS wiki!
# Contents
## Renderer
* [renderer](https://github.com/CinTheDev/BPUS/wiki/renderer.cpp)
* [shaderClass](https://github.com/CinTheDev/BPUS/wiki/shaderClass)
* [Texture](https://github.com/CinTheDev/BPUS/wiki/Texture)
* [VAO](https://github.com/CinTheDev/BPUS/wiki/VAO)
* [VBO](https://github.com/CinTheDev/BPUS/wiki/VBO)
* [EBO](https://github.com/CinTheDev/BPUS/wiki/EBO)
## Utilities
* [utils](https://github.com/CinTheDev/BPUS/wiki/utils.cpp)
* [vector](https://github.com/CinTheDev/BPUS/wiki/vector.h)
## Image library
* [Image](https://github.com/CinTheDev/BPUS/wiki/Image)
## Object
* [Object](https://github.com/CinTheDev/BPUS/wiki/Object)
* [Object_Manager](https://github.com/CinTheDev/BPUS/wiki/Object_Manager)
## Game
* [Main](https://github.com/CinTheDev/BPUS/wiki/Main.cpp)
* [game](https://github.com/CinTheDev/BPUS/wiki/game.cpp)
* [Object_behavior](https://github.com/CinTheDev/BPUS/wiki/Object_behavior.cpp)

# Overview
## Project description
BPUS stands for Bad Piggies Ultimate Sandbox and is a Fan Game inspired by the original. I want to focus mostly on the sandbox part of Bad Piggies. My goal for the project is to create a game from scratch in C++, so that means the Game Engine has to be made too.

I use OpenGL as a renderer, with the help of `glfw` and `glad`.

The Project consists of multiple stages (Currently the project is in Stage 0):

Stage 0:
Complete the Game Engine

Stage 1:
Put many features from the original in the game

Stage 2:
Put own ideas and features in the game, and create a page on Itch.io

## Contribution
For now, I want to work alone because the game is in an early stage, perhaps I'll change that in the future.

There are some friends of mine to help me with the project, but as I said, they are my friends.

## Used libraries
Another one of my goals is to use as few libraries as possible. Here's the list of all libraries used in the project:
* stb (Image reading)
* glfw (OpenGL)
* glad (OpenGL)

## General overview of all important files
* [Main.cpp](https://github.com/CinTheDev/BPUS/wiki/Main.cpp) is where the program starts.
* [renderer.cpp](https://github.com/CinTheDev/BPUS/wiki/renderer.cpp) contains all the things related to rendering.
* [utils.cpp](https://github.com/CinTheDev/BPUS/wiki/utils.cpp) contains convenience functions, mostly templates.
* [vector.h](https://github.com/CinTheDev/BPUS/wiki/vector.h) is a header-based file managing mathematical vectors.
* [Object](https://github.com/CinTheDev/BPUS/wiki/Object) is the layout for custom Objects.
* [Object_Manager](https://github.com/CinTheDev/BPUS/wiki/Object_Manager) is a static class that manages all objects.
* [Object_behavior](https://github.com/CinTheDev/BPUS/wiki/Object_behavior.cpp) is a location for all custom Object classes.
* [game.cpp](https://github.com/CinTheDev/BPUS/wiki/game.cpp) is where the game class is.

# Workflows
## Creating objects
1. Create a pointer for the object, as the pointer type you can either choose [Object](https://github.com/CinTheDev/BPUS/wiki/Object) or the required custom Object. If you chose to use [Object*](https://github.com/CinTheDev/BPUS/wiki/Object) as the type, then you can change the type of custom Object of it if you want to. The other option limits the reconstruction to the given custom Object.
2. Initialize the pointer with `new [Object type or plain Object if you want the object to do nothing]`
3. Call `Obj_M::create([pointer]);`

## Recreating objects
1. Call `delete` on the object pointer (we don't want any memory leaks)
2. Use the constructor on the object again. If the type is just plain [Object](https://github.com/CinTheDev/BPUS/wiki/Object), you can use another constructor if you want to.

## Deleting objects
1. Call `Obj_M::remove([pointer])`
2. Delete the pointer (don't cause a memory leak)