# Heal 20 Health upon Trigger

## Goal

When an object that has health enters the Healing Area trigger zone, it gains health.

Current implemented base behavior: entering object gains `20` `CurrentHealth`.

The Healing Area is intended to be rank based:

| Rank | Intrinsic Value | Health Gained |
|---|---|---:|
| 1 | `Healing Area LV == 1` | `20` |
| 2 | `Healing Area LV == 2` | `40` |
| 3 | `Healing Area LV == 3` | `60` |
| 4 | `Healing Area LV == 4` | `80` |

## Runtime Flow

```mermaid
stateDiagram-v2

    state "0 [Timeline] Enter_Trigger listens for objects entering the trigger zone" as LISTEN
    state "1 [Timeline] Write OnEnterTrigger = 1" as ENTER
    state "2 [Timeline] spawns an object that checks health &gt; 0" as SPAWN
    state "3 [Reaction] Check if the entering object has health" as CHECK
    state "4 [Action] Apply healing to the object" as HEAL

    [*] --> LISTEN
    LISTEN --> ENTER: Object enters the trigger zone
    ENTER --> SPAWN: Healer Prefab spawns at the location of the entering object
    SPAWN --> CHECK: Healer Prefab checks if the entering object has health
    CHECK --> HEAL: Add HP to the object
```





## Required Scene Setup

The mechanic lives in the ECS subscene:

- Parent scene: `Assets/Scenes/Scene.unity`
- Subscene asset: `Assets/Scenes/Subscene_ECS.unity`

Hierarchy:

```text
Healing Area
└── Healer Trigger
```

`Healing Area`:

- Must be active.
- Has `StatefulTriggerEventAuthoring`.
- Expected position from the working setup: `(-15.27255, 0, 3.96963)`.

`Healer Trigger`:

- Must be active.
- Must be a child of `Healing Area`.
- Expected local position: `(15.27255, 0.09, 0.08002019)`.
- Expected local scale: `(2.7906249, 0.1375, 2.6881251)`.
- Required components:
  - `MeshFilter`
  - `MeshRenderer`
  - `PhysicsShapeAuthoring`
  - `PlayableDirector`
  - `TimelineReferenceAuthoring`
  - `StatefulTriggerEventAuthoring`

## Critical Physics Requirement

On `Healing Area/Healer Trigger`, the `PhysicsShapeAuthoring` collision response must be:

```text
Raise Trigger Events
```

This is required. If it is set to `Collide`, `None`, or another response, the stateful trigger timeline will not receive enter events and healing will not fire.

When fixing this through Unity/editor tooling, inspect the enum display names first and select `Raise Trigger Events`. Do not blindly force enum values, because invalid/mismatched collision enum values can create Unity errors such as:

```text
InvalidOperationException: Invalid CollisionType
```

In the known-good setup, the serialized value displays as:

```text
CollisionResponse = Raise Trigger Events
```

## Trigger Timeline

Asset:

```text
Assets/Timelines/Healing Area/Healer TriggerTimeline.playable
```

This asset and its `.meta` file must exist. If either is removed, the `PlayableDirector` on `Healer Trigger` will lose its playable asset reference.

Expected timeline contents:

- Timeline name: `Healer TriggerTimeline`
- Track: `Stateful Trigger Track`
- Track type: `BovineLabs.Timeline.Physics.Authoring.StatefulTriggerTrack`
- Clip count: `1`
- Clip display name: `Healer_Tra`
- Clip asset type: `PhysicsTriggerInstantiateClip`
- Clip `objectDefinition`: `Healer_Tra`
- Clip `triggerState`: enter state, value `1`
- Clip target link override: `Essence Link`
- Position mode: target/entering-object position, value `2` in the working setup
- Rotation mode: target/entering-object rotation, value `2` in the working setup

`Healer Trigger` `PlayableDirector` must:

- Reference `Healer TriggerTimeline.playable`.
- Play on awake / initial state enabled.
- Bind `Stateful Trigger Track` to the `StatefulTriggerEventAuthoring` component on `Healer Trigger`.

