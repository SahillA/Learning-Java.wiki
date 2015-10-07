	     Mutable
   Mutable object have fields that can be changed.
  When you have a reference to an instance of an object,the contents of that instance can be altered.
  Class mutable{
   Private int value;
      Public mutable(int value){
  This.value=value;
  }
   Getter and setter for value
   }
             	Immutable 
      Immutable objects have no fields that can be changed after the object is created.
   When you have a reference to an instance of object,the contents of that instance cannot be altered.
   Class immutable{
   Private final  int value;
  Public  immutable(int value){
   This.value=value;
  }
  Only getter
  }
   Difference between mutable and immutable in java….
   Immutable
  •	Imutable classes are those class who state can not be changed after initiation(object creation) .
  •	Immutable classes have only one state for whole life, so we can use these classes in multi threading code               without any data inconsistency.
  •	Immutable class do not required setter method.
  •	Immutable class are final no one can enterd them.
  •	Java itself provide many immutable classes(string,integer,boolean,float other wrapper classes).  
Mutable
  •	We can change the state of object after initiation in case of mutable classes.
  •	These classes are not thread safe so we should use proper synchronize block to access its member.   data(instance variable).
  •	Its recommended to create getter and setter methods in muttable class to embrace encopsulation.                                           