# Description
This is used to store a Texture used by OpenGL.

# Includes
* glad.h
* glfw3.h
* Image.h
* shaderClass.h

# Variables
    GLuint ID;
    GLenum type;
* *ID* is used by OpenGL
* *type* stores the type of the texture

# Functions
    Texture(const char* image, GLenum texType, GLenum slot, GLenum format, GLenum pixelType);
    void texUnit(Shader& shader, const char* uniform, GLuint unit);
    void Bind();
    void Unbind();
    void Delete();
* *Texture()* is the constructor and sets all the values given as parameters
* *texUnit()* assigns the texture to the texture unit
* *Bind()* Binds the texture
* *Unbind()* Unbinds the texture
* *Delete()* deletes the texture