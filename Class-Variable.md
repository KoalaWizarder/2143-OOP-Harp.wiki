*Class Variables* (also called *Static Variables*) are specific type of variables that are shared by all instances of a single class. This singular variable, if altered, would be altered for other classes as well. 

In order to set a variable as a *Class Variable* (for C++), one must precede the data type of that specific variable with the keyword `static` (ie `static` `int counter = 0;`). What this does is allocate storage for the variable at the same level as the class definition itself, rather than at the 'instance' level, meaning that the information can be accessed by each version of that object, just like the class definition itself. 

For an example, one can think of a `Student` class as having a counter that keeps track of the total amount of `Student`'s enrolled at a certain school. This counter would be increased by `1` each time the `Student` constructor is called, symbolizing the 'enrollment' of a student into the school.   
```
class Student{
   static int totalStudents = 0;
.
.
.
public:
   Student(){
      totalStudents += 1;
   }
}
```

