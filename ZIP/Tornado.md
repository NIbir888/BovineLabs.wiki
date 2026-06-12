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



    # Recreate Notes: Tornado Weapon + On-Hit Spawner

This mechanic is made from three linked pieces:

1. **Tornado Weapon trigger** on the Player.
2. **Tornado Counter payload** spawned by the trigger when it hits something.
3. **Tornado Spawner reaction** that creates the real Tornado when the counter reaches 0.

The working setup lives in:

```text
Assets/Scenes/Main Subscene.unity
```

The parent scene is:

```text
Assets/Scenes/Scene.unity
```

When editing, avoid leaving the subscene additively open. After saving the subscene, restore the parent scene with `OpenSceneMode.Single`.

---

## Scene Hierarchy

Required hierarchy under Player:

```text
Player
├── Movement Physics
│   └── Essence
├── Tornado Weapon
│   └── Physics Trigger
└── Tornado Spawner
    └── Reaction
```

Important paths:

```text
Player/Tornado Weapon/Physics Trigger
Player/Tornado Spawner/Reaction
Player/Movement Physics/Essence
```

---

## Player Essence Requirements

The Player Essence object must have `StatAuthoring` with the intrinsic:

```text
Tornado Counter = 5
```

The working Player Essence also has:

```text
CurrentHealth = 100
Dash LV = 3
Movement Speed LV = 4
```

The Tornado flow depends on `Tornado Counter` existing on Essence.

Schema path:

```text
Assets/Settings/Schemas/Intrinsics/Tornado Counter.asset
```

---

## Tornado Weapon Object

Scene object:

```text
Player/Tornado Weapon
```

This is just a parent object. Its child does the work.

---

## Tornado Weapon Physics Trigger

Scene object:

```text
Player/Tornado Weapon/Physics Trigger
```

Required components:

```text
Transform
MeshFilter
MeshRenderer
PhysicsShapeAuthoring
PhysicsBodyAuthoring
PlayableDirector
StatefulTriggerEventAuthoring
TimelineReferenceAuthoring
TransformAuthoring
EntityLinkSourceAuthoring
TargetsAuthoring
```

Known working transform:

```text
localPosition = (0.05, 0.25, 11.11)
localScale    = (1, 1, 1)
```

### PhysicsShapeAuthoring

Working shape:

```text
Shape Type: Box
Primitive Size: (1, 1, 1)
Collision Response: Raise Trigger Events
Collides With: Category05 / PlayerBody = true
```

Most other `Collides With` categories can be false.

### PhysicsBodyAuthoring

Working body:

```text
Motion Type: Dynamic
Mass: 1
Gravity Factor: 1
```

### PlayableDirector

The director must point to:

```text
Assets/Timelines/Tornado Weapon/Physics TriggerTimeline.playable
```

Working settings:

```text
Initial State: Playing
Wrap Mode: None
Update Mode: Game Time
```

It must bind the timeline's stateful trigger tracks to this object's `StatefulTriggerEventAuthoring`.

Bindings:

```text
Stateful Trigger Track     -> Player/Tornado Weapon/Physics Trigger StatefulTriggerEventAuthoring
Stateful Trigger Track (1) -> Player/Tornado Weapon/Physics Trigger StatefulTriggerEventAuthoring
```

### EntityLinkSourceAuthoring

Root:

```text
Player EntityLinkRootAuthoring
```

Schema:

```text
Assets/Settings/Schemas/EntityLinks/Tornado Weapon.asset
```

This gives the trigger the `Tornado Weapon` link.

### TargetsAuthoring

Set all three to Player Essence:

```text
Owner  = Player/Movement Physics/Essence
Source = Player/Movement Physics/Essence
Target = Player/Movement Physics/Essence
Initialize.Target = Target
```

---

## Tornado Weapon Timeline

Timeline path:

```text
Assets/Timelines/Tornado Weapon/Physics TriggerTimeline.playable
```

This timeline has two `StatefulTriggerTrack` tracks.

### Track 1: Tornado Counter Payload

```text
Track: Stateful Trigger Track
Clip Display Name: Tornado Counter tra
Clip Type: PhysicsTriggerInstantiateClip
ObjectDefinition: Assets/Settings/ObjectDefinitions/Tornado Counter tra.asset
Trigger State: Enter
Position Mode: MatchContactPoint
Rotation Mode: AlignToContactNormal
Target Link Override: Assets/Settings/Schemas/EntityLinks/Essence Link.asset
```

Purpose:

```text
When the weapon trigger enters a valid target, spawn the Tornado Counter Tra payload.
```

### Track 2: Damage Payload

