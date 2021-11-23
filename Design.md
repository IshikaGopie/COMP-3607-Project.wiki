# Design

##  Conforming to SOLID design principles.
The design of the FileFixer application tries its best to conform to the SOLID design principles to increase code readability and reusability. In order to conform to the Single Responsibility Principle, most classes consist of either one or two methods that are tightly coupled and usually serve a singular purpose. This also facilitates the Open/Closed Principle, as each operation is delegated to their respective class. Each class is also delegated their own interface. These interfaces or supertypes are used throughout the source code to declare their subtype's instances at compile-time, therefore fulfilling the Liskov Substitution Principle. The use of these supertypes also fulfils the Dependency Inversion Principle as both high-level and low-level modules depend on an abstraction instead of a concrete class. Lastly, subtypes only use supertypes they fully implement, thereby fulfilling the Interface Segregation Principle.

## Design Patterns
Two design patterns were implemented during the development of the FileFixer application.