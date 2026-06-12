# Learned Feature List

This page summarizes the BovineLabs mechanics, tools, schemas, timelines, prefab chains, and repair knowledge learned from the project wiki documents.

Source docs reviewed:

```text
AreaLock.md
Augment 2) Gain Movement Speed OnDash.md
Chain Lightning.md
Clone Expiry.md
Healing Area.md
Knockbacks.md
Orb Shooter.md
Stagger Damage.md
Stagger Meter.md
Tornado.md
Trap.md
```

> Note: `Knockbacks.md` currently only contains `(see attached image)` in text form, so no concrete setup could be extracted from that file yet.

---

## Core BovineLabs Patterns Learned

### 1. ECS Subscene Authoring Pattern

Most mechanics are authored as GameObjects inside an ECS subscene, then baked into runtime entities.

Common parent scene:

```text
Assets/Scenes/Scene.unity
```

Common subscene names seen in docs/project:

```text
Assets/Scenes/Subscene_ECS.unity
Assets/Scenes/Main Subscene.unity
```

Important repair rule:

```text
Open subscene additively only for inspect/mutate → save → close → reopen parent scene Single.
```

Avoid leaving additive subscenes open, because this can cause duplicate scene GUID / live conversion errors.

---

### 2. Trigger Spawn Pattern

Used by:

- Healing Area
- Trap
- AreaLock / Combat Area
- Stagger Damage trigger objects
- Tornado design

General chain:

```text
Scene Trigger Object
→ PhysicsShapeAuthoring with Raise Trigger Events
→ StatefulTriggerEventAuthoring
→ PlayableDirector
→ TimelineReferenceAuthoring
→ StatefulTriggerTrack
→ PhysicsTriggerInstantiateClip
→ ObjectDefinition
→ Prefab Payload
→ ReactionAuthoring
→ ActionIntrinsicAuthoring / ActionStatAuthoring / ActionTimelineAuthoring
```

Critical trigger setting:

```text
PhysicsShapeAuthoring.CollisionResponse = Raise Trigger Events
```

If this is not set, the timeline will not receive enter events.

---

### 3. Input Event Pattern

Used by:

- Orb Shooter
- Dash / Movement Speed OnDash

General chain:

```text
InputAction
→ InputConsumerAuthoring
→ CommandSequenceTrack
→ CommandSequenceClip
→ ConditionEventObject event
→ EventWriter on Essence
→ ReactionAuthoring
→ ActionCreateAuthoring / ActionTimelineAuthoring
```

Important components:

```text
InputConsumerAuthoring
TimelineReferenceAuthoring
PlayableDirector
CommandSequenceTrack
CommandSequenceClip
ReactionAuthoring
```

---

### 4. ObjectDefinition Spawn Pattern

Runtime object spawning is usually by `ObjectDefinition`.

Required chain:

```text
ObjectDefinition.asset
→ registered in ObjectManagementSettings
→ points to prefab
→ prefab has ObjectDefinitionAuthoring
→ ObjectDefinitionAuthoring points back to the same ObjectDefinition.asset
```

If the prefab's `ObjectDefinitionAuthoring.Definition` is wrong, spawned entities can have the wrong identity or fail expected behavior.

---

### 5. Entity Link Targeting Pattern

Many timelines do not target scene objects directly. They route through entity links.

Important link schemas:

```text
Root Link
Input Consumer Link
Essence Link
Movement Body Link
```

Most trigger-spawn payloads use:

```text
targetLinkOverride = Essence Link
```

Meaning:

```text
Resolve the entering/collided object's Essence entity and assign it as Targets.Target on the spawned payload.
```

---

## Learned Mechanics

## AreaLock / Combat Area

Source file:

```text
AreaLock.md
```

### Feature

When an object enters the Combat Area trigger, walls are created around/near the object.

### Scene Hierarchy

```text
Combat Area
└── Physics Trigger
```

### Runtime Chain

```text
Combat Area/Physics Trigger
→ Raise Trigger Events against PlayerBody
→ Physics TriggerTimeline.playable
→ Stateful Trigger Track
→ PhysicsTriggerInstantiateClip
→ Combat Area Tra.asset
→ Combat Area Tra.prefab
→ four wall children appear
```

