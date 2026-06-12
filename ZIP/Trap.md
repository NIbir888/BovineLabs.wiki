# Substract Health when walk on it

## Goal

When an object that has Currenthealth enters the trigger zone, it loses 20 Currenthealth.

Current implemented base behavior: entering object loses `20` `CurrentHealth`.

The Trap is intended to be rank based:

| Rank | Intrinsic Value | Health Gained |
|---|---|---:|
| 1 | `Trap LV == 1` | `20` |
| 2 | `Trap LV == 2` | `40` |
| 3 | `Trap LV == 3` | `60` |
| 4 | `Trap LV == 4` | `80` |

## Runtime Flow 

```mermaid
stateDiagram-v2
    state "0 [Physics] Trap Trigger raises trigger events" as PHYSICS
    state "1 [Timeline] Stateful Trigger Track listens for enter" as LISTEN
    state "2 [Timeline] PhysicsTriggerInstantiateClip spawns Payload object" as SPAWN
    state "3 [Reaction] Trap_Tra checks CurrentHealth > 0" as CHECK
    state "4 [Action] Subtract 20 CurrentHealth from entering target" as DAMAGE

    [*] --> PHYSICS
    PHYSICS --> LISTEN: Object enters trigger zone
    LISTEN --> SPAWN: triggerState == Enter / 1
    SPAWN --> CHECK: Trap_Tra spawned for linked Essence target
    CHECK --> DAMAGE: Target has CurrentHealth > 0
```








## Learned Unity Implementation Notes

The Trap mechanic lives in the ECS subscene:

- Parent scene: `Assets/Scenes/Scene.unity`
- Subscene asset: `Assets/Scenes/Subscene_ECS.unity`

Expected hierarchy:

```text
Trap
└── Trap Trigger
```

`Trap`:

- Must exist in `Assets/Scenes/Subscene_ECS.unity`.
- Must be active.
- Expected working position: `(-15.27, 0.00, 7.16)`.
- Has `StatefulTriggerEventAuthoring`.

`Trap Trigger`:

- Must be active.
- Must be a child of `Trap`.
- Expected working local position: approximately `(15.33, 0.09, 0.08)`.
- Expected working local scale: approximately `(2.79, 0.14, 2.69)`.
- Required components:
  - `MeshFilter`
  - `MeshRenderer`
  - `PhysicsShapeAuthoring`
  - `PlayableDirector`
  - `TimelineReferenceAuthoring`
  - `StatefulTriggerEventAuthoring`

## Critical Physics Requirement

`Trap/Trap Trigger` must have its `PhysicsShapeAuthoring` collision response set to:

```text
Raise Trigger Events
```

This is required so the stateful trigger timeline receives enter events.

Known-good inspected value:

```text
Physics shape = Box
Collision response = Raise Trigger Events
```

## Trigger Timeline

Trap uses its own trigger timeline:

```text
Assets/Timelines/Healing Area/Trap TriggerTimeline.playable
```

Expected timeline setup:

- Timeline name: `Trap TriggerTimeline`
- Track: `Stateful Trigger Track`
- Track type: `BovineLabs.Timeline.Physics.Authoring.StatefulTriggerTrack`
- Binding: `StatefulTriggerEventAuthoring:Trap Trigger`
- Clip count: `1`
- Clip display name: `Trap`
- Clip asset type: `PhysicsTriggerInstantiateClip`
- Clip object definition: `Trap`
- Trigger state: `1`
- Target link override: `Essence Link`

The `PlayableDirector` on `Trap Trigger` must reference:

```text
Assets/Timelines/Healing Area/Trap TriggerTimeline.playable
```

It should not use the healing timeline unless intentionally testing/breaking behavior.

Known-good director binding:

```text
Stateful Trigger Track -> StatefulTriggerEventAuthoring:Trap Trigger
```

## Trap Object Definition

Asset:

```text
Assets/Settings/ObjectDefinitions/Trap.asset
```

