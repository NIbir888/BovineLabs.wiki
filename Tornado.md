# Substract Health and push target away from the tornado

## Goal

When an Object that has health enters the trigger zone, it loses 20 Currenthealth and gains 1 LightKnockbackCounter.


## Runtime Flow


```mermaid
stateDiagram-v2
    state "0 [Physics] Tornado Trigger raises trigger events" as PHYSICS
    state "1 [Timeline] Stateful Trigger Track listens for enter" as LISTEN
    state "2 [Timeline] PhysicsTriggerInstantiateClip spawns Payload object" as SPAWN
    state "3 [Reaction] Tornado_Tra checks CurrentHealth > 0" as CHECK
    state "4 [Action] Subtract 20 CurrentHealth from entering target" as DAMAGE
    state "5 [Action] Add 1 LightKnockbackCounter to entering target" as KNOCKBACK for 1 Frame
```