### Important Assets

```text
Assets/Timelines/Combat Area Trigger/Physics TriggerTimeline.playable
Assets/Settings/ObjectDefinitions/Combat Area Tra.asset
Assets/Prefabs/Combat Area/Combat Area Tra/Combat Area Tra.prefab
```

### Important Values

```text
ObjectDefinition ID: 2
Clip targetLinkOverride: Essence Link
Physics Collides With must include PlayerBody / Category05
Collision Response: Raise Trigger Events
```

### Prefab Children

```text
Combat Area Tra
├── Wall
├── Wall_3
├── Wall_1
└── Wall_2
```

Each wall uses:

```text
MeshFilter
MeshRenderer
BoxCollider
```

---

## Dash / Gain Movement Speed OnDash

Source file:

```text
Augment 2) Gain Movement Speed OnDash.md
```

### Feature

When the player dashes, rank-based dash force and movement speed boosts are applied.

### Scene Hierarchy

```text
Player
└── Dash
    └── Dash_Input
        ├── Dash_Rank_1
        ├── Dash_Rank_2
        ├── Dash_Rank_3
        ├── Dash_Rank_4
        ├── Movement Spd R1
        ├── Movement Spd R2
        ├── Movement Spd R3
        └── Movement Spd R4
```

Each rank object contains:

```text
Reaction
Action
```

### Input Timeline

```text
Assets/Timelines/Dash/Input_Receiver/Input ConsumerTimeline.playable
```

Purpose:

```text
Converts dash input into OnInputDash = 1
```

### Dash Force Timelines

```text
Assets/Timelines/Dash/Dash Boost/Rank_1/Movement PhysicsTimeline.playable → z = 10
Assets/Timelines/Dash/Dash Boost/Rank_2/Movement PhysicsTimeline.playable → z = 20
Assets/Timelines/Dash/Dash Boost/Rank_3/Movement PhysicsTimeline.playable → z = 30
Assets/Timelines/Dash/Dash Boost/Rank_4/Movement PhysicsTimeline.playable → z = 40
```

Bound object:

```text
Player/Movement Physics
```

### Movement Speed Timelines

```text
Assets/Timelines/Movement Increase Upon Dash/LV1.playable → +20 MovementSpeedMultiplier for 3s
Assets/Timelines/Movement Increase Upon Dash/LV2.playable → +30 MovementSpeedMultiplier for 5s
Assets/Timelines/Movement Increase Upon Dash/LV3.playable → +50 MovementSpeedMultiplier for 5s
Assets/Timelines/Movement Increase Upon Dash/LV4.playable → +60 MovementSpeedMultiplier for 5s
```

Bound object:

```text
Player/Movement Physics/Essence
```

### Rank Conditions

Dash force ranks:

```text
OnInputDash == 1
Dash_Force_LV == rank
```

Movement speed ranks:

```text
OnInputDash == 1
Movement Speed LV == rank
```

### Schemas

```text
Assets/Settings/Schemas/Intrinsics/Dash_Force_LV.asset
Assets/Settings/Schemas/Intrinsics/Movement Speed LV.asset
Assets/Settings/Schemas/Stats/MovementSpeedMultiplier.asset
```

Expected intrinsic ranges:

```text
0..4
```

---

## Chain Lightning

Source file:

```text
Chain Lightning.md
```

### Feature

When `LightningCounter` reaches `3`, spawn a sphere on the target's location.

### Learned Design Flow

```text
Reaction checks LightningCounter == 3
→ Action spawns Sphere
```

### Known Schema

```text
LightningCounter
```

Observed elsewhere on player Essence as an intrinsic default.

### Missing Details

The current document is high-level and does not yet list concrete timeline assets, prefab paths, or scene hierarchy. Inspect Unity before recreating or repairing this mechanic.

---

## Clone Expiry / Clone Explosion

Source file:

```text
Clone Expiry.md
```

### Feature

A clone/dummy has `CloneExpiry`. After countdown reduces it to `0`, an explosion force timeline plays.

### Scene Hierarchy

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

### Runtime Chain

