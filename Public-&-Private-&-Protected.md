These all refer the possible *access modifiers* a class-object is able to have in a program. These modifiers allow or otherwise restrict the location from where each variable within a class is able to be altered/read.

- **Private** -> Variables under this specifier can ONLY be accessed by methods within this class. Trying to use or alter these values usually rely on methods labeled as "setters" and/or "getters" in the class that have the ability to affect these values
- **Protected** -> These variables have the same exclusions as those listed under `private`, yet are also able to be read/altered by subclasses that inherit from this base class, if any exist. 
- **Public** -> 

| Access Specifier | Description |
| :----------- | ----------- |
| **Private** | Variables under this specifier can ONLY be accessed by methods within this class. Trying to use or alter these values usually rely on methods labeled as "setters" and/or "getters" in the class that have the ability to affect these values       |
| **Protected**   | These variables have the same exclusions as those listed under `private`, yet are also able to be read/altered by subclasses that inherit from this base class, if any exist.   |
| **Public**   | These variables have NO exclusions as to what parts of the program are able to access/change them   |