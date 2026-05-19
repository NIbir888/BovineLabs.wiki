# Chain Lightning

When LightningCounter reaches 3 , Spawn Sphere on target's location.


## Runtime Flow

```mermaid
stateDiagram-v2

state "0 [Reaction] checks if LightningCounter = 3"
as CHECK
state "1 [Action] Spawn Sphere " as SPAWN