Known-good binding:

```text
Stateful Trigger Track -> StatefulTriggerEventAuthoring:Healer Trigger
```

## Healer Object Definition

Asset:

```text
Assets/Settings/ObjectDefinitions/Healer_Tra.asset
```

Expected:

- Name: `Healer_Tra`
- ID: `2`
- Prefab: `Assets/Prefabs/Healer_Tra/Sphere.prefab`

## Healer Prefab

Prefab:

```text
Assets/Prefabs/Healer_Tra/Sphere.prefab
```

Required components:

- `LifeCycleAuthoring`
- `TargetsAuthoring`
- `ReactionAuthoring`
- `ObjectDefinitionAuthoring`
- `ActionIntrinsicAuthoring`

Reaction condition:

- Condition: `CurrentHealth`
- Target: entering/linked target, value `1` in the working setup
- Operation: greater-than check, value `3` in the working setup
- Value: `0`

Meaning:

```text
Only heal targets where CurrentHealth > 0.
```

Action intrinsic:

- Intrinsic: `CurrentHealth`
- Amount: `20`
- Target: entering/linked target, value `1` in the working setup

Meaning:

```text
Add 20 CurrentHealth to the target.
```

## Optional Heal Timeline

Asset:

```text
Assets/Timelines/Healing Area/Essence_Heal.playable
```

Known inspected contents:

- Track: `Timeline Essence Intrinsic Track`
- Clip: `CurrentHealth`
- Intrinsic: `CurrentHealth`
- Amount: `20`
- `routeTo`: value `4` in the working setup

## Runtime Flow

```mermaid
stateDiagram-v2
    direction TD

    state "0 [Physics] Healer Trigger raises trigger events" as PHYSICS
    state "1 [Timeline] Stateful Trigger Track listens for enter" as LISTEN
    state "2 [Timeline] PhysicsTriggerInstantiateClip spawns Healer_Tra" as SPAWN
    state "3 [Reaction] Healer_Tra checks CurrentHealth > 0" as CHECK
    state "4 [Action] Add 20 CurrentHealth to entering target" as HEAL

    [*] --> PHYSICS
    PHYSICS --> LISTEN: Object enters trigger zone
    LISTEN --> SPAWN: triggerState == Enter / 1
    SPAWN --> CHECK: Healer_Tra spawned for linked Essence target
    CHECK --> HEAL: Target has CurrentHealth > 0
```

## Repair Checklist

When the mechanic is broken, inspect and restore in this order:

1. Confirm active parent scene is `Assets/Scenes/Scene.unity`.
2. Open/inspect subscene additively: `Assets/Scenes/Subscene_ECS.unity`.
3. Confirm `Healing Area` exists in the subscene, not the parent scene.
4. Confirm `Healer Trigger` exists as a child of `Healing Area`.
5. Confirm `Healer Trigger` has `PhysicsShapeAuthoring`.
6. Confirm collision response displays as `Raise Trigger Events`.
7. Confirm `Healer Trigger` has `PlayableDirector`.
8. Confirm the director references `Assets/Timelines/Healing Area/Healer TriggerTimeline.playable`.
9. Confirm the director binds `Stateful Trigger Track` to `StatefulTriggerEventAuthoring:Healer Trigger`.
10. Confirm `Healer TriggerTimeline.playable` has exactly one `Healer_Tra` clip.
11. Confirm the clip uses `Healer_Tra` object definition and `Essence Link`.
12. Confirm `Healer_Tra.asset` points to `Sphere.prefab`.
13. Confirm `Sphere.prefab` checks `CurrentHealth > 0` and applies `CurrentHealth +20`.
14. Check Unity console for errors/warnings after the fix.
15. If `.unity`, `.prefab`, `.asset`, or `.playable` files were changed, reserialize them through Unity tooling.

## Known Failure Modes

### Missing timeline asset

Symptoms:

- `PlayableDirector` on `Healer Trigger` has `asset = null`.
- `Assets/Timelines/Healing Area/Healer TriggerTimeline.playable` or `.meta` is deleted.

