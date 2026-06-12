# Create Walls when walk on the trigger area

## Goal 

When an object that has Currenthealth enters the trigger zone, Walls are created around the object.



## Runtime Flow

```mermaid
stateDiagram-v2
    direction TB

    state "0 [Physics] Physics Trigger raises trigger events" as PHYSICS
    state "1 [Timeline] Stateful Trigger Track listens for enter" as LISTEN
    state "2 [Timeline] PhysicsTriggerInstantiateClip spawns Combat Area Tra object" as SPAWN

    PHYSICS --> LISTEN
    LISTEN --> SPAWN
```

---

## Learned Unity Implementation Notes

These notes document the working Combat Area / Area Lock implementation in Unity. They are intended so another session can inspect, fix, or recreate the mechanic reliably.

## Working Scene Location

The Combat Area trigger lives in the ECS subscene:

```text
Assets/Scenes/Subscene_ECS.unity
```

Expected hierarchy:

```text
Combat Area
└── Physics Trigger
```

`Combat Area` working transform:

```text
Position: (-10.05, 0.20, 7.97)
Scale:    (12.00, 0.38, 21.26)
```

`Physics Trigger` working local transform:

```text
Local Position: (0.00, 0.00, 0.00)
Local Scale:    (0.85, 1.00, 0.89)
```

## Required Scene Components

`Combat Area`:

- `Transform`
- `MeshFilter`
- `MeshRenderer`

`Combat Area/Physics Trigger`:

- `Transform`
- `PhysicsShapeAuthoring`
- `PlayableDirector`
- `StatefulTriggerEventAuthoring`
- `TimelineReferenceAuthoring`

## Critical PhysicsShapeAuthoring Settings

On:

```text
Combat Area/Physics Trigger
```

The `PhysicsShapeAuthoring` must be:

```text
Shape Type: Box
Collision Response: Raise Trigger Events
```

The important small detail learned during repair:

```text
Collides With must include PlayerBody.
```

In serialized physics category terms:

```text
CollidesWithCategories.Category05 = true
```

`Assets/PhysicsCategoryNames.asset` maps this category as:

```text
Category05 = PlayerBody
```

Latest inspected working category state:

```text
BelongsToCategories:
  Category00 through Category31 = true

CollidesWithCategories:
  Category05 = true
```

When fixing/recreating the Combat Area, do not accidentally clear `Collides With`. If this is missing, the player body can fail to trigger the area even though the trigger, timeline, and prefab look correct.

## Trigger Timeline

Timeline asset:

```text
Assets/Timelines/Combat Area Trigger/Physics TriggerTimeline.playable
```

Expected timeline setup:

```text
Timeline name: Physics TriggerTimeline
Track: Stateful Trigger Track
Track type: BovineLabs.Timeline.Physics.Authoring.StatefulTriggerTrack
Clip count: 1
Clip display name: Combat Area Tra
Clip asset type: PhysicsTriggerInstantiateClip
```

Expected clip values:

```text
objectDefinition: Assets/Settings/ObjectDefinitions/Combat Area Tra.asset
triggerState: Enter / 1
positionMode: Match Contact Point / 2
positionOffset: (0, 0, 0)
positionOffsetSpace: Self / 4
rotationMode: Align To Contact Normal / 2
rotationOffset: (0, 0, 0)
assignParent: None / 0
targetLinkOverride: Assets/Settings/Schemas/EntityLinks/Essence Link.asset
```

The scene `PlayableDirector` on `Physics Trigger` must reference this timeline and bind:

```text
Stateful Trigger Track -> StatefulTriggerEventAuthoring:Physics Trigger
```

## Object Definition

Object definition asset:

```text
Assets/Settings/ObjectDefinitions/Combat Area Tra.asset
```

Expected values:

```text
Name: Combat Area Tra
ID: 2
Prefab: Assets/Prefabs/Combat Area/Combat Area Tra/Combat Area Tra.prefab
```

If runtime logs show:

```text
Prefab not found for ObjectId 2
```

then the `Combat Area Tra.asset` object definition likely has a missing or broken prefab reference, or the prefab asset was deleted. Recreate/reassign the prefab and reserialize.

## Combat Area Tra Prefab

Prefab asset:

```text
Assets/Prefabs/Combat Area/Combat Area Tra/Combat Area Tra.prefab
```

Expected root object:

```text
Combat Area Tra
```

Expected root transform:

```text
Position: (-10.13, 0.3875, 8.00163)
Scale:    (3.443959, 1, 1)
```

Expected root components:

- `Transform`
- `MeshFilter`
- `MeshRenderer`
- `LifeCycleAuthoring`
- `TargetsAuthoring`
- `ReactionAuthoring`
- `ObjectDefinitionAuthoring`

Expected object definition authoring:

```text
ObjectDefinitionAuthoring.Definition -> Assets/Settings/ObjectDefinitions/Combat Area Tra.asset
```

The prefab contains four wall children:

```text
Combat Area Tra
├── Wall
├── Wall_3
├── Wall_1
└── Wall_2
```

Each wall requires:

- `Transform`
- `MeshFilter`
- `MeshRenderer`
- `BoxCollider`

Expected wall transforms:

| Wall | Local Position | Local Scale |
|---|---|---|
| `Wall` | `(0.00, 0.79, -10.43)` | `(3.5405, 2.125, 0.45848)` |
| `Wall_3` | `(0.00, 0.82, 11.35)` | `(3.5405, 2.3345, 0.45848)` |
| `Wall_1` | `(1.80, 0.73, 0.06)` | `(0.10874536, 1.8964, 21.590315)` |
| `Wall_2` | `(-1.853, 0.91, 0.48)` | `(0.10874536, 2.5375, 21.17217)` |

Wall colliders:

```text
BoxCollider.isTrigger = false
BoxCollider.size = (1, 1, 1)
BoxCollider.center = (0, 0, 0)
```

## Working Runtime Chain

```text
Combat Area/Physics Trigger
→ PhysicsShapeAuthoring raises trigger events against PlayerBody
→ PlayableDirector runs Physics TriggerTimeline.playable
→ Stateful Trigger Track receives Enter
→ PhysicsTriggerInstantiateClip spawns Combat Area Tra.asset
→ ObjectDefinitionRegistry resolves ObjectId 2
→ Combat Area Tra.prefab is instantiated
→ Four wall children appear around/near the triggered location
```

## Repair / Recreate Checklist

Use this order when fixing or recreating the mechanic:

1. Confirm active parent scene is `Assets/Scenes/Scene.unity`.
2. Confirm `Assets/Scenes/Subscene_ECS.unity` is loaded.
3. Ensure exactly one root `Combat Area` exists in the subscene.
4. Ensure `Combat Area/Physics Trigger` exists and is active.
5. Add/verify `PhysicsShapeAuthoring` on `Physics Trigger`.
6. Set collision response to `Raise Trigger Events`.
7. Set `Collides With` to include `PlayerBody` / `Category05`.
8. Add/verify `PlayableDirector` on `Physics Trigger`.
9. Assign `Assets/Timelines/Combat Area Trigger/Physics TriggerTimeline.playable`.
10. Add/verify `StatefulTriggerEventAuthoring` on `Physics Trigger`.
11. Bind the timeline track to `StatefulTriggerEventAuthoring:Physics Trigger`.
12. Verify the timeline clip spawns `Combat Area Tra.asset` on Enter.
13. Verify `Combat Area Tra.asset` has ID `2` and points to `Combat Area Tra.prefab`.
14. If the prefab is missing, recreate it with the four wall children and required components.
15. Ensure prefab root `ObjectDefinitionAuthoring.Definition` points back to `Combat Area Tra.asset`.
16. Save the subscene and assets.
17. Reserialize changed `.unity`, `.playable`, `.asset`, and `.prefab` files.
18. Check Unity console for errors.

## Last Verified Working State

Latest verified state after repair:

```text
Combat Area count: 1
Combat Area position: (-10.05, 0.20, 7.97)
Combat Area scale: (12.00, 0.38, 21.26)
Physics Trigger: found
Collision Response: Raise Trigger Events
Collides With: PlayerBody / Category05
Timeline: Assets/Timelines/Combat Area Trigger/Physics TriggerTimeline.playable
Binding: StatefulTriggerEventAuthoring:Physics Trigger
ObjectDefinition ID: 2
ObjectDefinition prefab: Assets/Prefabs/Combat Area/Combat Area Tra/Combat Area Tra.prefab
Prefab children: 4 walls
Timeline clip objectDefinition: Combat Area Tra.asset
Timeline clip triggerState: Enter
Timeline clip targetLinkOverride: Essence Link
Subscene dirty: false
Unity console errors after final validation: []
```
