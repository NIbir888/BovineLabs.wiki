# Upon getting hit for 3 times, a Lighting effect spawns  Target's position and damages nearby enemies 

## Goal  

When an object that has Currenthealth get hits for 3 times, a LightingBouncer effect spawns at its position and damages nearby enemies 

## Runtime Flow

```mermaid
stateDiagram-v2
    
    state "0 [Physics] Target receives damage" as DAMAGE
    state "1 [Timeline] Stateful Trigger Track listens for enter" as LISTEN
    state "2 [Timeline] PhysicsTriggerInstantiateClip spawns Payload object" as SPAWN
    state "3 [Reaction] Lighting_Damage_Tra checks CurrentHealth > 0" as CHECK
    state "4 [Action]  Add 1 LightingCounter to Target 
    
    [*] --> PHYSICS
    PHYSICS --> LISTEN: Object enters trigger zone
    LISTEN --> SPAWN: triggerState == Enter / 1
    SPAWN --> CHECK:LightingBouncer_Tra spawned for linked Essence target
    CHECK --> CurrentHealth > 0
    ACTION --> -20 CurrentHealth, -1 
    
```


