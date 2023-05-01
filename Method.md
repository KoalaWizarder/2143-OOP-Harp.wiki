A *method* is function that is defined as being part of a single class, and is available to be used by any object of that class. In the following example, we can see that the `Hero` class contains the method `takeDamage()` which accepts an `int`, then alters the `Hero`'s health based on the number passed in.

```
class Hero{
   int health = 100;
public:
   void takeDamage(int damage){
      health -= damage;
   }
};
```

Note that, unless the variables being acted upon are *class variables* (*static*), the method will only affect that specific object's variables. Also, just like variables, methods do not have to be `public`, and can exist just as well being `private` or `protected`, as long as they can access their needed components.