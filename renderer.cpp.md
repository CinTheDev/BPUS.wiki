# Description
Here are all the important things related to rendering located.

# Includes
* [Object_Manager.h](https://github.com/CinTheDev/BPUS/wiki/Object_Manager)
* [Object_behavior.cpp](https://github.com/CinTheDev/BPUS/wiki/Object_behavior.cpp)

# Variables
    Obj::Camera* camera;
    GLuint sqrIndices;
* *camera* is the camera object which contains some important variables and functions for rendering
* *sqrIndices* is the draw order for a square, it is used to render objects.

# Structs
    struct RenderArguments {
    public:
        GLFWwindow* window;
    };
This is a collection of all things needed to render, currently there is only one thing, the window.

# Functions
    Vector2 camOperations(Vector2 point);
    GLfloat* calcObjectVertices(Object* obj);
    static void render(RenderArguments args);
* *camOperations()* applies the necessary translations to the given point.
* *calcObjectVertices()* takes an object and returns all the vertices for it to render.
* *render()* is called by [Main.cpp](https://github.com/CinTheDev/BPUS/wiki/Main.cpp) and renders all Objects to the screen.