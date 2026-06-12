# Avoid Errors

This page records Unity / Entities / SubScene errors that AI agents must avoid when inspecting, fixing, or recreating mechanics in this project.

## Duplicate SubScene / Scene GUID Error

### Error

```text
An item with the same key has already been added. Key: <scene-guid>
```

Example observed key:

```text
e41a6ceedeaac244883fb2414546b93b
```

This key was the GUID for:

```text
Assets/Scenes/Subscene_ECS.unity
```

### What usually causes it

This error can happen when Unity / Entities sees the same scene or subscene GUID registered more than once.

Common AI-caused causes:

- Leaving `Assets/Scenes/Subscene_ECS.unity` additively open after inspection or mutation.
- Entering Play Mode while the subscene asset is also open additively in the editor.
- Opening the subscene repeatedly without closing it.
- Creating a second `Unity.Scenes.SubScene` object that references the same subscene asset.
- Opening a subscene with `OpenSceneMode.Single` when the parent scene context is expected.
- Mutating the subscene and then validating from a leaked additive scene context.
- Reserializing or refreshing subscene assets while Play Mode is active or while scene state is inconsistent.

### How to avoid it

Before changing anything:

1. Inspect the active scene.
2. Find the `Unity.Scenes.SubScene` component in the parent scene.
3. Record the referenced subscene asset path.
4. Mutate only the correct scene context.

Safe inspection pattern:

```csharp
var parentScene = UnityEditor.SceneManagement.EditorSceneManager.GetActiveScene();
var subScenePath = "Assets/Scenes/Subscene_ECS.unity";
var subScene = UnityEditor.SceneManagement.EditorSceneManager.OpenScene(
    subScenePath,
    UnityEditor.SceneManagement.OpenSceneMode.Additive);

// inspect only

UnityEditor.SceneManagement.EditorSceneManager.CloseScene(subScene, false);
UnityEditor.SceneManagement.EditorSceneManager.SetActiveScene(parentScene);
```

Safe mutation pattern:

```csharp
var parentScene = UnityEditor.SceneManagement.EditorSceneManager.GetActiveScene();
var subScenePath = "Assets/Scenes/Subscene_ECS.unity";
var subScene = UnityEditor.SceneManagement.EditorSceneManager.OpenScene(
    subScenePath,
    UnityEditor.SceneManagement.OpenSceneMode.Additive);

UnityEditor.SceneManagement.EditorSceneManager.SetActiveScene(subScene);

// create / fix objects inside subscene here

UnityEditor.SceneManagement.EditorSceneManager.SetActiveScene(parentScene);
UnityEditor.SceneManagement.EditorSceneManager.SaveScene(subScene);
UnityEditor.SceneManagement.EditorSceneManager.CloseScene(subScene, false);
```

After any subscene work:

```csharp
UnityEditor.SceneManagement.EditorSceneManager.OpenScene(
    "Assets/Scenes/Scene.unity",
    UnityEditor.SceneManagement.OpenSceneMode.Single);
```

Then verify there is no additive leak:

```csharp
var sb = new System.Text.StringBuilder();
sb.AppendLine("Scene count=" + UnityEngine.SceneManagement.SceneManager.sceneCount);
for (int i = 0; i < UnityEngine.SceneManagement.SceneManager.sceneCount; i++)
{
    var s = UnityEngine.SceneManagement.SceneManager.GetSceneAt(i);
    sb.AppendLine($"[{i}] {s.name} | {s.path} | loaded={s.isLoaded} | dirty={s.isDirty} | roots={s.rootCount}");
}
return sb.ToString();
```

Expected safe result before Play Mode:

```text
Scene count=1
[0] Scene | Assets/Scenes/Scene.unity | loaded=True | dirty=False
```

If a subscene appears as a second open scene, close it or reopen the parent scene with `OpenSceneMode.Single` before Play Mode.

### Hard rules for AI agents

- Do not leave subscenes additively open.
- Do not enter Play Mode with an additive subscene inspection still open.
- Do not create duplicate `Unity.Scenes.SubScene` references to the same `.unity` asset.
- Do not use `OpenSceneMode.Single` on a subscene unless explicitly required.
- Do not reserialize `.unity` assets during Play Mode.
- After changing a subscene, save it, close it, reopen/restore the parent scene, then verify scene count.
- If this error appears, stop Play Mode, reopen `Assets/Scenes/Scene.unity` with `OpenSceneMode.Single`, clear console, and inspect before doing anything else.

## YAML / Unity Asset Corruption

### Risk

Direct text edits to Unity serialized files can corrupt assets or create null/missing references.

High-risk files:

- `.unity`
- `.prefab`
- `.asset`
- `.mat`
- `.playable`

### How to avoid it

Prefer Unity Editor APIs through `unity-cli exec` for references and serialized arrays.

If a text edit is unavoidable:

1. Make the smallest possible exact replacement.
2. Do not guess GUIDs or fileIDs.
3. Immediately run:

```bash
unity-cli reserialize <path>
```

4. Then run:

```bash
unity-cli refresh_unity --mode force --compile request
unity-cli console --type error
```

## Play Mode Safety

### Avoid

```bash
unity-cli manage_editor --action play --wait_for_completion true
```

This can stall indefinitely if compile errors or editor state problems occur.

### Use instead

```bash
unity-cli console --type error
unity-cli console --clear true
unity-cli manage_editor --action play
sleep 8
unity-cli console --type error
```

If the console is red, do not claim success.

## Compile / Refresh Safety

After editing `.cs` files:

```bash
unity-cli refresh_unity --mode force --compile request
sleep 5
unity-cli exec "return 42;"
unity-cli console --type error
```

`refresh_unity` can return connection errors during compile. Treat that as inconclusive, reconnect with a tiny `exec`, then check console errors.

## Runtime ECS Verification

Do not claim a mechanic works only because GameObjects exist in a subscene.

For DOTS/SubScene mechanics, verify runtime entities after Play Mode starts.

Examples:

- Input consumer entity exists.
- Timeline command sequence entity exists.
- Reaction entity exists.
- Created prefab/object definition entity exists when triggered.
- Console has no errors.

If entity count is zero for the expected query, the mechanic is not verified.

## General Fix Discipline

When asked to fix:

1. Inspect first.
2. Identify the exact missing/wrong thing.
3. Apply one minimal fix.
4. Save and close the correct scene/subscene.
5. Reserialize Unity assets if they were changed.
6. Refresh/compile if scripts changed.
7. Clear console.
8. Enter Play Mode safely.
9. Verify direct state.
10. Report remaining blockers if any check is red.
