# Abstract Factory

## References
* [source-making](https://sourcemaking.com/design_patterns/abstract_factory)
* [do-factory](http://www.dofactory.com/net/abstract-factory-design-pattern)

## Definition
Provide an interface for creating families of related or dependent objects without specifying their concrete classes.

## Example
Let's say we have a gun class that can be set to shoot a type of projectile. To be able to add additional projectile types without having to alter the gun's implementation, the gun is going to have to reference an abstraction of the projectile it is going to shoot. But to instantiate the projectile without having the concrete type in the implementation of the gun, the gun is going to need a separate element that instantiates the projectiles for it. This element is called an Abstract Factory.

Of course, in Unity, we can just assign the prefab which can be instantiated and we would not have to worry about the constructor method. But even in this case the Abstract Factory can be useful to swap the configuration of a set of instantiate-able objects at run-time.

![Abstract Factory Gun Example](http://i.imgur.com/0PfZwSH.gif)
![Abstract Factory](http://i.imgur.com/lontgqi.png)