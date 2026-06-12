# Orb Shooter


## Goal

When input is triggered, Orbs are Spawned from the player

```mermaid
stateDiagram-v2

state "0 [Input] Input is triggered" as INPUT
state "1 [Action] Spawn Orb" as SPAWN

[*] --> INPUT
INPUT --> SPAWN: Input is triggered
SPAWN --> [*]: Orb spawned
```

## Current Learned Setup

The Orb Shooter mechanic is authored inside the ECS subscene, not directly in the parent scene.

Parent scene:

```text
Assets/Scenes/Scene.unity
```

Subscene asset:

```text
Assets/Scenes/Subscene_ECS.unity
```

Expected hierarchy:

```text
Player
└── Orb Shooter
    ├── Input Listener
    └── Reaction
```

## Required Objects and Components

### `Player/Orb Shooter`

Container object only.

Required component:

```text
UnityEngine.Transform
```

### `Player/Orb Shooter/Input Listener`

This object listens for the input timeline.

Required components:

```text
UnityEngine.Transform
UnityEngine.Playables.PlayableDirector
BovineLabs.Timeline.Core.Authoring.TimelineReferenceAuthoring
```

PlayableDirector setup:

```text
Playable Asset: Assets/Timelines/Projectile Shooter Input/Input ReceiverTimeline.playable
Initial State: Playing
Wrap Mode: None
Director Update Mode: Game Time
```

The timeline's `Command Sequence Track` must be scene-bound to:

```text
Player/Input Consumer
```

### `Player/Orb Shooter/Reaction`

This object receives the input event and creates the Orb.

Required components:

```text
UnityEngine.Transform
BovineLabs.Core.Authoring.LifeCycle.LifeCycleAuthoring
BovineLabs.Reaction.Authoring.Core.TargetsAuthoring
BovineLabs.Reaction.Authoring.Core.ReactionAuthoring
BovineLabs.Reaction.Authoring.Actions.ActionCreateAuthoring
Unity.Entities.Hybrid.Baking.LinkedEntityGroupAuthoring
```

TargetsAuthoring setup:

```text
Target: Player/Movement Physics/Essence
Initialize.Target: Target
```

ReactionAuthoring condition setup:

```text
Name: OnInputUnleashed
Condition: Assets/Settings/Schemas/Events/OnInputUnleashed.asset
Target: Target
Operation: Any
Comparison Mode: Constant
Value: 1
Features: Condition
Chance To Trigger: 1
```

ActionCreateAuthoring setup:

```text
Create[0].Definition: Assets/Settings/ObjectDefinitions/Orb.asset
Create[0].Target: Target
Create[0].DestroyOnDisabled: False
```

## Input Timeline Setup

Timeline asset:

```text
Assets/Timelines/Projectile Shooter Input/Input ReceiverTimeline.playable
```

Expected contents:

```text
Track: Command Sequence Track
Clip: CommandSequenceClip
Duration: 0.0166666666666667
```

CommandSequenceClip setup:

```text
Sequences[0].Steps[0].Action: Player/Unleashed
Sequences[0].Steps[0].Mode: None
Sequences[0].Steps[0].Phase: Down
Sequences[0].Condition: OnInputUnleashed
Sequences[0].Value: 1
RouteTo: Assets/Settings/Schemas/EntityLinks/Essence Link.asset
```

The actual input action is in:

```text
Assets/InputSystem_Actions.inputactions
```

Observed binding:

```text
Action: Player/Unleashed
Type: Button
Binding: <Keyboard>/e
```

## Event and Link Assets

Input event asset:

```text
Assets/Settings/Schemas/Events/OnInputUnleashed.asset
```

Observed event key:

```text
153
```

Entity link used by the command sequence:

```text
Assets/Settings/Schemas/EntityLinks/Essence Link.asset
```

Observed Essence Link id:

```text
8
```

The event is routed to the player's Essence entity. The Reaction listens on that same target.

## Required Existing Player Setup

The Orb Shooter depends on these existing objects:

```text
Player
Player/Input Consumer
Player/Movement Physics/Essence
```

### `Player/Input Consumer`

Required components:

```text
BovineLabs.Timeline.PlayerInputs.Authoring.InputConsumerAuthoring
BovineLabs.Timeline.EntityLinks.Authoring.EntityLinkSourceAuthoring
BovineLabs.Core.Authoring.TransformAuthoring
```

InputConsumerAuthoring setup:

```text
PlayerId: 0
```

EntityLinkSourceAuthoring setup:

```text
Root: Player
Schemas[0]: Assets/Settings/Schemas/EntityLinks/Input Consumer Link.asset
```

### `Player/Movement Physics/Essence`

Must contain:

```text
BovineLabs.Reaction.Authoring.Conditions.EventWriterAuthoring
BovineLabs.Timeline.EntityLinks.Authoring.EntityLinkSourceAuthoring
BovineLabs.Reaction.Authoring.Core.TargetsAuthoring
```

EntityLinkSourceAuthoring setup:

```text
Root: Player
Schemas[0]: Assets/Settings/Schemas/EntityLinks/Essence Link.asset
```

## Orb Object Definition and Prefab

Object definition:

```text
Assets/Settings/ObjectDefinitions/Orb.asset
```

Observed setup:

```text
id: 4
prefab: Assets/Prefabs/Orbs/Orb.prefab
```

Orb prefab:

```text
Assets/Prefabs/Orbs/Orb.prefab
```

Observed prefab components:

```text
UnityEngine.Transform
UnityEngine.MeshFilter
UnityEngine.MeshRenderer
Unity.Physics.Authoring.PhysicsBodyAuthoring
Unity.Physics.Authoring.PhysicsShapeAuthoring
BovineLabs.Core.Authoring.ObjectManagement.ObjectDefinitionAuthoring
BovineLabs.Core.Authoring.LifeCycle.LifeCycleAuthoring
BovineLabs.Reaction.Authoring.Core.TargetsAuthoring
BovineLabs.Reaction.Authoring.Core.InitializeTransformAuthoring
```

Important prefab setup:

```text
ObjectDefinitionAuthoring.Definition: Assets/Settings/ObjectDefinitions/Orb.asset
InitializeTransformAuthoring.From: Target
InitializeTransformAuthoring.To: None / default target setting as authored
InitializeTransformAuthoring.Position: From
InitializeTransformAuthoring.Rotation: None
InitializeTransformAuthoring.Scale: None
InitializeTransformAuthoring.ApplyInitialTransform: True
```

Observed physics setup:

```text
PhysicsBodyAuthoring.MotionType: Kinematic
PhysicsBodyAuthoring.InitialLinearVelocity: (0, 0, 100)
PhysicsShapeAuthoring.ShapeType: Sphere
PhysicsShapeAuthoring.SphereRadius: 0.5
```

## Runtime Flow

```mermaid
sequenceDiagram
    participant Input as Player/Unleashed Input
    participant Timeline as Input Receiver Timeline
    participant Consumer as Player/Input Consumer
    participant Essence as Player Essence Event Writer
    participant Reaction as Orb Shooter Reaction
    participant ObjectRegistry as ObjectDefinitionRegistry
    participant Orb as Orb Prefab Entity

    Input->>Timeline: E key Down / Unleashed Down
    Timeline->>Consumer: CommandSequenceTrack reads input state
    Timeline->>Essence: Trigger OnInputUnleashed value 1
    Essence->>Reaction: Reaction condition becomes true
    Reaction->>ObjectRegistry: ActionCreate Orb object id 4
    ObjectRegistry->>Orb: Instantiate Orb prefab entity
```

## Safe Repair Procedure

When fixing Orb Shooter, do not create duplicate subscene references and do not leave the subscene additively open.

Safe repair order:

1. Confirm editor is not in Play Mode.
2. Inspect parent scene:

```text
Assets/Scenes/Scene.unity
```

3. Confirm the parent scene has exactly one `Unity.Scenes.SubScene` pointing to:

```text
Assets/Scenes/Subscene_ECS.unity
```

4. Open the subscene additively only for inspection or mutation.
5. Fix only the missing or incorrect Orb Shooter pieces.
6. Save the subscene.
7. Close the subscene.
8. Reopen the parent scene with `OpenSceneMode.Single`.
9. Reserialize the changed subscene asset.
10. Refresh Unity and check console errors.

After repair, the safe scene state should be:

```text
Scene count: 1
Loaded scene: Assets/Scenes/Scene.unity
No additive Subscene_ECS scene left open
Console errors: none
```

## Errors to Avoid

Do not leave `Assets/Scenes/Subscene_ECS.unity` additively open after fixing. This can cause duplicate scene/subscene registration errors such as:

```text
An item with the same key has already been added. Key: e41a6ceedeaac244883fb2414546b93b
```

That key is the scene GUID for `Subscene_ECS.unity`.

Avoid these mistakes:

- Do not create another `Unity.Scenes.SubScene` object pointing to the same subscene asset.
- Do not enter Play Mode while the subscene is leaked as an open additive scene.
- Do not reserialize `.unity` assets during Play Mode.
- Do not use `OpenSceneMode.Single` on the subscene unless explicitly required.
- Do not claim the fix is complete if the console has errors.

## Minimal Verification Checklist

Authoring verification:

```text
Player/Orb Shooter exists
Player/Orb Shooter/Input Listener exists
Input Listener has PlayableDirector
PlayableDirector uses Input ReceiverTimeline.playable
Command Sequence Track is bound to Player/Input Consumer
Input Listener has TimelineReferenceAuthoring
Player/Orb Shooter/Reaction exists
Reaction has TargetsAuthoring targeting Essence
Reaction has ReactionAuthoring listening for OnInputUnleashed value 1
Reaction has ActionCreateAuthoring creating Orb.asset
```

Safety verification:

```text
Scene count is 1 after repair
Only Assets/Scenes/Scene.unity is loaded
Console errors are empty
```
