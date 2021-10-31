# Description
EBO stands for Element Buffer Object and is used to store indices.

# Includes
* glad.h

# Variables
    GLuint ID;
This is the ID of the Element Buffer, which is used by OpenGL.

# Functions
    EBO(GLuint* indices, GLsizeptr size);
    void Bind();
    void Unbind();
    void Delete();
* _EBO()_ is the constructor and constructs the EBO.
* _Bind()_ binds the EBO
* _Unbind()_ unbinds the EBO
* _Delete()_ deletes the EBO