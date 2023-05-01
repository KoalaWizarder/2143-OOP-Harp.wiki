*Multiple Inheritance* is the ability of objects (classes) to inherit properties from multiple base- (or parent-) classes. For an example of this, one can think of classic role-playing games where the player is allowed to choose their species (human, elf, orc, etc.) and then their specialty (fighter, wizard, thief, etc.). Shown in the example below, the class `Character` inherits from both `Species` and `Specialty`, and thusly exists as its own object, which **is** a `Species` and a `Specialty`, plus extra functionality.
```
class Species{
   //Abilities/data based on specific species type
};
class Specialty{
   //Abilities/data based on specific specialty type
};
class Character : public Species, public Specialty{
   //Abilities specific to characters only 
};
```

One issue associated with *multiple inheritance* is the existence of the **Diamond Problem**. This issue becomes apparent when two classes (B and C) both inherit from a single class (A), and then are themselves both inherited into a single class (D). If, within `B` and `C`, the same function exists and is not overridden in `D`, how does `D` know which version of the function to use? The lines of inheritance than lead to this issue can be seen in the picture below:  
<img src="https://user-images.githubusercontent.com/45467263/235386755-1035fe1d-446f-4cb0-ad79-76da0d8652bf.jpg" width="200" >


