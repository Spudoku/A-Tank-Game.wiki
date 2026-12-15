# Line of Sight System

## Summary

The Line of Sight system (abbreviated as LOS) is implemented as a Monobehaviour component. It is primarily used by enemies to determine of valid targets (e.g., the player) are "visible" for the purposes of attacking them. Eventually, it may be used for pursuing/patrolling behaviors in mobile enemies such as Drones and Tanks. The goal of this component is to quickly check if an object is "visible" to another; however, it currently draws a straight line from the "seeing" object to the target, rather than a more complex FOV cone.

## Implementation overview:

This is the "how" of this system.
Location in project: `Assets/Scripts/Enemies/LineOfSight.cs`

### LOS Bubbles

These are colliders on a specific layer (currently named `LineOfSightBubbles`). These generally come with a Monobehaviour of their own, `LineOfSightCollider`, which contains information about the `DamageableObject` and "parent" `GameObject`. Their purpose is essentially to bundle the information about an object in an easy-to-retrieve form when LOS checks occur.

### CanSeeGO method
Parameters: `LineOfSightBubbles` _go_, `float` _range_
Returns: boolean

Returns true if the _go_ can be 'seen' within distance _range_.

Operational steps:
1. compute a direction vector from executing object to _go_
2. Collect all hit objects as `RayCastHit2D[]`
3. for each hit object, skip if it is the executing object or contained within `parentsAndCompanions` (to ignore objects that have multiple part of the executing object, such as Sentries). Return true if it the hit object is _go_, or false if it is not _go_.

### DistanceUntilObject

Unused helper method.

## How to use this system

LOS components are attached to GameObjects that need to 'see' targets, especially with a `TargetFinder` component.

### Required components

- `Line Of Sight` component on the object that needs the information
- `Collider2D` on layer `LineOfSightBubbles` attached to a child `GameObject` of each object that is to be 'seen' by LOS components. These child objects should also have 'LineOfSightCollider' objects too.

## Implementation Thought Process

Early attempts at implementing a LOS system failed to account for objects with multiple child objects or colliders, especially the Player Tank. Thus, a method was needed to allow an object to be defined such that a LOS check could 'see' it without hitting a random sub-part of the object (such as tank tracks, turrets, etc.). The 'LOS Bubble' implementation solved this problem by allowing an object to be 'seen' by raycasts and to respond with the 'parent' object and `DamageableObject` for processing of targeting and other operations.
