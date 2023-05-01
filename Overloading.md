*Overloading* is a type of polymorphism within programming where the user is able to use the same name for a function while changing the accepted parameters, and therefore, the final outcome.  

For instance, in the following code, one can see how the `Triangle` class contains two constructors. The first is the default constructor, and allows for the building of an equilateral triangle with no input parameters needed from the user. The second constructor, however, serves as an *"overloaded"* constructor, allowing users to build a right triangle by entering two `float` parameters that the constructor then performs calculations upon to get the length of the hypotenuse:
```
#include <cmath>
#include <iostream>
using namespace std;

class Triangle{
   float sideA, sideB, sideC;
public:
   Triangle(float A = 5.0){
      sideA = sideB = sideC = A;
   }
   Triangle(float A = 5.0, float B = 5.0){
      sideA = A;
      sideB = B;
      sideC = sqrt( (A * A) + (B * B) );
   }
};
```