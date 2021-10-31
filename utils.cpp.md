# Description
This file contains a lot of convenience functions that are used often, most functions are template functions. Therefore the file is included at the very beginning and is available to all other files.

# Includes
* [vector.h](https://github.com/CinTheDev/BPUS/wiki/vector.h)

# Functions
    template <class T> inline T* join_array(T* array1, int size1, T* array2, int size2)
    template <class T> inline bool outside(T min, T val, T max)
    inline bool outside(Vector2Int p, Vector2Int bound1, Vector2Int bound2)
    template <class T> inline T clamp(T min, T val, T max)
    template <class T> inline void swap(T* p1, T* p2)
    template <class T> inline T min_array(T* arr, int size)
    template <class T> inline T max_array(T arr[], int size)
    inline Vector2Int round_vector(Vector2 vector)
* *join_array()* combines two arrays and returns the result
* _outsied()_ determines whether a value is outside the given boundary
* _outside([Vectors])_ determines whether a point is outside the given area
* _clamp()_ looks if a value is outside the given boundary, and moves it inside if necessary
* _swap()_ takes two pointers and swaps their values
* *min_array()* returns the smallest value in the given array
* *max_array()* returns the largest value in the given array
* *round_vector()* returns the floored variant of a [Vector2](https://github.com/CinTheDev/BPUS/wiki/vector.h)