```text
CloneExpiry starts at 1
→ Countdown timeline subtracts 1 after 5s
→ CloneExpiry becomes 0
→ Explosion Reaction checks CloneExpiry == 0
→ ActionTimelineAuthoring plays Explosion/Action
→ Physics Force Track applies impulse to Movement Physics
```

### Important Assets

```text
Assets/Timelines/Clone Expiry Countdown/Timeline.playable
Assets/Timelines/Clone Expiry Countdown/Explosion Force/ActionTimeline.playable
Assets/Settings/Schemas/Intrinsics/CloneExpiry.asset
```

### Countdown Timeline

```text
Track: Timeline Essence Intrinsic Track
Clip: CloneExpiry
Clip start: 5s
Amount: -1
routeLink: Essence Link
```

### Explosion Timeline

```text
Track: Physics Force Track
Clip: PhysicsForceClip
Mode: Impulse
Linear Force: (0, 20, 20)
Space: Self
```

### Required Bindings

```text
Countdown/Timeline → TargetsAuthoring:Essence
Explosion/Action → PhysicsBodyAuthoring:Movement Physics
```

---

## Healing Area

Source file:

```text
Healing Area.md
```

### Feature

When an object with health enters the Healing Area trigger, it gains `CurrentHealth`.

Base implementation:

```text
CurrentHealth +20
```

Rank design:

```text
Healing Area LV 1 → +20
Healing Area LV 2 → +40
Healing Area LV 3 → +60
Healing Area LV 4 → +80
```

### Scene Hierarchy

```text
Healing Area
└── Healer Trigger
```

### Runtime Chain

```text
Healer Trigger
→ Healer TriggerTimeline.playable
→ PhysicsTriggerInstantiateClip named Healer_Tra
→ Healer_Tra.asset
→ Healer prefab
→ Reaction checks CurrentHealth > 0
→ ActionIntrinsic adds CurrentHealth +20 to Target
```

### Important Assets

```text
Assets/Timelines/Healing Area/Healer TriggerTimeline.playable
Assets/Settings/ObjectDefinitions/Healer_Tra.asset
Assets/Prefabs/Healer_Tra/Healer.prefab
Assets/Timelines/Healing Area/Essence_Heal.playable
```

### Critical Settings

```text
PhysicsShapeAuthoring.CollisionResponse = Raise Trigger Events
Timeline clip targetLinkOverride = Essence Link
```

### Important Failure Mode

Do not hardcode invalid physics collision enum values. Inspect enum display names and select:

```text
Raise Trigger Events
```

---

## Knockbacks

Source file:

```text
Knockbacks.md
```

### Status

The markdown file currently contains only:

```text
(see attached image)
```

No concrete setup, schemas, timelines, or prefab chain can be learned from the text yet.

### Related Knowledge From Other Docs

Tornado mentions:

```text
LightKnockbackCounter +1 for 1 frame
```

Stagger Meter uses a physics force timeline. These may be related to knockback behavior, but they should not be assumed to be the Knockbacks mechanic without direct inspection.

---

## Orb Shooter

Source file:

```text
Orb Shooter.md
```

### Feature

When input is triggered, spawn orbs from the player.

### Scene Hierarchy

```text
Player
└── Orb Shooter
    ├── Input Listener
    └── Reaction
```

### Runtime Chain

```text
Player/Unleashed input
→ Input ReceiverTimeline.playable
→ CommandSequenceTrack
→ OnInputUnleashed event
→ routed to Essence Link
→ Orb Shooter Reaction
→ ActionCreate Orb.asset
→ Orb.prefab instantiated
```

### Important Assets

```text
Assets/Timelines/Projectile Shooter Input/Input ReceiverTimeline.playable
Assets/Settings/Schemas/Events/OnInputUnleashed.asset
Assets/Settings/ObjectDefinitions/Orb.asset
Assets/Prefabs/Orbs/Orb.prefab
```

### Input

```text
Action: Player/Unleashed
Binding: <Keyboard>/e
Phase: Down
```

### Orb Prefab

Important setup:

