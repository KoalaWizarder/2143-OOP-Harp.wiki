An *instance-variable* is a type of variable that is specific to each separate object of a single class. Each time an object of a class is created within a program, a new location in memory is reserved for these variables and is separate from any other copy of that class. As such, this means that any changes done to an object's instance-variable will not be reflected in other versions of that object. The code block below highlights this behavior:
```
class Hero{
public:
   int health = 100;
};
int main(){
   Hero arthur;
   Hero merlin;
   arthur.health -= 50;
   
   cout << arthur.health << '\n';    //50
   cout << merlin.health << '\n';    //100
}
```

As each `Hero` object contains its own instance copy of `health`, any change done to the health of `arthur` will NOT be done on `merlin`.