```text
Track: Stateful Trigger Track (1)
Clip Display Name: Trap
Clip Type: PhysicsTriggerInstantiateClip
ObjectDefinition: Assets/Settings/ObjectDefinitions/Trap.asset
Trigger State: Enter
Position Mode: MatchContactPoint
Rotation Mode: AlignToContactNormal
Target Link Override: Assets/Settings/Schemas/EntityLinks/Essence Link.asset
```

Purpose:

```text
When the weapon trigger enters a valid target, spawn the Trap payload.
```

In the current working version, damage comes from the existing `Trap.asset` payload. Counter reduction comes from `Tornado Counter tra.asset`.

---

## Tornado Counter ObjectDefinition

ObjectDefinition path:

```text
Assets/Settings/ObjectDefinitions/Tornado Counter tra.asset
```

Working values:

```text
ID: 2
Prefab: Assets/Prefabs/Tornado Weapon Tra's/Tornado Counter Tra/Tornado Counter Tra.prefab
```

Important: if `prefab = null`, the Tornado Weapon will still appear intact, but the counter payload will not spawn. This was one of the broken states that had to be fixed.

---

## Tornado Counter Tra Prefab

Prefab path:

```text
Assets/Prefabs/Tornado Weapon Tra's/Tornado Counter Tra/Tornado Counter Tra.prefab
```

Required components:

```text
Transform
MeshFilter
MeshRenderer
LifeCycleAuthoring
TargetsAuthoring
ReactionAuthoring
ActionIntrinsicAuthoring
ObjectDefinitionAuthoring
```

### ObjectDefinitionAuthoring

Definition:

```text
Assets/Settings/ObjectDefinitions/Tornado Counter tra.asset
```

### ReactionAuthoring

Condition:

```text
Name: CurrentHealth
Condition: Assets/Settings/Schemas/Intrinsics/CurrentHealth.asset
Target: Owner
Operation: Greater Than
Comparison Mode: Constant
Value: 0
Chance To Trigger: 1
```

### ActionIntrinsicAuthoring

Working payload actions:

```text
CurrentHealth -20 on Target
Tornado Counter -1 on Owner
```

The earlier working setup sometimes only showed `Tornado Counter -1`, while the recreated/fixed version restored both the damage and the counter decrement. If using the separate `Trap` payload for damage, the `CurrentHealth -20` here can be considered duplicated design-wise, but the fixed recreation uses both values on this prefab.

---

## Tornado Spawner

Scene parent object:

```text
Player/Tornado Spawner
```

Child object:

```text
Player/Tornado Spawner/Reaction
```

Required components on `Reaction`:

```text
Transform
LifeCycleAuthoring
TargetsAuthoring
ReactionAuthoring
ActionCreateAuthoring
```

### TargetsAuthoring

Set all to Essence:

```text
Owner  = Player/Movement Physics/Essence
Source = Player/Movement Physics/Essence
Target = Player/Movement Physics/Essence
Initialize.Target = Target
```

### ReactionAuthoring

Condition:

```text
Name: Tornado Counter
Condition: Assets/Settings/Schemas/Intrinsics/Tornado Counter.asset
Target: Target
Operation: Equal
Comparison Mode: Constant
Value: 0
Chance To Trigger: 1
```

### ActionCreateAuthoring

Create entry:

```text
Definition: Assets/Settings/ObjectDefinitions/TornadoPrefab.asset
Target: Target
DestroyOnDisabled: False
```

Purpose:

```text
When Tornado Counter reaches 0, spawn TornadoPrefab.
```

This was another broken state: `Player/Tornado Spawner` and `Player/Tornado Spawner/Reaction` were deleted and had to be recreated.

---

## TornadoPrefab ObjectDefinition

ObjectDefinition path:

```text
Assets/Settings/ObjectDefinitions/TornadoPrefab.asset
```

Working values:

```text
ID: 5
Prefab: Assets/Prefabs/Tornado Weapon Tra's/Tornado/Tornado 1.prefab
```

The prefab exists at:

```text
Assets/Prefabs/Tornado Weapon Tra's/Tornado/Tornado 1.prefab
```

Required basic components on the prefab:

```text
Transform
MeshFilter
MeshRenderer
LifeCycleAuthoring
TargetsAuthoring
ObjectDefinitionAuthoring
```

`ObjectDefinitionAuthoring` should point back to:

```text
Assets/Settings/ObjectDefinitions/TornadoPrefab.asset
```

---

## ObjectManagement Registry

Object management settings path:

```text
Assets/Settings/Settings/ObjectManagementSettings.asset
```

Known working registered definitions:

```text
ID 1 = TRA
ID 2 = Tornado Counter tra
ID 3 = Trap
ID 4 = Tornado
ID 5 = TornadoPrefab
```

There must be no duplicate ObjectDefinition IDs.

Note:

```text
Assets/Settings/ObjectDefinitions/Tornado.asset
```

