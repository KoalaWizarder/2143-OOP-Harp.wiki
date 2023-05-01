The `static` keyword allows for variables of a class to be instantiated *before* any objects of that class are created within memory. This has two main uses, the first of which is the creation of *Class Variables*, which serve as singular data points shared across ALL instances of a class. An example of this can be thought of when considering a `Student` class, which might contain the static variable `int studentCount`, which keeps track of the total amount of students enrolled in a school. When used in this way, the data is *shared* across every instance 
```
class Student{
   static int studentCount = 1;
};
```

The other primary use the creation of static methods, which allow for methods to be called without first creating an object of that class. For this, one can think of a helper class that contains several methods needing to be used within a program that don't necessarily require an actual object to be held in memory that the methods work upon. An example of this can be found in the code block below where the class `MathFunctions` contains the method `fact()` that returns the factorial of any integer using a ternary operator:
```
class mathFunctions{
public:
   static int fact(int n){return ((x == 1) ? 1 : n * fact(n-1) );}
};

int main(){
   int x = 5;
   cout << mathFunctions::fact(x) << '\n';
```

Note that since `mathFunctions` is NOT initialized as an actual object in memory, you must use the `className::methodName()` so the compiler knows what function to use. Normal syntax (if the method was not static) would first require the initializing of a `mathFunctions` object, and then the calling of `fact()` that pertains to that specific copy of `mathFunctions` as seen below:
```
class mathFunctions{
public:
   int fact(int n){return ((x == 1) ? 1 : n * fact(n-1) );}
};

int main(){
   int x = 5;
   mathFunctions helper;
   cout << helper.fact(x) << '\n';
```