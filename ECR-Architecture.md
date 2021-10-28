ECR (Entity-Component-Rule) architecture is pattern that is used for updating world state. It's based on Entity-Component-System, but instead of Systems it uses Rules to define world changes.

**Entity** - just plain structure with ID that can have components applied to it.  
**Component** - structure that describes some properties (state) of the entity.  
**System** - object (function) that iterates over components each tick and updates them when needed.  

Generally, user extends game with this architecture this way:
* Create / change components to describe game objects in more broad way, add some additional properties to them
* Create / change systems to define additional game world logic

### System Example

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
If Systems are just simple changes with their conditions, then why to couple them? We can split them into smaller portions that just describe one change at a time. We can designate those changes as rules on how game world progresses.

**Rule** - structure that defines change logic and confitions on which this change should happen.

This way, we could for example enable / disable rules on by one. This can be especially great in making tests. Also, it would help to keep rules more pure functions.

Important problems of this approach:
* Rules can run using same set of components, it can lead to perfomance drops because of excessive iterations
* Rules can influence each other, so their order plays large role
* Game might have many rules, they need to be grouped somehow

Iteration problems can be solved if each rule explicitly contains information about components it uses and conditions on where it happens. It will allow engine to optimize rule execution. This information should be stored as data (not function), so engine can use it to anylise.

Order problem needs to be managed by user himself.

To solve rule number Engine can group rules as RuleSet, which are basically collection of rules that iterate over same component picking, but might use different conditions for them.