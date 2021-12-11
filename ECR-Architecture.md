Entity-Component-Rule architecture is pattern that is used for organizing world state and it's updates. 

> ECR is based on Entity-Component-System pattern.
> <details>
>   <summary> Read more </summary>
>   The idea is that Systems are just changes and conditions on which those changes happen. Why do we need to couple them then?
>
>   We split Systems into smaller parts which describe each separate world simulation Rule.
>   More to it, we split each Rule condition and effect. This is important because Engine can use conditions for further optimizations.
>   
>   What this pattern gives us: 
>   - Improved extensibility
>   - Space for optimization on large sets of objects (though little performance overhead because of additional function calls)
>   - Improved testability
>   - Ability to enable / disable features one by one when needed
>   - And most importantly, clearer picture of simulation logic
> </details>

Game world state is reflected by _**Entities**_, which are game objects (stored as numberic IDs) that group _**Components**_. _**Components**_ are plain structures that hold game state and describe related Entity. _**Components**_ are processed by _**Rules**_, which are pure functions grouped in pipeline and called by Engine every world tick. They take set of _**Components**_ and update them accordingly.

**Entity** - numeric ID that groups components related to it. Id is needed to refer entities in other entity components.

**Component** - plain structure that describes properties (state) of the entity.

**System** - logic that iterates over components each tick and updates them according to some internal rules.

Generally, user extends game with this architecture this way:
* Create / change components to describe game objects in more wide way, add some additional properties to them
* Create / change systems to define additional game world logic

Entities can be initialized as pre-defined Archetypes or created by combining Components.

Benefits:
- Separates logic from state
- Favors composition
- Makes state easily serializable
- Logic is easily testable when rules are pure functions
- Systems do not explicitly depend on each other, allowing easy logic extention
- Allows performance boost  in future because rules can be processed in parallel


Drawbacks:
- Components need to be designed carefully, as systems depend on their structure and will need to be changed when components change
- Order of system execution can change overall behaviour and need to be handled by engine user

If Systems are just simple changes with their conditions, then why to couple those changes? We can split them into smaller portions that just describe one change at a time. We can designate those changes as Rules on how game world progresses.

# Rules

**Rule** - structure that defines change logic and confitions on which this change should happen.

This way, we could for example enable / disable rules on by one. It would help to keep rules as pure functions, which can be especially great in making tests and logic organization.

Important thing that rules should depend on query protocol and not on exact querying implementation. This will allow engine to use different state implementations, therefore allow fast prototyping with space for optimization in future.

Rule conditions should be defined separately from change logic, so Engine can use it to optimize rule execution. Data can be structured accordingly right after the change so check performed once per change and not every tick. 

As with Systems, Rules can influence each other, so their order plays large role. To minimize that, user should think of input data itself when creating Rules and not about where it came from.

> Rules can lead to performance problems if each rule is handled separately, since they can use same components but iterate over them separately. Also, 
> if there are too many rules, pipeline can become crowded.
>
> To solve this, we can group those rules as RuleSets, which are basically array of rules that handle same data and on it called as small pipeline. It
> will allow to handle grouped rules in one iteration and organize them semantically.
>
> The main issue here is that rules can be interrelated and need each other's results.
>
> **Example:** 
> * Some rule needs to be applied only after collision rule detected collision. 
> * Characted is killed so it's not needed to calculate physics for it this frame, but physics system runs after health calculation.
>
> This can be solved several ways: 
> * Allow rules to pass events downstream.  
>   This can lead to problem when two rules need to pass some state to each other, but it should be solved another way around since it's most likely
>   the design issue. More to it, it's general for any pipeline since it's improssible to determine execution order (which is bad by default).
>   _But how to persist events if they are not part of game world state?_
>
> * Keep needed data inside of Components, so they can be used by other rule conditions.
>   _But can all cases be solved like this?_ 
>   It can make connections between rules not so clear. Also, some events cannot be easily related to existing components, so they will need to create 
>   extra Entities with components that just keep those events as world state. It might complicate game world structure and make it harder to understand >   which rules Components are related to.

> Another problem here is that calling each rule separately can create overhead because of function calls

# _Thoughts on_ Rule Sets

Rules can be grouped into role sets for several reasons:
1. Improved semantic structure
2. Easier rule management
3. Rules can share cache (Implicit dependencies, allow easy rule replacement while still using pure functions)

There can be Rule Sets of several types:
1. With same needed components
2. With shared cache

# _Thoughts on_ Order of execution

Order of execution is defined strictly by user, but can be optimized with multithreading if Engine knows components needed for rules.

*Important question here is: Should rules change state right after execution or only after entire tick?*

## External parallelisation

If rules process different components, they can be processed by different threads because they do not intersect.

If several rules process same components, second rule can start processing as soon as first rule processed them. 
Important: This cannot work if rule queries one entity with many (time entity and npc entities). Since time component can be changed as well, it blocks entire parallelisation. To solve that, **we need to designate components _to be read_ and _to be changed_**.

## Internal parallelisation

If one rule processes a lot of components, it can be parellilised to process them in several threads.

# Memory Optimization

It's important to note, that JS doesn't allocate memory linearly, so ECS loses it's benefit of linear data processing.

To solve this problem, component memory allocation can be delegated to Engine which can do custom linear data allocation using WebAssembly.

Though, to allow immutability, systems can create updated component instances as regular objects so they replace current component state (memory region) after system execution tick.