```text
ObjectDefinitionAuthoring.Definition = Orb.asset
PhysicsBodyAuthoring.MotionType = Kinematic
InitialLinearVelocity = (0, 0, 100)
InitializeTransformAuthoring.Position = From Target
```

---

## Stagger Damage

Source file:

```text
Stagger Damage.md
```

### Feature

When an object enters a stagger damage trigger, add `StaggerMeter` to the entering target.

Original design mentions:

```text
+1 StaggerMeter for 120 frames
```

Concrete learned implementations include:

```text
Trap_Tra(Stagger_Damage): +250 StaggerMeter
Stagger_Damage_100: +100 StaggerMeter
```

### Trigger Pattern

```text
Stagger Damage Trigger
→ Stateful Trigger Track
→ PhysicsTriggerInstantiateClip
→ Stagger damage ObjectDefinition
→ Payload prefab
→ Reaction checks CurrentHealth > 0
→ ActionStatAuthoring adds StaggerMeter to Target
```

### Dedicated 100 Stagger Damage Assets

```text
Assets/Settings/ObjectDefinitions/Stagger_Damage_100.asset
Assets/Prefabs/Trap_Tra/Stagger_Damage_100.prefab
Assets/Timelines/Trap Area/Stagger Damage 100 TriggerTimeline.playable
```

### Scene Objects

```text
Stagger Damage 100 1
Stagger Damage 100 2
Stagger Damage 100 3
Stagger Damage 100 4
Stagger Damage 100 5
```

Each has:

```text
Stagger Damage Trigger
```

### Payload Action

```text
Stat: Assets/Settings/Schemas/Stats/StaggerMeter.asset
Target: Target
ModifyType: Added
Value: 100
```

### Important Schema Note

There are two StaggerMeter schemas:

```text
Assets/Settings/Schemas/Stats/StaggerMeter.asset
Assets/Settings/Schemas/Intrinsics/StaggerMeter.asset
```

The created damage payloads use the **Stat** schema.

---

## Stagger Meter / Staggered Response

Source file:

```text
Stagger Meter.md
```

### Feature

When StaggerMeter reaches threshold, apply Y/Z impulse force to the object.

### Scene Hierarchy

```text
Player
├── Staggered
│   ├── Reaction
│   └── Action1
└── Movement Physics
    └── Essence
```

### Runtime Chain

```text
StaggerMeter increases on Essence
→ Reaction checks StaggerMeter >= 500
→ ActionTimelineAuthoring plays Action1
→ Staggered.playable applies Physics Force to Movement Physics
```

### Important Assets

```text
Assets/Timelines/Staggered/Staggered.playable
Assets/Settings/Schemas/Stats/StaggerMeter.asset
```

### Reaction Condition

```text
Condition: StaggerMeter stat
Target: Essence
Operation: Greater Than Equal
Value: 500
```

### Force Timeline

```text
Track: Physics Force Track
Mode: Impulse
Linear Force: (0, 10, 10)
Space: Self
Binding: PhysicsBodyAuthoring:Movement Physics
```

---

## Tornado

Source file:

```text
Tornado.md
```

### Feature

When an object with health enters a tornado trigger zone:

```text
CurrentHealth -20
LightKnockbackCounter +1 for 1 frame
```

### Design Flow

```text
Tornado Trigger raises trigger events
→ Stateful Trigger Track listens for enter
→ PhysicsTriggerInstantiateClip spawns payload object
→ Tornado_Tra checks CurrentHealth > 0
→ subtracts 20 CurrentHealth
→ adds 1 LightKnockbackCounter
```

### Missing Details

The current document does not yet list concrete Unity asset paths, prefab names, scene hierarchy, or exact schema asset paths. Inspect Unity before recreating or repairing.

---

## Trap

Source file:

```text
Trap.md
```

### Feature

When an object with `CurrentHealth` enters the trap trigger, it loses health.

Base implementation:

```text
CurrentHealth -20
```

Rank design:

```text
Trap LV 1 → -20
Trap LV 2 → -40
Trap LV 3 → -60
Trap LV 4 → -80
```

### Scene Hierarchy

```text
Trap
└── Trap Trigger
```

### Runtime Chain