Expected inspected values:

- Name: `Trap`
- ID: `3`
- Prefab: `Assets/Prefabs/Trap_Tra/Trap_Tra.prefab`

## Trap Prefab

Prefab:

```text
Assets/Prefabs/Trap_Tra/Trap_Tra.prefab
```

Required components:

- `LifeCycleAuthoring`
- `TargetsAuthoring`
- `ReactionAuthoring`
- `ObjectDefinitionAuthoring`
- `ActionIntrinsicAuthoring`

Reaction condition:

```text
CurrentHealth > 0
```

Known inspected serialized values:

- Condition: `CurrentHealth`
- Operation: `3`
- Value: `0`
- Target: `1`

Action intrinsic:

```text
CurrentHealth -20
```

Known inspected serialized values:

- Intrinsic: `CurrentHealth`
- Amount: `-20`
- Target: `1`

## Runtime Flow



## Repair Checklist

When Trap is broken, inspect and restore in this order:

1. Confirm active parent scene is `Assets/Scenes/Scene.unity`.
2. Open/inspect subscene additively: `Assets/Scenes/Subscene_ECS.unity`.
3. Confirm `Trap` exists in the subscene, not the parent scene.
4. Confirm `Trap Trigger` exists as a child of `Trap`.
5. Confirm `Trap Trigger` has `PhysicsShapeAuthoring`.
6. Confirm collision response is `Raise Trigger Events`.
7. Confirm `Trap Trigger` has `PlayableDirector`.
8. Confirm the director references `Trap TriggerTimeline.playable`.
9. Confirm timeline binding is `StatefulTriggerEventAuthoring:Trap Trigger`.
10. Confirm `Trap TriggerTimeline.playable` has one `Trap` clip.
11. Confirm the clip uses `Trap` object definition and `Essence Link`.
12. Confirm `Trap.asset` points to `Trap_Tra.prefab`.
13. Confirm `Trap_Tra.prefab` checks `CurrentHealth > 0` and applies `CurrentHealth -20`.
14. Check Unity console after fixing.
15. If the subscene was dirty because objects were deleted in-memory but not saved, close the dirty loaded subscene without saving and reopen the parent scene cleanly.

## Known Failure Modes

### Trap or Trap Trigger missing in the loaded subscene

Symptoms:

- `Trap = MISSING`
- `Trap Trigger = MISSING`
- Subscene is dirty.

If the deletion was not saved, safe fix:

- Close the dirty loaded subscene without saving.
- Reopen `Assets/Scenes/Scene.unity` with `OpenSceneMode.Single`.
- Reopen/inspect `Assets/Scenes/Subscene_ECS.unity` additively.

### Trap Trigger has the wrong timeline

Symptoms:

- `Trap Trigger` exists.
- `PlayableDirector` points to `Healer TriggerTimeline` instead of `Trap TriggerTimeline`.
- Trap may heal or spawn the wrong object.

Fix:

- Assign `Assets/Timelines/Healing Area/Trap TriggerTimeline.playable` to `Trap Trigger`.
- Bind its `Stateful Trigger Track` to `StatefulTriggerEventAuthoring:Trap Trigger`.

### Trap Trigger has wrong physics response

Symptoms:

- Trap exists and timeline exists, but entering it does nothing.

Fix:

- Set `Trap Trigger` `PhysicsShapeAuthoring` collision response to `Raise Trigger Events`.

### Trap asset or prefab is broken

Symptoms:

- Timeline clip object definition is null or wrong.
- `Trap.asset` prefab is null or wrong.
- Spawned trap object does not damage.

Fix:

- `Trap.asset` should point to `Assets/Prefabs/Trap_Tra/Trap_Tra.prefab`.
- `Trap_Tra.prefab` should contain `ReactionAuthoring` and `ActionIntrinsicAuthoring`.
- `ActionIntrinsicAuthoring` should apply `CurrentHealth -20`.

---

