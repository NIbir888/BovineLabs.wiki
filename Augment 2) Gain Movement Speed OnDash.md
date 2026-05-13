# Gain Movement Speed On Dash

## Goal

When the player dashes, the player gains a temporary movement speed boost after the dash finishes.

The boost is rank-based:

| Rank | Required Intrinsic | Speed Boost | Duration |
|---:|---|---:|---:|
| 1 | `Movement Speed LV == 1` | `+20` to `MovementSpeedMultiplier` | `3s` |
| 2 | `Movement Speed LV == 2` | `+30` to `MovementSpeedMultiplier` | `5s` |
| 3 | `Movement Speed LV == 3` | `+50` to `MovementSpeedMultiplier` | `5s` |
| 4 | `Movement Speed LV == 4` | `+60` to `MovementSpeedMultiplier` | `5s` |

Dash force is also rank-based:

| Rank | Required Intrinsic | Dash Force Z |
|---:|---|---:|
| 1 | `Dash_Force_LV == 1` | `10` |
| 2 | `Dash_Force_LV == 2` | `20` |
| 3 | `Dash_Force_LV == 3` | `30` |
| 4 | `Dash_Force_LV == 4` | `40` |

Base player movement speed multiplier is expected to be:

```text
MovementSpeedMultiplier = 100
```

## Runtime Flow

```mermaid
stateDiagram-v2

    state "0 [Timeline] Dash_Input listens for dash input" as LISTEN
    state "1 [Input Timeline] Write OnInputDash = 1" as INPUT
    state "2 [Reaction] Check rank intrinsics" as CHECK
    state "3 [Timeline] Apply dash force" as DASH
    state "4 [Timeline] Delay until dash is finishing" as DELAY
    state "5 [Timeline] Apply MovementSpeedMultiplier boost" as ACTIVE
    state "6 [Timeline] Auto-reset when clip ends" as RESET

    [*] --> LISTEN
    LISTEN --> INPUT: Dash input consumed
    INPUT --> CHECK: OnInputDash == 1
    CHECK --> DASH: Dash_Force_LV == rank
    CHECK --> DELAY: Movement Speed LV == rank
    DELAY --> ACTIVE: ~0.5s after dash input
    ACTIVE --> RESET: rank duration elapsed
```

> Design intent: the speed boost should happen when the dash animation fully ends. Current implementation triggers from `OnInputDash` and delays the stat clip by about `0.5s`. If a reliable `OnDashCompleted` event is available, trigger this augment from `OnDashCompleted` instead.

## Scene Hierarchy

