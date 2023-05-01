Inheritance refers to the `is-a` relationship between different objects within a program. Usually this is seen as a type of hierarchy where a sub-class is *derived* from, and therefore still *is* a version of its base-class. In the picture below, one can see this shown in the way that `Dog` and `Lion` are both different classes by themselves, yet are both considered as an `Animal`, which means that they contain the same properties as any `Animal` would while retaining their own separate properties such as `Dog.owner` or `Lion.jungleName`.

<img src="https://user-images.githubusercontent.com/45467263/235382004-690b4dad-fb8a-4bc7-8348-c69bdb719c6c.png" width="600" >

```
class Animal{
...
};
class Dog : public Animal{
...
};
class Lion : public Animal{
...
};
```

Note that this is different than the concept of Composition, which relies on the 'has-a' relationship between objects.