# Description
This is a header-based file containing four structs: Vector2, Vector2Int, Vector3, Vector3Int. These are what they sound like, vectors with 2 or 3 values called _x, y, and z_. The int versions used integers instead of doubles. I will write sometimes write general for all 4 structs, and sometimes specific for one struct because they are very similar.

# Includes
* std::string

# Variables
The Vector2 versions have two variables called x and y, and the Vector3 versions have three called x, y, and z. The types are according to their struct, i. e. Vector2 has `double x, y;` and Vector2Int has `int x, y;`

# Functions
Since all the constructors are named differently but do the same thing, I will only write Vector(), which represents all four types.
## Constructors
    Vector();
    Vector([Arguments]);
    ~Vector();
* _Vector()_ generates a Vector with all its values set to zero.
* _Vector([Arguments])_ generates a Vector and sets its values to the given values.
## Length
    std::string str();
    double len();
    double sqrlen();
    Vector normalized();
    void normalize();
* _str()_ returns a string with the values in it.
* _len()_ returns the length of the vector.
* _sqrlen()_ returns the squared length of the vector, used to avoid the nasty `sqrt()` call. Use squared length only for comparing another squared length.
* _normalized()_ returns the Vector with the values modified that the length is equal to 1. The direction is kept during the process.
* _normalize()_ returns nothing but directly normalizes the vector.
## Other
    Vector2 rotate(float angle);
    Vector todouble()
* _rotate()_ is exclusive to Vector2 and returns the rotated vector.
* _todouble()_ is located only in the integer variants and returns the regular version with its values in it.