## Extra Notes Learned From Unity Fixes

These notes are added below the original design context so the original document remains intact.

### Working Trap Chain

The complete working chain is:

```text
Trap Trigger
→ Trap TriggerTimeline.playable
→ PhysicsTriggerInstantiateClip
→ Trap ObjectDefinition
→ Trap_Tra prefab
→ Reaction checks CurrentHealth > 0
→ ActionIntrinsic applies CurrentHealth -20
```

If any link in this chain is missing, the trap will stop damaging.

### Scene Object Requirements

In `Assets/Scenes/Subscene_ECS.unity`, the working trap scene objects are:

```text
Trap
└── Trap Trigger
```

`Trap Trigger` must remain under `Trap`. If it is moved to root or another parent, inspect and restore the hierarchy before testing.

### Timeline Requirements

`Trap Trigger` must use this timeline:

```text
Assets/Timelines/Healing Area/Trap TriggerTimeline.playable
```

The timeline must contain one `PhysicsTriggerInstantiateClip` named `Trap`.

The clip must reference:

```text
ObjectDefinition: Trap
Target Link: Essence Link
Trigger State: Enter / 1
```

### Important Difference From Healing Area

Trap is structurally similar to Healing Area, but it must not use the healer assets for damage behavior.

Correct Trap assets:

```text
Trap TriggerTimeline.playable
Trap.asset
Trap_Tra.prefab
CurrentHealth amount = -20
```

Correct Healing assets are separate:

```text
Healer TriggerTimeline.playable
Healer_Tra.asset
Healer prefab
CurrentHealth amount = +20
```

### Known-Good Trap Prefab

The damage prefab is:

```text
Assets/Prefabs/Trap_Tra/Trap_Tra.prefab
```

It should have:

- `ReactionAuthoring`
- `ActionIntrinsicAuthoring`
- condition: `CurrentHealth > 0`
- action: `CurrentHealth -20`

### Safe Recovery If Trap Is Deleted In Unity But Not Saved

If `Trap` and `Trap Trigger` are missing only in the currently loaded dirty subscene:

1. Do not save the dirty subscene.
2. Close the dirty loaded subscene without saving.
3. Reopen `Assets/Scenes/Scene.unity` cleanly.
4. Reopen `Assets/Scenes/Subscene_ECS.unity` additively and verify `Trap` is back.

This worked when the trap objects were deleted in-memory but the deletion had not been saved to disk.

---

## Additional Runtime Knowledge From Later Inspections

These notes were added after repeated Unity CLI inspections and recovery passes. They do not replace the earlier notes above; they record extra practical facts learned from the current project state.

### Latest Inspected Working Asset Chain

The currently inspected working trap chain is:

```text
Trap/Trap Trigger
→ Assets/Timelines/Trap Area/Trap TriggerTimeline.playable
→ Stateful Trigger Track
→ PhysicsTriggerInstantiateClip named Trap
→ Assets/Settings/ObjectDefinitions/Trap.asset
→ Assets/Prefabs/Trap_Tra/Trap_Tra.prefab
→ ReactionAuthoring: CurrentHealth > 0
→ ActionIntrinsicAuthoring: CurrentHealth -20 on Target
```

Latest inspected object definition values:

```text
Trap.asset
ID: 3
Prefab: Assets/Prefabs/Trap_Tra/Trap_Tra.prefab
```

Important latest correction: `Trap_Tra.prefab` must have `ObjectDefinitionAuthoring.Definition = Trap.asset`. A previously observed broken state had `Trap_Tra.prefab` identifying itself as `Healer_Tra`, which caused trap/healer identity confusion.

### Latest Inspected Timeline Duration

`Assets/Timelines/Trap Area/Trap TriggerTimeline.playable`:

```text
Timeline duration: 1s
Track: Stateful Trigger Track
Clip: Trap
Clip start: 0s
Clip duration: 1s
Clip end: 1s
Clip asset type: PhysicsTriggerInstantiateClip
```

