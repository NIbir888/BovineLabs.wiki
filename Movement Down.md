# Upon getting hit for 3 times, the Target's movement speed lowers -S% for t Seconds

## Goal

When an object that has Currenthealth get hits for 3 times, the Target's movementspeed lowers -S% for t Seconds

## Runtime Flow

```mermaid
stateDiagram-v2
    
    state "0 [Physics] Target receives damage" as DAMAGE
    state "1 [Timeline] Stateful Trigger Track listens for enter" as LISTEN
    state "2 [Timeline] PhysicsTriggerInstantiateClip spawns Payload object" as SPAWN
    state "3 [Reaction] MovementDown_Tra checks CurrentHealth > 0" as CHECK
    state "4 [Action] Subtract 20 CurrentHealth from entering target" as DAMAGE and Add -1 MovementDownCounter to Target 
    

    [*] --> PHYSICS
    PHYSICS --> LISTEN: Object enters trigger zone
    LISTEN --> SPAWN: triggerState == Enter / 1
    SPAWN --> MovementDown_Tra spawned for linked Essence target
    CHECK --> CurrentHealth > 0
    ACTION --> -20 CurrentHealth, -1 MovementDownCounter
```
