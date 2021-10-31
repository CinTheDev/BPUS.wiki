# Description
Image was previously directly used by the renderer, now it just temporarily holds info for `Texture`.

# Includes
* stdint.h
* cstdio
* utils.cpp

# Variables
    uint8_t* data = NULL;
    size_t size = 0;
    int w;
    int h;
    int channels;
* *data* is the image data
* *size* is the size of the data array
* *w* is the width of the image
* *h* is the height of the image
* *channels* is the number of channels in the image

# Functions
## Constructors
    Image();
    Image(const char* filename);
    Image(int w, int h, int channels);
    Image(const Image& img);
    ~Image();
* *Image()* creates an empty image
* *Image(const char* filename)* reads an image from the given path
* *Image(int w, int h, int channels)* creates an empty image with the given values
* *(const Image& img)* copies another image

## Other
    bool read(const char* filename),
This reads an image from the given path and sets the information accordingly. Returns true if the process was successful.