Fix:

- Restore/recreate `Healer TriggerTimeline.playable` and `.meta`.
- Reassign it to `Healer Trigger`'s `PlayableDirector`.
- Rebind the track to `StatefulTriggerEventAuthoring:Healer Trigger`.

### Missing timeline clip

Symptoms:

- Timeline exists but `Stateful Trigger Track` has `0` clips.
- Nothing spawns on trigger enter.

Fix:

- Restore/recreate one `PhysicsTriggerInstantiateClip`.
- Display name: `Healer_Tra`.
- Object definition: `Healer_Tra`.
- Trigger state: enter / `1`.
- Target link override: `Essence Link`.

### Wrong physics collision response

Symptoms:

- Trigger object exists.
- Timeline exists.
- Nothing happens when an object enters the area.

Fix:

- Set `Healer Trigger` `PhysicsShapeAuthoring` collision response to `Raise Trigger Events`.

### Invalid collision enum value

Symptoms:

```text
InvalidOperationException: Invalid CollisionType
```

Cause:

- Collision response enum was likely set incorrectly through tooling or raw serialized edits.

Fix:

- Use Unity/editor serialized property inspection.
- Read enum display names.
- Select the enum entry whose display name is exactly `Raise Trigger Events`.
- Avoid hardcoding enum indices unless they have been verified in the current Unity/package version.

### Duplicate key during live conversion

Symptoms:

```text
ArgumentException: An item with the same key has already been added.
```

Context seen during previous fixes:

- Appeared in Unity Entities Live Conversion after additive scene editing/play mode context became stale.

Safe recovery:

- Stop play mode.
- Reopen the parent scene with `OpenSceneMode.Single`.
- Clear console.
- Refresh/recompile if needed.
- Enter play mode again and recheck console.

---

## Additional Runtime Knowledge From Later Inspections

These notes were added after repeated Unity CLI inspections and recovery passes. They do not replace the earlier notes above; they record extra practical facts learned from the current project state.

### Latest Inspected Working Asset Chain

The currently inspected working healing chain is:

```text
Healing Area/Healer Trigger
→ Assets/Timelines/Healing Area/Healer TriggerTimeline.playable
→ Stateful Trigger Track
→ PhysicsTriggerInstantiateClip named Healer_Tra
→ Assets/Settings/ObjectDefinitions/Healer_Tra.asset
→ Assets/Prefabs/Healer_Tra/Healer.prefab
→ ReactionAuthoring: CurrentHealth > 0
→ ActionIntrinsicAuthoring: CurrentHealth +20 on Target
```

Latest inspected object definition values:

```text
Healer_Tra.asset
ID: 2
Prefab: Assets/Prefabs/Healer_Tra/Healer.prefab
```

If an older note mentions `Assets/Prefabs/Healer_Tra/Sphere.prefab`, verify the actual `Healer_Tra.asset` prefab reference in Unity first. In the latest inspected project state, the working prefab path was `Assets/Prefabs/Healer_Tra/Healer.prefab`.

### Latest Inspected Timeline Duration

`Assets/Timelines/Healing Area/Healer TriggerTimeline.playable`:

```text
Timeline duration: 0.5s
Track: Stateful Trigger Track
Clip: Healer_Tra
Clip start: 0s
Clip duration: 0.5s
Clip end: 0.5s
Clip asset type: PhysicsTriggerInstantiateClip
```

Optional heal timeline:

```text
Assets/Timelines/Healing Area/Essence_Heal.playable
Track: Timeline Essence Intrinsic Track
Clip: CurrentHealth
Clip start: 0s
Clip duration: 1s
Clip end: 1s
```

### Runtime Systems Involved

The trigger/spawn/heal flow is split across multiple ECS systems:

```text
Stateful trigger physics event
→ Timeline ClipActive on PhysicsTriggerInstantiateData
→ PhysicsTriggerInstantiateSystem
→ ObjectDefinitionRegistry lookup by ObjectId
→ Instantiate healer prefab entity
→ Targets.Target set to resolved Essence Link target
→ Reaction condition evaluates CurrentHealth > 0
→ ActionIntrinsicSystem applies CurrentHealth +20
```