```text
Trap Trigger
→ Trap TriggerTimeline.playable
→ PhysicsTriggerInstantiateClip named Trap
→ Trap.asset
→ Trap_Tra.prefab
→ Reaction checks CurrentHealth > 0
→ ActionIntrinsic applies CurrentHealth -20 to Target
```

### Important Assets

Latest learned chain:

```text
Assets/Timelines/Trap Area/Trap TriggerTimeline.playable
Assets/Settings/ObjectDefinitions/Trap.asset
Assets/Prefabs/Trap_Tra/Trap_Tra.prefab
```

Older notes may mention:

```text
Assets/Timelines/Healing Area/Trap TriggerTimeline.playable
```

Always inspect the actual `PlayableDirector.playableAsset` first.

### Critical Settings

```text
PhysicsShapeAuthoring.CollisionResponse = Raise Trigger Events
Timeline clip targetLinkOverride = Essence Link
Trap_Tra.prefab ObjectDefinitionAuthoring.Definition = Trap.asset
```

### Runtime Verification Counts

Healthy play-mode load previously showed about:

```text
Default World entities: ~162
StatefulTriggerEvent: 4
PhysicsTriggerInstantiateData: 2
Targets: 10
EntityLinkSource: 7
```

If runtime entity count is only around `19`, treat it as a subscene import/load/conversion issue.

---

## Common Schemas Learned

### Event Schemas

```text
OnInputUnleashed
OnInputDash
OnInputJump
OnDashInitiated
OnDashCompleted
OnTrapUpgraded
OnDashThroughTornado
```

### Intrinsic Schemas

```text
CurrentHealth
CloneExpiry
Dash_Force_LV
Movement Speed LV
DashCharges
LightningCounter
LightKnockbackCounter
Trap LV
Healing Area LV
```

Some of these are design-intended and should be verified in Unity before use.

### Stat Schemas

```text
StaggerMeter
MovementSpeedMultiplier
MovementSpeed
DashDistance
MaxDashCharges
TrapDamage
Max Health
EnemyMaxStagger
```

---

## Common Timeline Track / Clip Types Learned

### Input

```text
CommandSequenceTrack
CommandSequenceClip
```

Used to convert input actions into reaction events.

### Physics Trigger

```text
StatefulTriggerTrack
PhysicsTriggerInstantiateClip
```

Used to spawn payload objects when physics trigger enter/stay/exit events happen.

### Physics Force

```text
PhysicsForceTrack
PhysicsForceClip
```

Used by Staggered and Clone Explosion to apply impulse forces.

### Essence Timeline

```text
TimelineEssenceIntrinsicTrack
TimelineEssenceIntrinsicClip
```

Used by Clone Expiry countdown and optional healing timelines to modify intrinsics over time.

---

## Common Components Learned

### Authoring Components

```text
LifeCycleAuthoring
TargetsAuthoring
ReactionAuthoring
ActionCreateAuthoring
ActionIntrinsicAuthoring
ActionStatAuthoring
ActionTimelineAuthoring
ObjectDefinitionAuthoring
TimelineReferenceAuthoring
InputConsumerAuthoring
StatefulTriggerEventAuthoring
EntityLinkRootAuthoring
EntityLinkSourceAuthoring
TransformAuthoring
StatAuthoring
```

### Unity / Physics Components

```text
PlayableDirector
PhysicsShapeAuthoring
PhysicsBodyAuthoring
MeshFilter
MeshRenderer
BoxCollider
```

---

## General Repair Order For Any Mechanic

1. Confirm editor is not in Play Mode.
2. Inspect active scene and loaded scene count.
3. Identify actual parent scene and subscene path.
4. Open subscene additively only if needed.
5. Inspect hierarchy and required components.
6. Inspect timelines, tracks, clips, object definitions, and bindings.
7. Inspect object definition prefab references.
8. Inspect prefab `ObjectDefinitionAuthoring` identity.
9. Apply the smallest fix.
10. Save changed scene/assets.
11. Reserialize changed `.unity`, `.prefab`, `.asset`, `.playable` files.
12. Close additive subscene and reopen parent scene `Single`.
13. Refresh/compile.
14. Check console errors.
15. Runtime verify entity/component counts when relevant.
