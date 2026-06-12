# Play Dodge Upon Trigger

## Goal

When an object enters the Bullet Time trigger zone, The Parent plays a dodge animation.

## Runtime Flow

```mermaid
stateDiagram-v2
    state "0 [Timeline] Enter_Trigger listens for objects entering the trigger zone" as LISTEN
    state "1 [Timeline] Write OnEnterTrigger = 1" as ENTER and add 1 Total Stay Counts Intrinsic
    state "2 [Timeline] Spawns an object that checks  Input Event" as SPAWN
    state "3 [Reaction] Checks the Input Event  of the Player Essence" as CHECKS
    state "4 [Action] play a timeline that applies Force to the player" as APPLY_FORCE
    state "5 [Exit] Object exits the Bullet Time Zone, upon exit, An another LISTEN happens and add 1 Current Stay Counts

    [*] --> LISTEN
    LISTEN --> ENTER
    ENTER --> SPAWN
    SPAWN --> CHECKS
    CHECKS --> APPLY_FORCE
    APPLY_FORCE --> [*]
```
    
    