```text
Assets/Scenes/Subscene_ECS.unity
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

`Dash_Input` must be active in the Inspector. If it is unticked, the whole dash mechanic subtree becomes inactive.

## Required Bindings

| Timeline | Bound Object | Purpose |
|---|---|---|
| `Assets/Timelines/Dash/Input_Receiver/Input ConsumerTimeline.playable` | `Input Consumer` | Converts dash input into `OnInputDash = 1` |
| `Assets/Timelines/Dash/Dash Boost/Rank_1/Movement PhysicsTimeline.playable` | `Movement Physics` | Dash force `z=10` |
| `Assets/Timelines/Dash/Dash Boost/Rank_2/Movement PhysicsTimeline.playable` | `Movement Physics` | Dash force `z=20` |
| `Assets/Timelines/Dash/Dash Boost/Rank_3/Movement PhysicsTimeline.playable` | `Movement Physics` | Dash force `z=30` |
| `Assets/Timelines/Dash/Dash Boost/Rank_4/Movement PhysicsTimeline.playable` | `Movement Physics` | Dash force `z=40` |
| `Assets/Timelines/Movement Increase Upon Dash/LV1.playable` | `Essence` | Movement speed boost `+20` |
| `Assets/Timelines/Movement Increase Upon Dash/LV2.playable` | `Essence` | Movement speed boost `+30` |
| `Assets/Timelines/Movement Increase Upon Dash/LV3.playable` | `Essence` | Movement speed boost `+50` |
| `Assets/Timelines/Movement Increase Upon Dash/LV4.playable` | `Essence` | Movement speed boost `+60` |

All `TargetsAuthoring` components in the dash subtree should target the `Essence` GameObject.

## Prefabs

| Asset | Purpose |
|---|---|
| `Assets/Prefabs/Dash/Dash/Dash.prefab` | Root dash input structure. Contains dash force ranks 1-4. |
| `Assets/Prefabs/Dash/Dash Levels/Dash_Rank_1.prefab` | Dash force rank 1 |
| `Assets/Prefabs/Dash/Dash Levels/Dash_Rank_2.prefab` | Dash force rank 2 |
| `Assets/Prefabs/Dash/Dash Levels/Dash_Rank_3.prefab` | Dash force rank 3 |
| `Assets/Prefabs/Dash/Dash Levels/Dash_Rank_4.prefab` | Dash force rank 4 |
| `Assets/Prefabs/Dash/Movement Levels/Movement Spd R1.prefab` | Movement speed rank 1 |
| `Assets/Prefabs/Dash/Movement Levels/Movement Spd R2.prefab` | Movement speed rank 2 |
| `Assets/Prefabs/Dash/Movement Levels/Movement Spd R3.prefab` | Movement speed rank 3 |
| `Assets/Prefabs/Dash/Movement Levels/Movement Spd R4.prefab` | Movement speed rank 4 |

## Reaction Conditions

| Object | Conditions |
|---|---|
| `Dash_Rank_1 / Reaction` | `OnInputDash == 1`, `Dash_Force_LV == 1` |
| `Dash_Rank_2 / Reaction` | `OnInputDash == 1`, `Dash_Force_LV == 2` |
| `Dash_Rank_3 / Reaction` | `OnInputDash == 1`, `Dash_Force_LV == 3` |
| `Dash_Rank_4 / Reaction` | `OnInputDash == 1`, `Dash_Force_LV == 4` |
| `Movement Spd R1 / Reaction` | `OnInputDash == 1`, `Movement Speed LV == 1` |
| `Movement Spd R2 / Reaction` | `OnInputDash == 1`, `Movement Speed LV == 2` |
| `Movement Spd R3 / Reaction` | `OnInputDash == 1`, `Movement Speed LV == 3` |
| `Movement Spd R4 / Reaction` | `OnInputDash == 1`, `Movement Speed LV == 4` |

## Schema Objects

| Schema | Asset | Expected Range |
|---|---|---:|
| `Dash_Force_LV` | `Assets/Settings/Schemas/Intrinsics/Dash_Force_LV.asset` | `0..4` |
| `Movement Speed LV` | `Assets/Settings/Schemas/Intrinsics/Movement Speed LV.asset` | `0..4` |

Expected YAML range:

```yaml
range: {x: 0, y: 4}
```

## Expected Player Essence Defaults

For current testing, `Player/Movement Physics/Essence` usually uses rank 2:

```text
Stats:
MovementSpeedMultiplier = 100

Intrinsics:
CurrentHealth = 100
Dash_Force_LV = 2
Movement Speed LV = 2
```

To test rank 3 or 4, set both relevant intrinsics to the desired rank:

```text
Dash_Force_LV = 3 or 4
Movement Speed LV = 3 or 4
```

## Validation Checklist

- [ ] `Player/Dash/Dash_Input` exists and is active.
- [ ] `Dash_Rank_1` through `Dash_Rank_4` exist under `Dash_Input`.
- [ ] `Movement Spd R1` through `Movement Spd R4` exist under `Dash_Input`.
- [ ] All dash subtree GameObjects are active.
- [ ] Input timeline is bound to `Input Consumer`.
- [ ] Dash force timelines are bound to `Movement Physics`.
- [ ] Movement speed timelines are bound to `Essence`.
- [ ] All reactions have the expected two conditions.
- [ ] `Dash_Force_LV.asset` range is `0..4`.
- [ ] `Movement Speed LV.asset` range is `0..4`.
- [ ] Unity Console has no errors or warnings.

## Created / Tested Status

| Rank | Dash Force Z | Movement Speed Boost | Created | Tested |
|---:|---:|---:|:---:|:---:|
| 1 | 10 | +20 | ✅ | ⬜ |
| 2 | 20 | +30 | ✅ | ⬜ |
| 3 | 30 | +50 | ✅ | ⬜ |
| 4 | 40 | +60 | ✅ | ⬜ |
