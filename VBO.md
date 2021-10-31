# Description
VBO stands for Vertex Buffer Object and is used to store the vertices.

# Includes
* glad.h

# Variables
    GLuint ID;
This is the ID of the Vertex Buffer, which is used by OpenGL.

# Functions
    VBO(GLfloat* vertices, GLsizeptr size);
    void Bind();
    void Unbind();
    void Delete();
* _VBO_ is the constructor and constructs the VBO
* _Bind()_ binds the VBO
* _Unbind()_ unbinds the VBO
* _Delete()_ deletes the VBO