may have `prefab = null`. This is okay if the active spawner uses `TornadoPrefab.asset` instead.

---

## Full Working Runtime Chain

```text
Player/Tornado Weapon/Physics Trigger
→ StatefulTriggerEventAuthoring raises trigger events
→ PlayableDirector runs Physics TriggerTimeline.playable
→ Track 1 spawns Tornado Counter tra payload
→ Tornado Counter Tra checks CurrentHealth > 0
→ Tornado Counter -1 on Owner
→ optional/also CurrentHealth -20 on Target

AND

Player/Tornado Weapon/Physics Trigger
→ Track 2 spawns Trap payload
→ Trap applies its own damage behavior

THEN

Player/Tornado Spawner/Reaction
→ checks Tornado Counter == 0
→ ActionCreate spawns TornadoPrefab.asset
→ Tornado 1 prefab appears
```

---

## Common Breakages and Fixes

### Breakage: Tornado Counter ObjectDefinition has no prefab

Symptom:

```text
Assets/Settings/ObjectDefinitions/Tornado Counter tra.asset
prefab = null
```

Fix:

```text
Recreate or restore:
Assets/Prefabs/Tornado Weapon Tra's/Tornado Counter Tra/Tornado Counter Tra.prefab

Then assign it to:
Assets/Settings/ObjectDefinitions/Tornado Counter tra.asset
```

The prefab must contain:

```text
LifeCycleAuthoring
TargetsAuthoring
ReactionAuthoring
ActionIntrinsicAuthoring
ObjectDefinitionAuthoring
```

### Breakage: Tornado Spawner deleted

Symptom:

```text
Player/Tornado Spawner = missing
Player/Tornado Spawner/Reaction = missing
```

Fix:

```text
Create Player/Tornado Spawner
Create Player/Tornado Spawner/Reaction
Add LifeCycleAuthoring
Add TargetsAuthoring
Add ReactionAuthoring
Add ActionCreateAuthoring
```

Configure the reaction:

```text
Tornado Counter == 0
```

Configure create action:

```text
Create TornadoPrefab.asset
```

### Breakage: Timeline exists but does nothing

Check that:

```text
Player/Tornado Weapon/Physics Trigger has PlayableDirector
PlayableDirector.playableAsset = Assets/Timelines/Tornado Weapon/Physics TriggerTimeline.playable
Timeline has Stateful Trigger Track clips
Each clip uses PhysicsTriggerInstantiateClip
Each clip has Target Link Override = Essence Link
```

### Breakage: Trigger does not fire

Check that the trigger has:

```text
PhysicsShapeAuthoring
PhysicsBodyAuthoring
StatefulTriggerEventAuthoring
Collision Response = Raise Trigger Events
Collides With Category05 / PlayerBody = true
```

---

## Safe Fix Procedure for AI Agents

Before fixing, inspect only first:

```text
1. Check Unity is in EditMode.
2. Check loaded scenes.
3. Confirm parent scene: Assets/Scenes/Scene.unity.
4. Confirm active subscene: Assets/Scenes/Main Subscene.unity.
5. Inspect Player/Tornado Weapon/Physics Trigger.
6. Inspect Player/Tornado Spawner/Reaction.
7. Inspect ObjectDefinitions and prefab references.
8. Inspect console errors.
```

When editing the subscene:

```text
1. Open Assets/Scenes/Main Subscene.unity additively only if needed.
2. Make the repair.
3. Save Assets/Scenes/Main Subscene.unity.
4. Reserialize changed .unity/.prefab/.asset/.playable files.
5. Refresh Unity and request compile.
6. Verify console errors are empty.
7. Close additive subscene.
8. Reopen Assets/Scenes/Scene.unity with OpenSceneMode.Single.
9. Verify scene count is 1.
```

Use:

```text
unity-cli --ignore-version-mismatch
```

because this project has had CLI/connector version mismatch warnings.

---

## Final Verification Checklist

A correct recreation should verify:

```text
Player/Tornado Weapon/Physics Trigger = FOUND
PhysicsShapeAuthoring = FOUND
PhysicsBodyAuthoring = FOUND
StatefulTriggerEventAuthoring = FOUND
PlayableDirector timeline = Physics TriggerTimeline.playable

Player/Tornado Spawner/Reaction = FOUND
Reaction condition = Tornado Counter == 0
ActionCreate definition = TornadoPrefab.asset

Tornado Counter tra.asset prefab = Tornado Counter Tra.prefab
TornadoPrefab.asset prefab = Tornado 1.prefab
Timeline clip Tornado Counter tra objectDefinition = Tornado Counter tra.asset
Timeline clip Trap objectDefinition = Trap.asset
No duplicate ObjectDefinition IDs
Console errors = []
Only Assets/Scenes/Scene.unity loaded after repair
```

```