# Stagger Damage

## Goal 

When an object that has StaggerMeter enters the trigger zone, it gains +1 StaggerMeter for 120 Frames

## Runtime Flow 
```mermaid
stateDiagram-v2
    state "0 [Physics] Trap Trigger raises trigger events" as PHYSICS
    state "1 [Timeline] Stateful Trigger Track listens for enter" as LISTEN
    state "2 [Timeline] PhysicsTriggerInstantiateClip spawns Payload object" as SPAWN
    state "3 [Reaction] Stagger_Tra checks CurrentHealth > 0" as CHECK
    state "4 [Action] Adds 250 StaggerMeter to entering target" as StaggerDAMAGE
```

---

## Learned Unity Implementation Notes

These notes were learned from inspecting and creating the current Unity implementation. They do not replace the original design above; they document the concrete asset chain and scene setup that currently makes Stagger Damage work.

## Current Stagger Damage Chain

The Stagger Damage trigger flow is:

```text
Stagger Damage trigger object
→ PlayableDirector
→ Stateful Trigger Track
→ PhysicsTriggerInstantiateClip
→ ObjectDefinition
→ Payload prefab
→ ReactionAuthoring checks CurrentHealth > 0
→ ActionStatAuthoring adds StaggerMeter to the linked target
```

The important target link is:

```text
Essence Link
```

The spawned payload must target the entering object's Essence entity, not the trigger object itself.

## Existing Trap-Based Stagger Damage

The Trap mechanic can spawn a separate Stagger Damage payload in addition to normal health damage.

Known stagger payload object definition:

```text
Assets/Settings/ObjectDefinitions/Trap_Tra(Stagger_Damage).asset
```

Known stagger payload prefab:

```text
Assets/Prefabs/Trap_Tra/Trap_Tra(Stagger_Damage).prefab
```

Expected payload prefab components:

- `LifeCycleAuthoring`
- `TargetsAuthoring`
- `ReactionAuthoring`
- `ObjectDefinitionAuthoring`
- `ActionStatAuthoring`

Expected reaction condition:

```text
CurrentHealth > 0
Target: Target
```

Expected stat action:

```text
Stat: StaggerMeter
Target: Target
ModifyType: Added
Value: 250
```

Important inspected issue from the current project state:

```text
Trap_Tra(Stagger_Damage).asset correctly points to Trap_Tra(Stagger_Damage).prefab,
but the prefab's ObjectDefinitionAuthoring was inspected pointing to Trap.asset.
```

If this payload behaves incorrectly, verify and fix:

```text
Trap_Tra(Stagger_Damage).prefab
ObjectDefinitionAuthoring.Definition -> Assets/Settings/ObjectDefinitions/Trap_Tra(Stagger_Damage).asset
```

## Dedicated 100 Stagger Damage Objects

A separate implementation was created for five independent trigger objects that each apply `100` StaggerMeter.

Created payload prefab:

```text
Assets/Prefabs/Trap_Tra/Stagger_Damage_100.prefab
```

Created object definition:

```text
Assets/Settings/ObjectDefinitions/Stagger_Damage_100.asset
```

Inspected values:

```text
ObjectDefinition name: Stagger_Damage_100
ObjectDefinition id: 100
Prefab: Assets/Prefabs/Trap_Tra/Stagger_Damage_100.prefab
```

Created trigger timeline:

```text
Assets/Timelines/Trap Area/Stagger Damage 100 TriggerTimeline.playable
```

Expected timeline setup:

- Timeline name: `Stagger Damage 100 TriggerTimeline`
- Track: `Stateful Trigger Track`
- Track type: `BovineLabs.Timeline.Physics.Authoring.StatefulTriggerTrack`
- Clip count: `1`
- Clip display name: `Stagger_Damage_100`
- Clip asset type: `PhysicsTriggerInstantiateClip`
- Clip object definition: `Stagger_Damage_100`
- Trigger state: `Enter` / `1`
- Target link override: `Essence Link`

Created scene hierarchy in the ECS subscene:

```text
Stagger Damage 100 1
└── Stagger Damage Trigger

Stagger Damage 100 2
└── Stagger Damage Trigger

Stagger Damage 100 3
└── Stagger Damage Trigger

Stagger Damage 100 4
└── Stagger Damage Trigger

Stagger Damage 100 5
└── Stagger Damage Trigger
```

Scene object positions from the created setup:

| Object | Position |
|---|---|
| `Stagger Damage 100 1` | `(-15.27, 0.00, -8.00)` |
| `Stagger Damage 100 2` | `(-15.27, 0.00, -5.00)` |
| `Stagger Damage 100 3` | `(-15.27, 0.00, -2.00)` |
| `Stagger Damage 100 4` | `(-15.27, 0.00, 1.00)` |
| `Stagger Damage 100 5` | `(-15.27, 0.00, 4.00)` |

Each `Stagger Damage Trigger` uses:

```text
Local position: (15.33, 0.09, 0.08)
Local scale: (2.79, 0.14, 2.69)
```

Required components on each `Stagger Damage Trigger`:

- `MeshFilter`
- `MeshRenderer`
- `PhysicsShapeAuthoring`
- `PlayableDirector`
- `TimelineReferenceAuthoring`
- `StatefulTriggerEventAuthoring`

Critical physics setting:

```text
PhysicsShapeAuthoring Collision Response = Raise Trigger Events
```

PlayableDirector setup:

```text
PlayableAsset = Assets/Timelines/Trap Area/Stagger Damage 100 TriggerTimeline.playable
Binding: Stateful Trigger Track -> StatefulTriggerEventAuthoring:Stagger Damage Trigger
```

## Stagger Damage 100 Payload Prefab

Prefab:

```text
Assets/Prefabs/Trap_Tra/Stagger_Damage_100.prefab
```

Expected components:

- `LifeCycleAuthoring`
- `TargetsAuthoring`
- `ReactionAuthoring`
- `ObjectDefinitionAuthoring`
- `ActionStatAuthoring`

Expected object definition reference:

```text
ObjectDefinitionAuthoring.Definition -> Assets/Settings/ObjectDefinitions/Stagger_Damage_100.asset
```

Expected reaction condition:

```text
CurrentHealth > 0
Target: Target
```

Expected stat action:

```text
Stat: Assets/Settings/Schemas/Stats/StaggerMeter.asset
Target: Target
ValueType: Fixed
ModifyType: Added
Fixed.Value: 100
```

## StaggerMeter Schema

Inspected stat schema:

```text
Assets/Settings/Schemas/Stats/StaggerMeter.asset
Type: StatSchemaObject
Key: 15
```

There is also an intrinsic schema with the same name:

```text
Assets/Settings/Schemas/Intrinsics/StaggerMeter.asset
Type: IntrinsicSchemaObject
Default value: 0
Max stat: Assets/Settings/Schemas/Stats/EnemyMaxStagger.asset
```

For the currently created Stagger Damage payloads, the action uses the **Stat** schema:

```text
Assets/Settings/Schemas/Stats/StaggerMeter.asset
```

## Working Validation State

The current working setup has:

- `5` Stagger Damage 100 root objects in `Assets/Scenes/Subscene_ECS.unity`.
- Each root object has one child named `Stagger Damage Trigger`.
- Each trigger has `PhysicsShapeAuthoring` with collision response set to `Raise Trigger Events`.
- Each trigger has a `PlayableDirector` referencing `Assets/Timelines/Trap Area/Stagger Damage 100 TriggerTimeline.playable`.
- Each trigger binds `Stateful Trigger Track` to `StatefulTriggerEventAuthoring:Stagger Damage Trigger`.
- The timeline clip spawns `Assets/Settings/ObjectDefinitions/Stagger_Damage_100.asset`.
- `Stagger_Damage_100.asset` points to `Assets/Prefabs/Trap_Tra/Stagger_Damage_100.prefab`.
- `Stagger_Damage_100.prefab` adds `100` to `StaggerMeter` on `Target`.
- The subscene was saved cleanly after creation.
- Unity console errors after validation were empty.
