# Stagger Meter

## Goal

When StaggerMeter reaches 05,  Object's Z and Y axis gets 10 Force

## Runtime Flow

```mermaid
stateDiagram-v2

state "0 [Reaction] checks if StaggerMeter = 5"
as CHECK
state "1 [Action] Plays a Timeline that has Force for Z and Y Axis as ACTION


[*] --> CHECK
CHECK --> StaggerMeter = 10
ACTION -->  Force Z = 10 and Y = 10
```

---

## Learned Unity Implementation Notes

These notes document the working Unity setup inspected and repaired for the Staggered mechanic. The original design above is kept as-is; this section records the concrete scene objects, assets, bindings, and values used in Unity.

## Working Scene Location

The Staggered mechanic lives on the `Player` object inside the ECS subscene:

```text
Assets/Scenes/Subscene_ECS.unity
```

Working hierarchy:

```text
Player
├── Staggered
│   ├── Reaction
│   └── Action1
└── Movement Physics
    └── Essence
```

`Player/Staggered` is a child object that groups the reaction and action timeline for the stagger response.

## Runtime Flow in the Working Unity Setup

```text
StaggerMeter stat is increased on Player/Movement Physics/Essence
→ Player/Staggered/Reaction checks StaggerMeter >= 500
→ Reaction activates ActionTimelineAuthoring
→ ActionTimelineAuthoring plays Player/Staggered/Action1 PlayableDirector
→ Action1 plays Assets/Timelines/Staggered/Staggered.playable
→ Physics Force Track applies impulse force to Player/Movement Physics PhysicsBodyAuthoring
```

## Staggered Reaction Object

Scene object:

```text
Player/Staggered/Reaction
```

Required components:

- `LifeCycleAuthoring`
- `TargetsAuthoring`
- `ReactionAuthoring`
- `ActionTimelineAuthoring`

Working `TargetsAuthoring` setup:

```text
Target = Player/Movement Physics/Essence
Initialize.Target = Target
```

Working `ReactionAuthoring` condition:

```text
Name: StaggerMeter
Condition: Assets/Settings/Schemas/Stats/StaggerMeter.asset
Target: Target
Operation: Greater Than Equal
Value: 500
Features: Condition
Chance To Trigger: 1
```

This means the currently working Unity implementation triggers when:

```text
StaggerMeter >= 500
```

## Staggered Action Object

Scene object:

```text
Player/Staggered/Action1
```

Required component:

- `PlayableDirector`

Working PlayableDirector setup:

```text
PlayableAsset = Assets/Timelines/Staggered/Staggered.playable
Play On Awake = true
Wrap Mode = None
Update Mode = Game Time
Initial Time = 0
```

Working director binding:

```text
Physics Force Track -> Player/Movement Physics / PhysicsBodyAuthoring
```

## ActionTimelineAuthoring Setup

On:

```text
Player/Staggered/Reaction
```

Working timeline action:

```text
Director = Player/Staggered/Action1 PlayableDirector
InitialTime = 0
DisableTimelineOnDeactivate = false
ResetWhenActive = false
Bindings = []
```

The binding is handled directly on the `PlayableDirector`:

```text
Physics Force Track -> PhysicsBodyAuthoring:Movement Physics
```

## Staggered Timeline Asset

Timeline asset:

```text
Assets/Timelines/Staggered/Staggered.playable
```

Working timeline contents:

```text
Track: Physics Force Track
Track type: BovineLabs.Timeline.Physics.Authoring.PhysicsForceTrack
Clip: PhysicsForceClip
Clip duration: 1 second
Mode: Impulse
Linear Force: (0, 10, 10)
Angular Force: (0, 0, 0)
Space: Self
```

This matches the intended current behavior:

```text
Force Y = 10
Force Z = 10
```

## Player Movement Physics Target

Scene object:

```text
Player/Movement Physics
```

Important components:

- `PhysicsBodyAuthoring`
- `PhysicsShapeAuthoring`
- `TransformAuthoring`
- `EntityLinkSourceAuthoring`
- `TargetsAuthoring`

Inspected physics body setup:

```text
Motion Type: Dynamic
Mass: 1
Linear Damping: 1
Angular Damping: 1
Gravity Factor: 1
Solver Type: Iterative
```

This object is the target of the `Physics Force Track`.

## Player Essence and StaggerMeter Stat

Scene object:

```text
Player/Movement Physics/Essence
```

Important component:

- `StatAuthoring`

Working stat default:

```text
Stat: Assets/Settings/Schemas/Stats/StaggerMeter.asset
ModifyType: Added
Value: 0
```

Other inspected defaults on the same Essence object:

```text
CurrentHealth = 80
Dash_Force_LV = 4
Movement Speed LV = 4
```

`StatsCanBeModified` is enabled, so Stagger Damage payloads can add to `StaggerMeter`.

## Entity Links

Working entity link setup on Player:

```text
Player
└── Root Link

Player/Movement Physics
└── Movement Body Link

Player/Movement Physics/Essence
└── Essence Link
```

The Staggered reaction checks the StaggerMeter stat on `Essence`, while the action applies force to `Movement Physics`.

## StaggerMeter Schemas

The working Staggered mechanic uses the **Stat** schema:

```text
Assets/Settings/Schemas/Stats/StaggerMeter.asset
Type: StatSchemaObject
Key: 15
```

There is also an intrinsic schema with the same name:

```text
Assets/Settings/Schemas/Intrinsics/StaggerMeter.asset
Type: IntrinsicSchemaObject
Default Value: 0
Range: 0 to 999999
Max Stat: Assets/Settings/Schemas/Stats/EnemyMaxStagger.asset
```

The stagger reaction and stagger damage payloads currently use:

```text
Assets/Settings/Schemas/Stats/StaggerMeter.asset
```

## Recreated Working State

The Staggered mechanic was repaired by recreating:

```text
Player/Staggered
Player/Staggered/Reaction
Player/Staggered/Action1
```

Final verified state:

```text
Staggered = found
Reaction = found
Action1 = found
Timeline = Assets/Timelines/Staggered/Staggered.playable
Binding = PhysicsBodyAuthoring:Movement Physics
Subscene dirty = false
Unity console errors = []
```
