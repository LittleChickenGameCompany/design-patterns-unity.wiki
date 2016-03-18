# Builder (work in progress)

## References
* [source-making](https://sourcemaking.com/design_patterns/builder)
* [do-factory](http://www.dofactory.com/net/builder-design-pattern)

## Definition
Separate the construction of a complex object from its representation so that the same construction process can create different representations.

## Example
Let's say we want to be able to draw a bunch of shapes. The user input to create those shapes will remain the same but we'll want to switch between multiple representations of those shapes. In this case a 2d and a 3d representation. We'll have to separate the logic of constructing the representation from the interaction.

The builder patterns provides a clear and distinctive solution for this problem. An Abstract Builder class will define the functionality of adding the shapes. Two implementation classes will do so in their own unique manner (either 2d or 3d). A director class will then use the Abstract Builder of choice based on user input.

By making the Abstract Builder class store its history of actions, we can easily repeat 

![Builder Cubes Example](http://i.imgur.com/YjUlfpv.gif)