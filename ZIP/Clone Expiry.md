# Clone Explosion  after CloneExpiry reaches 0

## Goal



When A Spawned Object's CloneExpiry reaches 0, the object explodes

## Runtime Flow

```mermaid
stateDiagram-v2
    direction TB

    state "0 [Timeline] Essence Track listens for CloneExpiry Clip at 300th frame" as LISTEN
    state "1 [Reaction] Checks if CloneExpiry = 0" as CHECK
    state "2 [Action] Plays a Timeline that has Explosion Force" as ACTION
    state "3 [Action] Apply Force" as FORCE

    [*] --> LISTEN
    LISTEN --> CHECK
    CHECK --> ACTION : CloneExpiry = 0
    ACTION --> FORCE
```
f

---

## Learned Unity Implementation Notes

These notes document the working Dummy / Clone Expiry / Explosion implementation in Unity. They are intended so another session can recreate or repair the mechanic without needing prior context.

## Working Scene Location

The current test clone object is a scene object named:

```text
Dummy
```

It lives in the ECS subscene:

```text
Assets/Scenes/Subscene_ECS.unity
```

Working root transform:

```text
Dummy position: (-10.49, 1.67, -3.47)
Dummy rotation: (0, 0, 0)
Dummy scale: (1, 1, 1)
```

Important note: during inspection, no separate `Dummy.prefab` asset was found. The current known working object is authored directly in the subscene.

## Required Working Hierarchy

```text
Dummy
├── Movement Physics
│   └── Essence
├── Countdown
│   └── Timeline
└── Explosion
    ├── Reaction
    └── Action
```

If `Movement Physics` or `Essence` is missing, the mechanic is broken because both countdown and explosion bindings depend on those objects.

## Runtime Flow in the Working Setup

```text
Dummy/Movement Physics/Essence starts with CloneExpiry = 1
→ Dummy/Countdown/Timeline plays countdown timeline on awake
→ Countdown timeline subtracts 1 from CloneExpiry after 5 seconds
→ CloneExpiry becomes 0
→ Dummy/Explosion/Reaction checks CloneExpiry == 0
→ Reaction activates ActionTimelineAuthoring
→ ActionTimelineAuthoring plays Dummy/Explosion/Action
→ Explosion force timeline applies impulse force to Dummy/Movement Physics
```

## Root Dummy Setup

Scene object:

```text
Dummy
```

Required components:

- `Transform`
- `EntityLinkRootAuthoring`
- `EntityLinkSourceAuthoring`
- `TransformAuthoring`

Working `EntityLinkSourceAuthoring` setup:

```text
Root = EntityLinkRootAuthoring:Dummy
Schemas[0] = Assets/Settings/Schemas/EntityLinks/Root Link.asset
```

## Movement Physics Setup

Scene object:

```text
Dummy/Movement Physics
```

Working local transform:

```text
Local Position: (0.00, -1.64, 0.00)
Local Rotation: (0, 0, 0)
Local Scale: (1, 1, 1)
```

Required components:

- `Transform`
- `PhysicsBodyAuthoring`
- `PhysicsShapeAuthoring`
- `TransformAuthoring`
- `EntityLinkSourceAuthoring`
- `TargetsAuthoring`

Working `PhysicsBodyAuthoring` values:

```text
Motion Type: Dynamic
Mass: 1
Linear Damping: 0.05
Angular Damping: 0.01
Gravity Factor: 1
Solver Type: Iterative
```

Working `PhysicsShapeAuthoring` values:

```text
Shape Type: Capsule
Collision Response: Collide
```

Working `EntityLinkSourceAuthoring` setup:

```text
Root = EntityLinkRootAuthoring:Dummy
Schemas[0] = Assets/Settings/Schemas/EntityLinks/Movement Body Link.asset
```

Working `TargetsAuthoring` setup:

```text
Owner = Dummy/Movement Physics/Essence
Source = Dummy/Movement Physics/Essence
Target = null
Initialize.Target = Target
```

The explosion timeline binds to the `PhysicsBodyAuthoring` on this object.

## Essence Setup

Scene object:

```text
Dummy/Movement Physics/Essence
```

