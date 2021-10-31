# Description
The shaderClass is used to create a shader.

# Includes
* glad.h
* string
* fstream
* sstream
* iostream
* cerrno

# Variables
    GLuint ID
This is the ID of the shader and is used by OpenGL

# Functions
    Shader(const char* vertexFile, const char* fragmentFile);
    void Activate();
    void Delete();

* *Shader()* is the constructor and takes the vertex and fragment shaders as arguments.
* *Activate()* activates the shader
* *Delete()* deletes the shader