The latest inspected project state used:

```text
Assets/Timelines/Trap Area/Trap TriggerTimeline.playable
```

If older notes mention `Assets/Timelines/Healing Area/Trap TriggerTimeline.playable`, inspect the actual `PlayableDirector.playableAsset` on `Trap/Trap Trigger` first. In the latest inspected state, the working director referenced the `Trap Area` path.

### Runtime Systems Involved

The trigger/spawn/damage flow is split across multiple ECS systems:

```text
Stateful trigger physics event
→ Timeline ClipActive on PhysicsTriggerInstantiateData
→ PhysicsTriggerInstantiateSystem
→ ObjectDefinitionRegistry lookup by ObjectId
→ Instantiate trap prefab entity
→ Targets.Target set to resolved Essence Link target
→ Reaction condition evaluates CurrentHealth > 0
→ ActionIntrinsicSystem applies CurrentHealth -20
```

Important implementation details learned from package code:

- `PhysicsTriggerInstantiateSystem` requires `ObjectDefinitionRegistry`; if the object definition registry is missing or stale, trigger clips can exist but no prefab will spawn.
- The clip's `targetLinkOverride` is resolved through `EntityLink` data. For trap damage, this must resolve to `Essence Link` so damage applies to the target's Essence entity.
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

For trap specifically, `PhysicsTriggerInstantiateData` count should include the trap trigger clip, and `StatefulTriggerEvent` should include the `Trap Trigger` event buffer. If these are zero in play mode, the subscene did not load/convert correctly even if the scene objects look correct in edit mode.

### Subscene / Live Conversion Recovery Pattern

A common failure after additive inspections or play-mode context confusion is that the parent scene appears correct but runtime entity counts stay very low, for example only around `19` entities. In that state, the Trap will not work because the authored subscene content has not loaded into the runtime world.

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

Do not claim the trap mechanic is fixed if runtime still shows only scene-management entities and no `StatefulTriggerEvent` / `PhysicsTriggerInstantiateData`.

### Additional Failure Modes Learned

#### Trap prefab has wrong ObjectDefinitionAuthoring identity

Symptoms:

- `Trap TriggerTimeline.playable` correctly references `Trap.asset`.
- `Trap.asset` correctly points to `Trap_Tra.prefab`.
- `Trap_Tra.prefab` has `ActionIntrinsicAuthoring` amount `-20`.
- But `Trap_Tra.prefab` `ObjectDefinitionAuthoring.Definition` is set to `Healer_Tra.asset`.

Fix:

- Set `Trap_Tra.prefab` `ObjectDefinitionAuthoring.Definition` to `Assets/Settings/ObjectDefinitions/Trap.asset`.
- Reserialize `Assets/Prefabs/Trap_Tra/Trap_Tra.prefab` after changing it.

#### Correct authoring but runtime entity count too low

Symptoms:

- `Trap` and `Trap Trigger` look correct in edit-mode scene inspection.
- Timeline, binding, collision response, object definition, and prefab all look correct.
- Play mode has no useful trap behavior.
- Runtime entity count is about `19` instead of around `162`.
- `StatefulTriggerEvent = 0` and `PhysicsTriggerInstantiateData = 0`.

Fix:

- Treat it as a subscene import/load/conversion issue, not a trap asset issue.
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

Before changing trap assets, inspect in this order:

1. Active scene and loaded scene list: only parent scene should remain after inspection cleanup.
2. Subscene object hierarchy and component presence.
3. `PhysicsShapeAuthoring` collision response display name.
4. `PlayableDirector.playableAsset` and track binding.
5. Timeline clip count, object definition, target link, and duration.
6. `Trap.asset` actual prefab reference.
7. Trap prefab `ObjectDefinitionAuthoring`, `ReactionAuthoring`, and `ActionIntrinsicAuthoring`.
8. Runtime play-mode entity/component counts.
9. Console errors/warnings.

