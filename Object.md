# Description
This class is a general layout for an Object and is therefore designed to be inherited from.

# Includes
* [Texture.h](https://github.com/CinTheDev/BPUS/wiki/Texture)

# Structs
    struct UpdateArguments {
        GLFWwindow* window;
        float deltatime;
    };
This struct is used for update functions and contains the window and the delta time (The time used to render one frame).

# Variables
    public:
        Vector2 position;
        Vector2 size;
        float rotation;

        Texture* image;
        int z;

* _position_ is the general position in world coordinates, located at the bottom left of the sprite.
* _size_ is the general size in relative coordinates.
* _rotation_ is the rotation of the object in degrees. Higher values turn it counter-clockwise.
* _image_ is the sprite for the object.
* _z_ is the draw order compared to other objects. A lower value means it gets drawn on top of other objects.

# Functions
## Constructors
    Object(Vector2 pos, Texture* img, Vector2 s, float r);
    Object(Vector2 pos, Texture* img, Vector2 s);
    Object(Vector2 pos, Texture* img);
    ~Object();
All constructors do the same thing, but the ones with fewer parameters use standard values.
* _pos_ is the position of the object
* _img_ is a pointer to the texture of the object
* _s_ is the scale and normally `(1, 1)`
* _r_ is the rotation and normally `0`

## Virtual functions
    virtual void init();
    virtual void update(UpdateArguments args);
These two functions should be overwritten when the class is inherited. When no overriding happens, the functions won't do anything.

* _init()_ is called when the object is added to the Object_Manager (not when constructed)
* _update()_ is called every frame and carries some useful variables as a parameter.

# Operators
    bool operator==(const Object& o);
    bool operator!=(const Object& o);
These operators compare two objects and return true **when the addresses are equal**, not the values.