# Description
This is a static class that manages the addition, deletion, and updating of all active objects. The class is called Obj_M and stands for, well, Object_Manager.
# Includes
* std::vector
* [Object.h](https://github.com/CinTheDev/BPUS/wiki/Object)

# Variables
    static std::vector<Object*> objects;
The only variable is the vector of all objects, only the pointers to the objects are stored. The vector is sorted after the objects' z variables.

# Functions
## Creation of objects
    static void create(Object* obj);
    static Object* create(Vector2 position, Vector2 size, Texture* texture);
* _create(Object* obj)_ simply adds an already existing object to the vector of objects.
* _create([More args])_ creates the object with the given arguments, adds is to the vector, and returns the pointer of the newly created object.

## Deletion of objects
    static void remove(Object* obj);
This function marks objects to be removed when all objects are done with being updated. This prevents accidental access to the object when it is already deleted.

## Updating of objects
    static void objects_update(UpdateArguments args);
This function calls the update function of all objects in the vector. It is automatically called in the [game loop](https://github.com/CinTheDev/BPUS/wiki/Main.cpp#the-main-function) and doesn't need to be used in another way.
