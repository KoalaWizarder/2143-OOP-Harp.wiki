Composition refers to the 'has-a' relationship between different objects within a program. When designing classes, programmers will dictate what attributes make up a specific object and, while those attributes can be normal data types, they are just as often user-defined objects themselves. If one were to make a `Car` class, for example, it could contain the attributes of `Engine` and `ACsystem` that exist as separate objects in their own rights. 
```
class Engine{
   //Engine code here
}
class ACsystem{
   //ACsystem code here
}
class Car{
   Engine engineType;
   ACsystem ACtype;
   //Rest of Car code here
}
```

Note that this is different than the concept of Inheritance, which relies on the 'is-a' relationship between objects.