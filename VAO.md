# Description
VAO stands for Vertex Array Object and is used by the renderer as a Vertex Array.

# Includes
* glad.h
* [VBO.h](https://github.com/CinTheDev/BPUS/wiki/VBO)

# Variables
    GLuint ID;
This is the ID of the Vertex Array, which is used by OpenGL.

# Functions
    void LinkAttrib(VBO& VBO, GLuint layout, GLuint numComponents, GLenum type, GLsizeiptr stride, void* offset);
    void Bind();
    void Unbind();
    void Delete();
* _LinkAttrib()_ links a [VBO](https://github.com/CinTheDev/BPUS/wiki/VBO) to the VAO. The given layout is used.
* _Bind()_ binds the VAO
* _Unbind()_ unbinds the VAO
* _Delete()_ deletes the VAO