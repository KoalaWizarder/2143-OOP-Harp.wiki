A *member variable* refers to any variable (data member/method) that is bundled together forming a single unit. These come across either as *class variables*, which are singular variables shared among all instances of a single class, or as *instance variables*, which are variables specific to a single object of a class. In the example below, one can see cases of both types:

```
class Mustang{
   static int modelNo = 1;   //Class-variable used to keep track of model number
   string color;             //Instance-variable used to keep track of *this* Mustang's color
};
```