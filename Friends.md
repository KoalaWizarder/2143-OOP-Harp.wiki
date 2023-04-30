*Friends* primarily exist as a class-concept within the C++ language. First, one must remember that the default state of variables for classes is set to `private`. This means that the only functions able to access those private variables must exist within that same class. In the following code, the `Robber` method `steal()` wouldn't compile as the `Bank` object keeps its treasure as a `private` data member. 
```
class Bank{
private:
   float treasure = 1000000;
};
class Robber{
private:
   float personalFunds = 0;
public:
   void steal(float amount, Bank &bank){
      bank.treasure -= amount;
      personalFunds += amount;
   }
};
```

Using the `friend` keyword, one is able to alter the standard behavior of `private` data members in various ways. The first is the "friend-ing" of an entire class. For this, one would add `friend class className;` to the definition of the class *giving* access to another class. What this would do is give access to the private data members of the first class to *EVERY* instance of the second class. Using our example of a `Bank` and `Robber` class, one can see the logic below. With this change, any `Robber` object is able to access the `Bank` object's `treasure`.
```
class Bank{
private:
   float treasure = 1000000;
public:
   friend class Robber;      //<-----Emphasis here
};
class Robber{
private:
   float personalFunds = 0;
public:
   void steal(float amount, Bank &bank){
      bank.treasure -= amount;
      personalFunds += amount;
   }
};
```

Another way the `friend` keyword can be used is to "friend" only specific methods within a class that then allow those methods to access private data of that class. The proper syntax for this depends on if the method being given access is within another class or is considered "global." The following example is for the first case `friend returnType otherClassName::methodName()`. This gives access only to the specific method. In the example below, what this means is that the only way for the `Robber` to access `Bank.treasure` is to use the `bribeSecurity()` method, which takes 10% off the final total that the `Robber` is able to steal:
```
class Bank{
private:
   float treasure = 1000000;
public:
   friend returnType Robber::bribeSecurity(float amount, Bank &bank);
};

class Robber{
private:
   float personalFunds = 0;
public:
   void steal(float amount, Bank &bank){
      bank.treasure -= amount;
      personalFunds += amount;
   }
   void bribeSecurity(float amount, Bank &bank){
      bank.treasure -= amount;
      personalFunds += (amount * 0.9) ;
   }
};
```