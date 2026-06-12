# Play Dodge Upon Trigger

## Goal

When an object enters the Bullet Time trigger zone, The Parent plays a dodge animation.

## Runtime Flow

```mermaid
stateDiagram-v2
    state "0 [Timeline] Enter_Trigger listens for objects entering the trigger zone" as LISTEN
    state "1 [Timeline] Write OnEnterTrigger = 1" as ENTER
    state "2 [Timeline] Spawns an object that checks Dodge Level and Input Event" as SPAWN
    state "3 [Reaction] Checks the Input Event and Dodge Level of the Player Essence" as CHECKS
    state "4 [Action] Apply Force to the player" as APPLY_FORCE

    [*] --> LISTEN
    LISTEN --> ENTER
    ENTER --> SPAWN
    SPAWN --> CHECKS
    CHECKS --> APPLY_FORCE
    APPLY_FORCE --> [*]
```
    
    