The `virtual` keyword allows for easy overriding of specific functions as a subclass inherits the properties of the base class. When declared, virtual methods are generally *meant* to be overridden by any derived classes, and so the compiler will know to "overlook" any of those methods when attempting to run a method. An example can be found below:
```
class BaseClass{
public:
   virtual void print(){ 
      cout << "Printing from the Base Class!" << '\n';
   }
};
class subClass : public BaseClass {
public:
   void print(){
      cout << "Printing from the Sub Class!" << '\n';
   }
};

int main(){
   subClass foo;
   foo.print();    //Output -> "Printing from the Sub Class!"
}
```