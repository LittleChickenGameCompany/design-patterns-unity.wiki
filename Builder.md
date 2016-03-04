# Builder (work in progress)

## References
* [source-making](https://sourcemaking.com/design_patterns/builder)
* [do-factory](http://www.dofactory.com/net/builder-design-pattern)

## Definition
Separate the construction of a complex object from its representation so that the same construction process can create different representations.

## Example
We want to be able to draw a bunch of shapes. The interaction of creating those shapes will remain the same, but we'll want to switch between multiple representations of those shapes, in this case a 2d and a 3d representation. We'll have to separate the logic of constructing the representation from the interaction.

_something about director and builder in this example, and the builder being abstract_

![Builder Cubes Example](http://i.imgur.com/rxOMJGJ.gif)