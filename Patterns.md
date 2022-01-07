This section describes design patterns regularly used in Engine.

# API objects

**API object** encapsulates logic related to some responsibility with state needed for it. It's needed to provide API to interact with encapsulated logic while having it abstracted.

This pattern is implemented using Typescript abstract classes to reexport nested API object methods.

While state encapsulation can be done using closures, it's much easier to work with objects when making APIs. This way we see object as namespace or module.

When using API objects entities should rely on dependency injection. Actual API object can be created in entity itself, but there still should be way to probide custom implementation from outside.

```typescript
constructor(private ecr: ECR = new BasicECRImplementation()) {}
```

# Typing

## Structures (deprecated)

> Not proved to be viable for checking types because types are removed when sent by network. 
> Object type information should be persistent and easily serializable
>
> Instead of using structures additional abstraction can be done to provide convinient API for checking object type. See **Typing tools** below

**Structure** is a class that provides convinient way to create data structures. Why are they needed:
1. Convinient way to create objects
2. Allow to check data type of object in runtime, because things as Type and Interface do not exist in runtime when using Typescript

Another approach to do that could be builder functions that basically take data and return plain object, but this way data type cannot be checked and we need to check object structure or use magic strings, which complicates things.

What deffers Structures from regular OOP classes?
1. They should not rely on inheritance, since it brings a lot of complication and design problems into app. If you just need polymorphism without type checking, you can implement common interface. 
2. They should not contain any logic at all. Everything it does is using constructor to create data structure to be used further, class is needed for type checking. **Any additional logic should be implemented elsewhere.**

## Typing tools

For purpose of keeping data types serializable Engine provides set of Typing tools which allow user to create and check custom data types.

Type is attached to object as string literal. This literal can be used later to check type of an object. 

_To represent inheritance chain array of types can be used._ **Do we need inheritance?**

### Pros
- Faster object creation because it does not rely on prototypes -> does not have creation overhead
- Faster type checking because it simply compares string literals

### Cons
- User needs to maintain object structure integrity himself since it's not checked by typing