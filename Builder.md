# Builder (work in progress)

## References
* [source-making](https://sourcemaking.com/design_patterns/builder)
* [do-factory](http://www.dofactory.com/net/builder-design-pattern)

## Definition
Separate the construction of a complex object from its representation so that the same construction process can create different representations.

## Example
Let's say we want to be able to draw a bunch of shapes. The construction (user input) to create those shapes will remain the same but we'll want to switch between multiple representations of those shapes. In this case a 2d and a 3d representation. We'll have to separate the logic of constructing the representation from the interaction.

The builder pattern provides a clear solution for this problem. An abstract Builder class will demand an implementation of constructing the shapes. Builder implementation classes will have their own unique implementations (in our case, a Flat and a Pop implementation). A director class will then use the Builder of choice stored in as the abstract type so it can easily be refactored and even switched during run-time.

![Builder Cubes Example](http://i.imgur.com/YjUlfpv.gif)
![Builder UML](http://i.imgur.com/mveE8b6.png)