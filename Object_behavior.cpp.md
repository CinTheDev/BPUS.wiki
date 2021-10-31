# Description
Here are all object classes located, they should be defined in the namespace. The classes must be derived from [Object](https://github.com/CinTheDev/BPUS/wiki/Object)

# Object layout
    class [Name] : public Object {
        using Object::Object;
        // Variables here

        void init() override {}

        void update(UpdateArguments args) override {}
    };

    {...}

    // Use only when required to
    void [Name]::init() {}
    void [Name]::update(UpdateArguments args) {}

The layout above is used to create custom objects. The class must derive from [Object](https://github.com/CinTheDev/BPUS/wiki/Object) and use [its constructors](https://github.com/CinTheDev/BPUS/wiki/Object#constructors).
The two functions are virtual and can be overwritten.
* _init()_ is called when the object is added to [Obj_M](https://github.com/CinTheDev/BPUS/wiki/Object_Manager)
* _update()_ is called every frame.

You can also create other functions and variables inside the class, and call them from outside if they are public.

In some cases, the object [creates other objects](https://github.com/CinTheDev/BPUS/wiki#creating-objects), and for that, the created object class must be above the creating object. If that is inconvenient, the functions must be defined below all classes in the intended area.

# Input
If you want to get Input (usually inside an update function), use the following method:

    if (glfwGetKey(args.window, GLFW_KEY_[Key]) == GLFW_[State]) { ... }
Where [Key] should be the required key, and [State] can be either PRESS or RELEASE