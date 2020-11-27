In the software development process, it is common to face challenges, and as time passes, through the experience gained, it is noticed that some of these problems are recurrent in different projects. For the solution of some of these, there are code patterns that have already been tested. These mechanisms are referred to as Design Patterns.

## What are Design Patterns?

Design Patterns are solutions to recurring problems that involve writing object-oriented code. This problem resolution is related to the modeling and structure of the code, helping for a more flexible architecture, making the code more testable, separated in responsibilities, and with low coupling, thus respecting the SOLID patterns.
It is then a high-level definition of how a common problem can be solved.

### Objective
The purpose of these Design Patterns is not to reinvent the wheel, but to apply a solution with good code design.

### Origin
This concept of patterns was introduced by four developers called "Gang of Four" (GoF) who wrote the book "Design Patterns: Elements of Reusable Object-Oriented Software" in order to catalog problems common to software development projects and how to solve them.
Today this concept has 23 fundamental standards.
  
![](https://miro.medium.com/max/1050/1*SPrJy2ScYlqKoy_wdvFyRQ.png)

(Source: https://medium.com/@djesusnet/design-patterns-gof-o-que-s%C3%A3o-e-quais-os-benef%C3%ADcios-9cd0cfdd6ebf)
(Image caption: "Each letter represents a pattern family that will be described in more detail in the 'Design Patterns Family' section of this post: C = Creational Design Patterns / B = Behavioral Patterns / S = Structural Design Patterns")
  
Some of these patterns are used a lot and others not so much. There are currently more than 80 known patterns, which in general are variations of the 23 GoF patterns.

## What are the benefits?

1. Design patterns are models that have been previously used and tested, so they can represent a good productivity gain for developers, shortening the way for new features.
2. Using these patterns also contributes to the organization and maintenance of projects, as these patterns are based on a low coupling between classes and standardization of the code.
3. In addition, with standardized terms, technical discussions are facilitated. Citing the name of a design pattern is more practical than explaining its entire behavior.
  
## Design Patterns Family:
### Creational Patterns:
They provide ways to create an object and how it will be instantiated. Some of the most used patterns of this type are Abstract Factory, Factory Method, and Singleton. Below is a snippet of code that represents the Factory Method pattern:
* Factory Method
   * Creates an instance of several class derivations. The abstract class can provide a standard object, but each subclass can instantiate an extended version of the object.

_Code file: FactoryMethod.cs_

### Structural Patterns:
They manage the composition of objects by inheritance and interfaces for different functionalities. The most common are: Adapter, Facade, and Composite. The following code snippet illustrates what the Adapter pattern represents.
* Adapter
   * Compatible objects of different interfaces. It is a smart way to adapt a change in the application, without having to change the main class.

_Code file: Adapter.cs_

### Behavioral Patterns:
They deal with interactions and communication between objects in addition to the division of responsibilities. The following patterns can be mentioned here: Command, Strategy, and Observer. The next one will show a practical use case for the Observer pattern.
* Observer
   * One way to notify changes to a number of classes. Every time the abstract class changes, the list of subscribed observers is notified.

_Code file: Observer.cs_

## Outros Design Patterns
On the website, https://www.dofactory.com/net/design-patterns are listed several other types of Design Patterns, with examples of real-world code written in C#, UML diagrams, as well as their frequency of use.

> It is worth noting that these standards should only be used with knowledge and if necessary, as they result in greater code complexity, sometimes unnecessarily.

## Conclusion
Knowing Design Patterns is extremely important in the development of any software today. The demand for computer services is increasingly demanding and compliance with these standards raises the level of delivery quality.
The use of these mechanisms saves working time and helps in organizing the source code. In addition to providing a common language during documentation and technical discussions.
The ideal for a developer is not to decorate them all, but to know that they exist and how it is possible to apply them.

## Reference: 
Software Architecture Fundamentals Course, Desenvolvedor.io.