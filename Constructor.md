The *constructor* is special function designed to create a specific instance of a class within memory. This is done through the constructor initializing all data members associated with that class. Constructors are usually designed to accept parameters that will alter the final state of the object being created, as well as perform any starting processes that the object requires.  

Constructor syntax is different for each language, and one should refer to their language's documentation to view the specifics on how to properly write constructors inline. For instance, in many programming languages (such as C++), the user is able to overload the constructor, allowing for different initial functions to happen based on what parameters are passed in. 

In the following code (C++), one can see `2` viable constructors for the `triangle` class-object. The first allows for one `float` parameter, which will build an equilateral triangle, while the second allows for two `float` parameters, which will build a right-triangle based on the two inputs, calculate the hypotenuse, and store it in `sideC`.

```
#include <cmath>
#include <iostream>
using namespace std;

class Triangle{
   float sideA, sideB, sideC;
public:
   Triangle(float A){
      sideA = sideB = sideC = A;
   }
   Triangle(float A, float B){
      sideA = A;
      sideB = B;
      sideC = sqrt( (A * A) + (B * B) );
   }
}
```