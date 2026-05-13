# Substrack Health when walk on it

## Goal

When an object that has health enters the trigger zone, it loses health.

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
    state "2 [Timeline] PhysicsTriggerInstantiateClip spawns Trap object" as SPAWN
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
