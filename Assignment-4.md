	Abstract  in Java
                 An abstract is a class that is declared abstract,it may or may not abstract method.
An abstract is a method that is declared without an implemention ,without braces,and followed by a semicolon.
 If a class includes abstract method
                    Pulic class abstract methods{
………………..}
When an abstract class is subclasss usually provides implemantations for all of te abstract methods in its parent class.
•	Abstract class Gerapicobject{
Int x,y;
Void moveTo(int newx,int newy);{
……………..}
Abstract void draw();
Abstract resize();   }
Class circle extends Graphicobject{
Void draw()
{……………
…………….}
Void resize()
{….
…………….}
	Interface in java….
In java programming language an interface is a reference type,similer to a class ,that can contain only constants,method signature,default signatures,default methods, static methods and nested types.
Method bodies exist only for default method and static method interface cannot be instantianted,they can be only implemented by class or extended by other interface.
	Note that the method signatures have no braces and are terminated wit a semicolon.
•	Pulic interface OperatorCar{
……….}
An interface consists of modifias,the keyword interface.interface can be use in any class in java packege.