It's pretty expensive to pass data from WASM world to JS world, so all calculations on components should be performed on WASM side and data is taken to JS just on final stage before sending to client (on server-side) or presentation (on client side). More to it, only updated state should be passed to JS to get stable performance.

To allow all of that, systems should be written as pure WASM functions and components should be created on WASM side.
It can be done using AssemblyScript functions and classes.

> **To prove performance gain proof of concept needs to be done.**
>
> Result:  
> AssemblyScript not proved to be much faster. It can be faster then Javascript, but overall on large repeating data calculation JS outperforms AS. 
> But JS itself is much less stable in performance, it can vary from test to test by 50% sometimes. AS allows to achieve much higher stability in
> performance and do low level optimizations, but it makes user to care about more details.
> Also, JS performance can differ several times even with small unobvious code changes.
>
> If used with Multithreading, it's maybe possible to raise performance by parallel System calculations

# Multithreading

It's possible to use Web Workers for multithreading in Javascript. Because Systems are pure functions, they can be easily delegated to another threads.

Engine can allow customization of load balancing so user can optimize performance, but generally user should not be involved into this. 

For load balancing engine should have enough information.
 
* Components handled by given system
* Execution order of all systems

Execution of single system over list of components can be split into several smaller parts that execute in parallel.
Though, several systems can be paralleled only if they work with different components.

# Intersystem communication

One of main problems is that systems can influence each others behavior. So, for example, when collision of bullet and character happens, damage system should apply damage to it. This process should be coordinated and strictly organized to describe those relations explicitly and allow easy game extention.

Possible ways to organize it:
1. Intersystem event mechanism
>  **Pros**:
>  - It can be described explicitly who generates which events and who handles them
>  - New events can be added easily
>
>  **Cons**:
>  - Events are not in the world state, so they complicate serialization (We most likely only serialize state in beetween system ticks, so those events should not impact)
>  - Systems should be pure, so they can only handle events as input and generate them as output, otherwise it can create sideeffects -> break purity 
> profits

- Additional fields in components describing their state just in current frame

- Additional entity that can be accessed by systems to read events (see **Additional entity access**)

# Additional entity access

Sometimes systems need additional entities for calculations (for example, CollisionSystem). It can be known to user before system execution which entity system needs, but for engine it's hard to determine. So, additional step can be introduced that takes system input and world state to prepare what it needs.

# Queries

Rules need some mechanism to describe set of components needed for processing. This processing is done by engine, but it needs enough information from rule to find and optimize data set accordingly.

As first step Engine looks for Entities meeting component requirements. Those requirements can be: 
1. HAS component A (But if won't be read or changed)
2. NOT HAS component B
3. READ component C
3. WRITE component D
3. Their OR and AND combinations

HAS components are not passed to Rule by default, but just checked as constraint on entity Archetype. 
IF user marked it as for reading, it will be passed to function, but returning update for it will raise exception. If user wants to update component it should be marked for writing.

After Engine picked entities it iterates over them according to Combination selector.
Querried Entities can have different combinations _(component names are bold)_:
- Rule needs to update Entity with **Time** (Update One)
- Rule needs to respawn every Entity with **Npc** and **Health**(Update Each)
- Rule needs read Entity with **Time** to move all **Bodies** (Read One and Update Each)
- Rule needs to check collisions for all Entities with **Collider** (Update Each with Update Each)
- Rule needs to do some hard calculations that can be optimized specificly (Read Many with Update Many)

So, we can distinguish three Entity combination selector types:
1. One - picks just one element (for Singleton entities like time). _Maybe it can be replaced by Each in all cases_
2. Each - call rule for each Entity in list or each combination of given lists
3. Many - call rule for list of Entities (allows to do custom iteration algorithm)

## Full examples

1. Call health regeneration rule with `(ONE READ Time) with (EACH HAS Npc AND WRITE Health)`  
This rule called for each combination of Entity with Time component (to read) and every Entity with Health component (to write) and Npc (just checked).

# System Example

```typescript
// Container function is impure and can 
function bulidDamageSystem(

    // Additional system configuration can be passed to build function
    additionalConfig: { enableLogging?: boolean }

) {

    // Creating local cache
    let cache = {};

    // Create systemImplementationFunction that will be used by WorldLayer
    return (requestedCompoents, relatedEvents) => {
        const result = damageSystemImpl({
            customArguments: { cache }, 
            engineParameters: {
                requestedCompoents
            }, 
            relatedEvents
        });
        
        // Updating cache if changed
        if (updatedAdditionalArguments?.cache) {
            cache = updatedAdditionalArguments.cache;
        }

        return result.updatedComponents;
    }
}

// Implementation function is pure and only depends on it's arguments
function damageSystemImpl({
    
    // System can have custom arguments or settings
    customArguments: {
        cache: any
    }
    
    // Engine-passed parametes
    engineParameters: {

        engineTime: number,

        // Components are provided by World layer depending on what components are listed
        // in system dependency list
        requestedComponents: { 
            health: Component[],
            weapon: Component[] 
        },

        // Events are provided by World layer depending on what event types system subscribed to
        relatedEvents: Event[] 
    }
}) {

    const attackEvents = relatedEvents.filter(event => event.type === ATTACK_EVENT_TYPE);

    // Handle all attack events
    ...

    return {
        customArguments: customArguments,
        changedComponents: {
            health: copiedAndChangedHealthComponents,
            weapon: copiedAndChangedWeaponComponents,
        }
    }
}
```
