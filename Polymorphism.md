*Polymorphism* exists as a core concept of Object-Oriented Programming, and refers to the ability of a program to use different variables at various times to accomplish tasks that, at first glance, appear to be the same. In general, there are two types: dynamic (also called 'runtime') polymorphism, and static (compile-time) polymorphism. Even through these two types, polymorphism can be seen in vastly different ways. A breakdown of 'when' various polymorphism happens can be seen in the picture below:

<img src="https://user-images.githubusercontent.com/45467263/235392149-f4c83924-8936-44f4-8362-791297fba236.png" height="300">
<br>
<br>
<br>
<br>
  
This next picture will serve as a sort of inspiration for the following code blocks that show how this very picture could be expressed inline (C++).  
<img src="https://user-images.githubusercontent.com/45467263/235392157-9ddd083c-8fe8-4230-b49e-26a72273f7bd.jpg" height="200">

One such way is through *overloading*, which is the ability of the program to know which one of several methods with the same name to use based on the input parameters when called. In this example, the specific object-type passed in as a parameter when using the `Commands.speak()` method will dictate which `speak()` command will be used.
```
#include <iostream>
using namespace std;

class Duck{
   //Duck implementation
};
class Dog{
   //Dog implementation
};
class Cat{
   //Cat implementation
};
class Commands{
public: 
   void speak(Duck &duck) {return "Quack!";}
   void speak(Dog &dog) {return "Woof!";}
   void speak(Cat &cat) {return "Meow!";}
};
```

Another way is through *overriding*, which is the ability of a program to know which method to use in an inheritance hierarchy. This is usually done the use of the `virtual` keyword. In the example below, we can see that the base class `Commands` contains a `virtual` method named `speak()`. When called by itself, the error message will print. Yet, when `speak()` is called as part of one of the subclasses (`Duck` or `Dog`) the proper output will be seen. (Please note I am leaving out `Cat` in this example, yet the same thinking directly applies)
```
#include <iostream>
using namespace std;

class Commands{
   //Animal private data here
public:
   virtual void speak(){
      cout << "No proper animal selected!" << '\n';
   }
};

class Duck : public Commands{
   //Duck private data here
public:
   void speak(){
      cout << "Quack!" << '\n';
   }
};
class Dog : public Commands{
   //Dog private data here
public:
   void speak(){
      cout << "Woof!" << '\n';
   }
};
```