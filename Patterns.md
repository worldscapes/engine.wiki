This section describes design patterns regularly used in Engine.

# API objects

**API object** encapsulates logic related to some responsibility with state needed for it. It's needed to provide API to interact with encapsulated logic while having it abstracted.

This pattern is implemented using Typescript abstract classes to reexport nested API object methods.

While state encapsulation can be done using closures, it's much easier to work with objects when making APIs. This way we see object as namespace or module.

When using API objects entities should rely on dependency injection. Actual API object can be created in entity itself, but there still should be way to probide custom implementation from outside.

```typescript
constructor(private ecr: ECR = new BasicECRImplementation()) {}
```

# Structures

**Structure** is a class that provides convinient way to create data structures with custom typing. Why are they needed:
1. Convinient way to create objects
2. Provide built in functionality to serialize object type and make it persistent

Another approach to do that could be builder functions that basically take data and return plain object, but this way data type cannot be checked and we need to check object structure.

What deffers Structures from regular OOP classes?
1. They should not rely on inheritance, since it brings a lot of complication and design problems into app. If you just need polymorphism without type checking, you can implement common interface. 
2. We don't check class by prototype, but only by class name
2. They should not contain any logic at all. Everything it does is using constructor to create data structure to be used further, class is needed for type checking. **Any additional logic should be implemented elsewhere.**

To represent inheritance chain array of types can be used. It can be usefull when we need to define objects which are from some subset (Component, Resource, Command and so on). Such inheritance does not bring problems because we don't inherit logic.

### Pros
- Faster type checking because it simply compares string literals
- Type is serialized from a box and can be sent via network or saved

# Inheritance vs Composition

Whenever it's possible Composition should be used over Inheritance. The problem with Inheritance is: you cannot inherit several pieces of functionality at once, which at some point leads to feature blocking. 

Inheritance is nice tool to implement abstraction which allows to have several implementations of one API.

### Example
```ts
abstract class SomeAbstractClass {
  abstract functionalityYouNeed();
}

// Instead of
class SomeBadImplementation extends SomeAbstractClass {
  functionalityYouNeed() { // Implementation };

  someAdditionalFunctionality() {};
}

// Better to go with
class SomeGoodImplementation extends SomeAbstractClass {
  functionalityYouNeed() { // Implementation };
}

class ThatComposesFunctionalityYouNeed {

  // Put your implementation into a field
  someImplementation: SomeAbstractClass = new SomeGoodImplementation(); // Can be replaced or injected later
  
  // More fields can be added later

  someAdditionalFunctionality() {};
}
```