Important implementation details learned from package code:

- `PhysicsTriggerInstantiateSystem` requires `ObjectDefinitionRegistry`; if the object definition registry is missing or stale, trigger clips can exist but no prefab will spawn.
- The clip's `targetLinkOverride` is resolved against the collided/entered entity links. For healing, this must resolve to `Essence Link` so the spawned healer action targets the target's Essence entity, not the trigger object.
- `ActionIntrinsicSystem` only applies on newly active actions: entities with `Active` enabled and `ActivePrevious` disabled.
- Multiple intrinsic changes to the same entity/intrinsic in one frame are batched and summed before applying.

### Runtime Verification Counts

A healthy play-mode load after recovery has shown these useful minimum checks:

```text
Default World entity count: about 162
StatefulTriggerEvent: 4
PhysicsTriggerInstantiateData: 2
Targets: 10
EntityLinkSource: 7
```

For healing specifically, `PhysicsTriggerInstantiateData` count should include the healer trigger clip, and `StatefulTriggerEvent` should include the `Healer Trigger` event buffer. If these are zero in play mode, the subscene did not load/convert correctly even if the scene objects look correct in edit mode.

### Subscene / Live Conversion Recovery Pattern

A common failure after additive inspections or play-mode context confusion is that the parent scene appears correct but runtime entity counts stay very low, for example only around `19` entities. In that state, the Healing Area will not work because the authored subscene content has not loaded into the runtime world.

Safe recovery sequence:

```text
1. Stop play mode.
2. Reopen Assets/Scenes/Scene.unity with OpenSceneMode.Single.
3. Clear console.
4. Force reimport Assets/Scenes/Subscene_ECS.unity.
5. Force reimport Assets/Scenes/Scene.unity.
6. Enter play mode.
7. Wait for subscene load.
8. Verify runtime entity count and trigger component counts.
9. Stop play mode and reopen parent scene Single again if additive scene handles remain loaded.
```

Do not claim the healing mechanic is fixed if runtime still shows only scene-management entities and no `StatefulTriggerEvent` / `PhysicsTriggerInstantiateData`.

### Additional Failure Modes Learned

#### Correct authoring but runtime entity count too low

Symptoms:

- `Healing Area` and `Healer Trigger` look correct in edit-mode scene inspection.
- Timeline, binding, collision response, object definition, and prefab all look correct.
- Play mode has no useful healing behavior.
- Runtime entity count is about `19` instead of around `162`.
- `StatefulTriggerEvent = 0` and `PhysicsTriggerInstantiateData = 0`.

Fix:

- Treat it as a subscene import/load/conversion issue, not a healing asset issue.
- Stop play mode, reopen parent scene `Single`, force reimport parent and subscene, then test again.

#### Additive subscene leak after inspection

Symptoms:

- Editor has parent scene loaded plus one or more `Subscene_ECS` handles.
- Some `Subscene_ECS` handles may be unloaded but still present.
- Console may show duplicate key/live conversion errors.
- Runtime loading becomes stale or incomplete.

Fix:

- Reopen `Assets/Scenes/Scene.unity` with `OpenSceneMode.Single` before testing.
- After any additive inspection, close the additive subscene or reopen parent `Single`.

### No-Edit Diagnostic Priority

Before changing healing assets, inspect in this order:

1. Active scene and loaded scene list: only parent scene should remain after inspection cleanup.
2. Subscene object hierarchy and component presence.
3. `PhysicsShapeAuthoring` collision response display name.
4. `PlayableDirector.playableAsset` and track binding.
5. Timeline clip count, object definition, target link, and duration.
6. `Healer_Tra.asset` actual prefab reference.
7. Healer prefab `ObjectDefinitionAuthoring`, `ReactionAuthoring`, and `ActionIntrinsicAuthoring`.
8. Runtime play-mode entity/component counts.
9. Console errors/warnings.