Required components:

- `Transform`
- `StatAuthoring`
- `TransformAuthoring`
- `LinkedEntityGroupAuthoring`
- `LifeCycleAuthoring`
- `EventWriterAuthoring`
- `EntityLinkSourceAuthoring`
- `TargetsAuthoring`

Working `EntityLinkSourceAuthoring` setup:

```text
Root = EntityLinkRootAuthoring:Dummy
Schemas[0] = Assets/Settings/Schemas/EntityLinks/Essence Link.asset
```

Working `StatAuthoring` setup:

```text
AddIntrinsics = true
AddStats = true
Initialize.CopyFrom = Source
```

Required intrinsic default:

```text
Intrinsic: Assets/Settings/Schemas/Intrinsics/CloneExpiry.asset
Value: 1
```

This starting value is important. The countdown timeline subtracts `1`, so starting at `1` makes the value become `0`, which triggers the explosion reaction.

## CloneExpiry Schema

Intrinsic schema asset:

```text
Assets/Settings/Schemas/Intrinsics/CloneExpiry.asset
```

Inspected values:

```text
Type: IntrinsicSchemaObject
Name: CloneExpiry
Key: 77
Default Value: 0
Range: 0 to 999999
Min Stat: null
Max Stat: null
```

## Countdown Timeline Object

Scene object:

```text
Dummy/Countdown/Timeline
```

Required components:

- `Transform`
- `PlayableDirector`
- `TimelineReferenceAuthoring`

Working PlayableDirector setup:

```text
PlayableAsset = Assets/Timelines/Clone Expiry Countdown/Timeline.playable
Play On Awake = true
Wrap Mode = None
Update Mode = Game Time
Initial Time = 0
```

Critical binding:

```text
Timeline Essence Intrinsic Track -> TargetsAuthoring:Essence
```

If `Dummy/Movement Physics/Essence` is deleted, this binding becomes `null` and must be restored.

## Countdown Timeline Asset

Timeline asset:

```text
Assets/Timelines/Clone Expiry Countdown/Timeline.playable
```

Working contents:

```text
Track: Timeline Essence Intrinsic Track
Track type: BovineLabs.Timeline.Essence.Authoring.TimelineEssenceIntrinsicTrack
Clip display name: CloneExpiry
Clip type: TimelineEssenceIntrinsicClip
Clip start: 5 seconds
Clip duration: 0.55 seconds
```

Clip values:

```text
routeTo: Self
routeLink: Assets/Settings/Schemas/EntityLinks/Essence Link.asset
intrinsic: Assets/Settings/Schemas/Intrinsics/CloneExpiry.asset
amount: -1
```

Meaning:

```text
After 5 seconds, subtract 1 CloneExpiry from the bound Essence target.
```

## Explosion Reaction Object

Scene object:

```text
Dummy/Explosion/Reaction
```

Required components:

- `Transform`
- `LifeCycleAuthoring`
- `TargetsAuthoring`
- `ReactionAuthoring`
- `ActionTimelineAuthoring`

Working `TargetsAuthoring` setup:

```text
Target = Dummy/Movement Physics/Essence
Initialize.Target = Target
```

Working `ReactionAuthoring` condition:

```text
Name: CloneExpiry
Condition: Assets/Settings/Schemas/Intrinsics/CloneExpiry.asset
Target: Target
Operation: Equal
Value: 0
Features: Condition
Chance To Trigger: 1
```

This means the explosion activates when:

```text
CloneExpiry == 0
```

Working `ActionTimelineAuthoring` setup:

```text
Director = Dummy/Explosion/Action PlayableDirector
InitialTime = 0
DisableTimelineOnDeactivate = false
ResetWhenActive = false
Bindings = []
```

## Explosion Action Object

Scene object:

```text
Dummy/Explosion/Action
```

Required component:

- `PlayableDirector`

Working PlayableDirector setup:

```text
PlayableAsset = Assets/Timelines/Clone Expiry Countdown/Explosion Force/ActionTimeline.playable
Play On Awake = true
Wrap Mode = None
Update Mode = Game Time
Initial Time = 0
```

Critical binding:

```text
Physics Force Track -> PhysicsBodyAuthoring:Movement Physics
```

If `Dummy/Movement Physics` is deleted, this binding becomes `null` and must be restored.

## Explosion Force Timeline Asset

Timeline asset:

```text
Assets/Timelines/Clone Expiry Countdown/Explosion Force/ActionTimeline.playable
```

Working contents:

```text
Track: Physics Force Track
Track type: BovineLabs.Timeline.Physics.Authoring.PhysicsForceTrack
Clip display name: PhysicsForceClip
Clip type: PhysicsForceClip
Clip start: 0
Clip duration: 1 second
```

Clip values:

```text
Mode: Impulse
Linear Force: (0, 20, 20)
Angular Force: (0, 0, 0)
Space: Self
```

## Common Broken State Observed

A recurring broken state was:

```text
Dummy = found
Movement Physics = missing
Movement Physics/Essence = missing
Countdown/Timeline = found but binding = null
Explosion/Reaction = found but Target = null
Explosion/Action = found but force binding = null
```

To fix this state, recreate `Movement Physics` and `Essence`, then rebind:

```text
Countdown/Timeline -> TargetsAuthoring:Essence
Explosion/Reaction.Target -> Essence
Explosion/Action -> PhysicsBodyAuthoring:Movement Physics
```

## Repair / Recreate Checklist

Use this order when recreating the mechanic:

1. Ensure `Dummy` exists in `Assets/Scenes/Subscene_ECS.unity`.
2. Add `EntityLinkRootAuthoring` to `Dummy`.
3. Add `EntityLinkSourceAuthoring` to `Dummy` with `Root Link`.
4. Create `Dummy/Movement Physics`.
5. Add `PhysicsBodyAuthoring`, `PhysicsShapeAuthoring`, `TransformAuthoring`, `EntityLinkSourceAuthoring`, and `TargetsAuthoring` to `Movement Physics`.
6. Set `Movement Physics` local position to `(0, -1.64, 0)`.
7. Set movement body values: Dynamic, mass `1`, linear damping `0.05`, angular damping `0.01`, gravity `1`.
8. Set `Movement Physics` entity link schema to `Movement Body Link`.
9. Create `Dummy/Movement Physics/Essence`.
10. Add `StatAuthoring`, `TransformAuthoring`, `LinkedEntityGroupAuthoring`, `LifeCycleAuthoring`, `EventWriterAuthoring`, `EntityLinkSourceAuthoring`, and `TargetsAuthoring` to `Essence`.
11. Set Essence entity link schema to `Essence Link`.
12. Set Essence `CloneExpiry` intrinsic default to `1`.
13. Create `Dummy/Countdown/Timeline`.
14. Add `PlayableDirector` and `TimelineReferenceAuthoring`.
15. Assign `Assets/Timelines/Clone Expiry Countdown/Timeline.playable`.
16. Bind `Timeline Essence Intrinsic Track` to `TargetsAuthoring:Essence`.
17. Create `Dummy/Explosion/Reaction`.
18. Add `LifeCycleAuthoring`, `TargetsAuthoring`, `ReactionAuthoring`, and `ActionTimelineAuthoring`.
19. Set reaction target to `Essence`.
20. Set reaction condition to `CloneExpiry == 0`.
21. Create `Dummy/Explosion/Action`.
22. Add `PlayableDirector`.
23. Assign `Assets/Timelines/Clone Expiry Countdown/Explosion Force/ActionTimeline.playable`.
24. Bind `Physics Force Track` to `PhysicsBodyAuthoring:Movement Physics`.
25. Set `ActionTimelineAuthoring.Director` to the `Explosion/Action` director.
26. Save `Subscene_ECS.unity`.
27. Reserialize changed `.unity` and timeline assets.
28. Check Unity console.

## Last Verified Working State

After repeated repairs, the final verified state was:

```text
Dummy = found
Movement Physics = found
Essence = found
CountdownBinding = TargetsAuthoring:Essence
ExplosionReaction = found
ExplosionBinding = PhysicsBodyAuthoring:Movement Physics
Subscene dirty = false
Unity console errors after final validation = []
```
