---
name: unity-cli
description: |
  Unity DOTS/ECS development with BovineLabs Core. Enforces strict Data-Oriented Design,
  6-assembly architecture.
  Optimized for safe Unity CLI operation: inspect first, mutate second, verify before claiming success.
---
# SYSTEM CAPABILITY: `unity-cli`

## CORE DIRECTIVES
- Self-improve this skill when new errors are found (add only missing info).
- Run `unity-cli list` once at start when needed. Use smallest action to verify/falsify assumption.
- Scene Context First: Before changing scene objects, report active scene path and whether target is in parent scene or subscene asset.
- YAML Integrity: After modifying `.prefab`, `.unity`, `.asset`, `.mat` via text → MUST run `unity-cli reserialize <path>`. Failure causes asset corruption.
- C# Execution: Use `unity-cli exec` for real-time querying and mutation.
- Compile Waits: After editing `.cs`, run `unity-cli refresh_unity --compile request` before Play Mode or `exec`.
- Refresh Quirk: `unity-cli refresh_unity` may return `connection closed before response` while recompiling. Treat as inconclusive. Reconnect with minimal `unity-cli exec` and verify compile state.
- Play Mode Safety: NEVER use `--wait_for_completion true` with `unity-cli manage_editor --action play`. Compile errors stall it indefinitely.
- Assembly Visibility: If `exec` fails with `TypeLoadException` for new types: check `asmdef` for `defineConstraints`, verify assembly is loaded, use `--mode force --compile request`.
- Validation: Use `unity-cli console --filter error` after each meaningful change. Don't assume compilation succeeded just because the command returned.

## EXECUTION DISCIPLINE
- Inspect Before Mutate: Check active scene name/path, root GameObjects, target object/component existence, parent/child hierarchy. Reuse existing objects first.
- Always Use stdin for Non-Trivial `exec`: If C# contains quotes, interpolated strings, conditionals, generics, lambdas, namespaces, LINQ, or multiple statements — use stdin:
  ```bash
  echo 'Debug.Log("hello"); return null;' | unity-cli exec
  cat << 'CSHARP' | unity-cli exec
  var go = new GameObject("Marker");
  return go.name;
  CSHARP
  ```
  Use named heredoc delimiter `'CSHARP'` (not empty string — causes bash warnings).
- Fail Fast: On compile/runtime/connection error, run minimal diagnostic before creating workaround files.
- No Speculative APIs: Probe namespaces/types before using. If a guessed type fails once, stop guessing and inspect assemblies.
- One Minimal Fix Per Cycle: Apply one fix, compile, verify.
- Success Must Be Measured: Task is done only when state is directly verified (object exists at path, compile succeeds, entity query returns expected count, etc.).
- Never Claim Done While a Critical Check Is Red.

## SIMPLICITY FIRST
Before writing manual mesh/material/object code, ask: "Does Unity have a one-liner?"

```bash
# All primitives: Cube, Sphere, Capsule, Cylinder, Plane, Quad
cat << 'CSHARP' | unity-cli exec
var go = UnityEngine.GameObject.CreatePrimitive(UnityEngine.PrimitiveType.Cube);
go.name = "Cube";
go.transform.position = UnityEngine.Vector3.zero;
return "Created: " + go.name;
CSHARP
```
`CreatePrimitive` auto-creates MeshFilter, MeshRenderer (default material), appropriate Collider. Never manually build mesh geometry for primitives.

## ❌ DEAD UNITY APIs — NEVER USE

| Tried | Why it fails | Use instead |
|---|---|---|
| `Material.GetBuiltinMaterial(...)` | Doesn't exist | `new Material(Shader.Find("Standard"))` |
| `material.mainColor` | Removed Unity 5 | `material.color` |
| `new Material(null)` | Ambiguous — compile error | `new Material(Shader.Find("Standard"))` |
| `LocalToParent` component | Removed in modern Entities | `Parent`, `LocalTransform`, `LocalToWorld` |
| `float4x4.ExtractLocalTransform()` | Doesn't exist | `LocalTransform.FromMatrix(matrix)` |

Recovery rule: If material/mesh creation fails twice on unknown API — STOP. Look up correct API from first principles.

## SAFE `exec` USAGE
```bash
# Good
unity-cli exec "return UnityEngine.Object.FindObjectsOfType<Camera>().Length;"
echo 'var scene = UnityEditor.SceneManagement.EditorSceneManager.GetActiveScene(); return $"{scene.name} | {scene.path}";' | unity-cli exec

# Bad — shell quoting + invalid C# string creates fake failures
unity-cli exec "var cam = Camera.main; if (cam != null) { return 'done'; }"
```
- `--usings` flag: `unity-cli exec --usings Unity.Entities,Unity.Mathematics`
- `foreach` works but if it fails, use `while` loops with index incrementers.
- `exec` via stdin does NOT support `using` statements inside piped code — use `--usings`.

## SCENE INSPECTION PATTERNS

### Inspect Parent Scene
```bash
cat << 'CSHARP' | unity-cli exec
var scene = UnityEditor.SceneManagement.EditorSceneManager.GetActiveScene();
var sb = new System.Text.StringBuilder();
sb.AppendLine("Scene: " + scene.name + " | " + scene.path + " | roots=" + scene.rootCount);
var roots = scene.GetRootGameObjects();
int i = 0;
while (i < roots.Length) {
    var go = roots[i];
    var comps = go.GetComponents<UnityEngine.Component>();
    var ct = new System.Text.StringBuilder();
    int j = 0;
    while (j < comps.Length) { if (comps[j] != null) { if (ct.Length > 0) ct.Append(", "); ct.Append(comps[j].GetType().Name); } j++; }
    sb.AppendLine($"  [{i}] {go.name} (children:{go.transform.childCount}) [{ct}]");
    i++;
}
return sb.ToString();
CSHARP
```

### Find SubScene Component
```bash
cat << 'CSHARP' | unity-cli exec
var roots = UnityEditor.SceneManagement.EditorSceneManager.GetActiveScene().GetRootGameObjects();
int i = 0;
while (i < roots.Length) {
    var sub = roots[i].GetComponent<Unity.Scenes.SubScene>();
    if (sub != null) return "SubScene on: " + roots[i].name + "\n  Path: " + (sub.SceneAsset != null ? UnityEditor.AssetDatabase.GetAssetPath(sub.SceneAsset) : "n/a");
    i++;
}
return "No SubScene found.";
CSHARP
```

### Inspect Subscene Contents (Additive Open + Close)
```bash
cat << 'CSHARP' | unity-cli exec
var subScenePath = "Assets/Scenes/X/Subscene_ECS.unity";
var subScene = UnityEditor.SceneManagement.EditorSceneManager.OpenScene(subScenePath, UnityEditor.SceneManagement.OpenSceneMode.Additive);
var sb = new System.Text.StringBuilder();
sb.AppendLine("SubScene: " + subScene.name + " | roots=" + subScene.rootCount);
var roots = subScene.GetRootGameObjects();
int i = 0;
while (i < roots.Length) {
    var go = roots[i];
    var comps = go.GetComponents<UnityEngine.Component>();
    var ct = new System.Text.StringBuilder();
    int j = 0;
    while (j < comps.Length) { if (comps[j] != null) { if (ct.Length > 0) ct.Append(", "); ct.Append(comps[j].GetType().Name); } j++; }
    sb.AppendLine($"  [{i}] {go.name} (children:{go.transform.childCount}) [{ct}]");
    int c = 0;
    while (c < go.transform.childCount) {
        var child = go.transform.GetChild(c).gameObject;
        var cc = child.GetComponents<UnityEngine.Component>();
        var cct = new System.Text.StringBuilder();
        int k = 0;
        while (k < cc.Length) { if (cc[k] != null) { if (cct.Length > 0) cct.Append(", "); cct.Append(cc[k].GetType().Name); } k++; }
        sb.AppendLine($"    [{c}] {child.name} [{cct}]");
        c++;
    }
    i++;
}
UnityEditor.SceneManagement.EditorSceneManager.CloseScene(subScene, false);
return sb.ToString();
CSHARP
```

### Verify Object Placement (Parent vs Subscene)
```bash
cat << 'CSHARP' | unity-cli exec
var parentScene = UnityEditor.SceneManagement.EditorSceneManager.GetActiveScene();
var roots = parentScene.GetRootGameObjects();
int i = 0;
while (i < roots.Length) { if (roots[i].name == "TargetName") return "FOUND in parent scene (wrong!)"; i++; }
var subScenePath = "Assets/Scenes/X/Subscene_ECS.unity";
var subScene = UnityEditor.SceneManagement.EditorSceneManager.OpenScene(subScenePath, UnityEditor.SceneManagement.OpenSceneMode.Additive);
var subRoots = subScene.GetRootGameObjects();
string found = "NOT found in either scene";
int j = 0;
while (j < subRoots.Length) { if (subRoots[j].name == "TargetName") { found = "FOUND in Subscene_ECS (correct)"; break; } j++; }
UnityEditor.SceneManagement.EditorSceneManager.CloseScene(subScene, false);
return found;
CSHARP
```

## DOTS / SUBSCENE RULES
- Inspect actual scene before creating anything. Verify `Unity.Scenes.SubScene` (not `Unity.Entities.SubScene`).
- If SubScene already exists, reuse it. Verify subscene via entity queries, not just scene inspection.
- Manual entity creation is NOT a substitute for authoring + baker + subscene conversion.
- Entity Count Zero = Hard Failure. Do not say "working" or "done". Do not hide with tests or manual entity creation.

### Creating Objects Inside a Subscene
`new GameObject()` always goes to the active scene. Must `SetActiveScene` first.

```bash
cat << 'CSHARP' | unity-cli exec
var parentScene = UnityEditor.SceneManagement.EditorSceneManager.GetActiveScene();
// Cleanup any misplaced object from prior attempt
var roots = parentScene.GetRootGameObjects();
int i = 0;
while (i < roots.Length) { if (roots[i].name == "TargetName") { UnityEngine.Object.DestroyImmediate(roots[i]); break; } i++; }

var subScenePath = "Assets/Scenes/X/Subscene_ECS.unity";
var subScene = UnityEditor.SceneManagement.EditorSceneManager.OpenScene(subScenePath, UnityEditor.SceneManagement.OpenSceneMode.Additive);
UnityEditor.SceneManagement.EditorSceneManager.SetActiveScene(subScene);
var go = new UnityEngine.GameObject("TargetName");
// add components here
UnityEditor.SceneManagement.EditorSceneManager.SetActiveScene(parentScene);
UnityEditor.SceneManagement.EditorSceneManager.SaveScene(subScene);
UnityEditor.SceneManagement.EditorSceneManager.CloseScene(subScene, false);
return "Created in subscene, saved.";
CSHARP
```
Common failures: forgetting `SetActiveScene` → object in parent scene; play mode blocks `OpenScene(Additive)`.

### Subscene Context Invariants
- Parent scene (`.unity`): lightweight GOs + `Unity.Scenes.SubScene` component pointing to subscene asset.
- Subscene asset (`.unity`): authoring GOs baked into ECS entities.
- Never open subscene with `OpenSceneMode.Single` unless explicitly required — it replaces context.
- Before any SubScene mutation: report active scene path, whether it's parent or subscene, existing SubScene GOs, referenced asset path.
- Restore and re-verify from parent scene after subscene edits.
- After two consecutive failures from quoting/escaping/context confusion: stop, print minimal diagnostic plan, run only inspection until mistake is located.

### Additive Scene Leak Warning
After any additive subscene inspection, reopen parent:
```bash
echo 'UnityEditor.SceneManagement.EditorSceneManager.OpenScene("Assets/Scenes/X/Main.unity", UnityEditor.SceneManagement.OpenSceneMode.Single);' | unity-cli exec
```
If play mode reports `DeserializeWorld can only be used on completely empty World`: stop play, reopen parent with `Single`, clear console, re-enter play.

## DOTS/ECS GOTCHAS

### IEnableableComponent: WithAll vs WithPresent vs WithDisabled
- `WithAll<T>()` — entity HAS component regardless of enabled/disabled state. **#1 cause of "stuck visible" bugs.**
- `WithPresent<T>()` — component present AND enabled. Use for "currently active" semantics.
- `WithDisabled<T>()` — component is disabled (not absent).
- `WithAbsent<T>()` — component not present at all.

### Transform Components
`LocalToParent` removed. Use `Parent`, `LocalTransform`, `LocalToWorld`.

### IJobFor (Unity 6)
`IJobParallelFor` does NOT extend `IJobFor`. `ScheduleParallel()` requires `IJobFor`. Use `IJobFor` for all parallel jobs.

### Interlocked Float Add (WRONG)
`Interlocked.Add(ref *intPtr, *(int*)&floatVal)` does integer bit-addition, NOT float addition. Use CAS loop or per-thread accumulation.

### UnsafeComponentLookup / UnsafeBufferLookup
Live in `BovineLabs.Core.Iterators` (type) + `BovineLabs.Core.Extensions` (extension method `GetUnsafeComponentLookup<T>()`). Need BOTH usings. Extension is on `ref SystemState`, NOT `EntityManager` — cannot call from `unity-cli exec`. `UnsafeComponentLookup<T>` has no `GetRefRW()` — use indexer: `var val = lookup[e]; val.Field = x; lookup[e] = val;`

### readonly struct + object initializer
All fields must be `readonly`. Cannot assign via object initializer. Remove `readonly` from struct if needed.

### ISystem vs Managed System Discovery
`world.Systems` does NOT include `ISystem` structs (unmanaged). Verify by effect (query entity count), not system list. System-entity components require `EntityQueryOptions.IncludeSystems`.

### ComponentType stackalloc conditional slots
`Span<ComponentType>` passed to `EntityManager.CreateArchetype()` must not contain default/null slots. If optional `#if` components are disabled, reduce the stackalloc length or build a list; otherwise Unity throws `ArgumentException: Component type may not be null`.

## BAKING ENTITY REFERENCE RULES
- `IComponentData` with `Entity` fields: remapped automatically ✓
- `DynamicBuffer<IBufferElementData>` with `Entity` fields: remapped automatically ✓
- `BlobAssetReference` with `Entity` fields: NOT remapped ✗
- `DynamicBuffer<IDynamicHashMap<K,Entity>>`: Entity values inside hash map NOT remapped ✗

### Dynamic Hash Map Entity Remapping (Critical)
`IDynamicHashMap<ushort, Entity>` stores Entity refs in opaque byte storage — TypeManager reflection cannot see them. All entities remain as stale baking-time indices.

**Symptoms:** `TryGetValue` returns `true` but `em.Exists(entity)` is `false`. All stale entities have `Version=1`.

**Fix options:**
1. `BakingSystem` that re-resolves entities after all bakers complete, writes back valid refs.
2. Companion `DynamicBuffer<T>` with explicit `Entity` fields (auto-remapped), rebuild hash map at runtime.
3. Replace with plain `DynamicBuffer<T : IBufferElementData { ushort Key; Entity Value; }>` — O(n) but remapping works.

## JOB SYSTEM GOTCHAS

### Cross-Job Type Tracking Loss
`IJobEntity` sourcegen auto-creates `ComponentTypeHandle<T>` for every `ref`/`in` param. When a non-`IJobEntity` job (`IJobParallelForDefer`, `IJob`) overwrites `state.Dependency`, safety system reports type X "not assigned to Dependency". **Fix:** Use `UnsafeComponentLookup<T>` / `UnsafeBufferLookup<T>` in the `IJobEntity` job.

### IJobEntity Aliasing Trap
`ref T` param + `ComponentLookup<T>` field on same `IJobEntity` → `InvalidOperationException: two containers may not be the same`. **Fix:** Remove manual lookup (use only params), or switch to `UnsafeComponentLookup<T>`.

### Parallel Buffer Write Safety
`BufferLookup<T>` doesn't support parallel writing. **Fix:** Use `UnsafeBufferLookup<T>` with `[NativeDisableParallelForRestriction]`.

### IJobParallelHashMapDefer — Per-Entry, Not Per-Key
`ExecuteNext` is called once per hash map entry. Do NOT call `GetValuesForKey()` inside — it duplicates data. Use the value directly.

### NativeList Instance Fields in Parallel Jobs
Instance `NativeList`/`NativeArray` fields are SHARED across parallel invocations = data race. **Fix:** Allocate inside `Execute()` with `Allocator.Temp` (thread-local, fast).

### SetComponentEnabled in Parallel Jobs
Modifies chunk-level bitmask — entities in same chunk = data race. **Fix:** Use `EntityCommandBuffer.ParallelWriter`.

### IJobParallelHashMapDefer Schedule Pattern
```csharp
// Works with both NativeParallelHashMap and NativeParallelMultiHashMap
state.Dependency = job.ScheduleParallel(hashMap, 64, state.Dependency);
// Also: job.ScheduleParallel(hashMap.AsReadOnly(), 64, state.Dependency);
// Requires: using BovineLabs.Core.Jobs;

// ExecuteNext is per ENTRY not per key — don't call GetValuesForKey() inside:
public void ExecuteNext(int entryIndex, int jobIndex) {
    this.Read(HashMap, entryIndex, out var key, out var value);
    buffer.Add(value); // use value directly
}
```

### Burst Recursion → Iterative Stack
```csharp
var stack = new NativeList<(Entity, TimerData)>(8, Allocator.Temp);
stack.Add((rootEntity, rootSource));
while (stack.Length > 0) {
    var (current, source) = stack[stack.Length - 1];
    stack.RemoveAtSwapBack(stack.Length - 1);
    // process, push children
}
stack.Dispose();
```
Multiple threads calling `buffer.Add()` on same buffer = corruption. **Fix:** Extract unique keys first, then use `IJobParallelForDefer` per key.

### Recursion in Burst Jobs
Not supported. Rewrite as iterative with explicit `NativeList` stack.

### Main-Thread Read After Scheduling Job
`GetSingleton<T>()` on main thread races with prior job writing T. **Fix:** `state.Dependency.Complete()` before any main-thread component read. Also applies to `SetComponent` after `map.Build(...)` and `NativeCollection.Clear()` while prior job reads it.

### ECB Sort Key: Use entryIndex, not jobIndex
`jobIndex` can overlap across threads. `entryIndex` is unique per hash map entry.

### ToEntityArray foreach Leak
```csharp
// WRONG — NativeArray never disposed
foreach (var e in query.ToEntityArray(Allocator.Temp)) { ... }
// CORRECT
var arr = query.ToEntityArray(Allocator.Temp);
for (int i = 0; i < arr.Length; i++) { ... }
arr.Dispose();
```

## COMPONENT LOOKUP PATTERNS

### TryGetComponent (avoid double lookup)
```csharp
// BAD: two lookups
if (lookup.HasComponent(e)) var v = lookup[e];
// GOOD: one lookup
if (lookup.TryGetComponent(e, out var comp)) ...
```

### RefRW Direct Reference (avoid copy)
```csharp
// BAD: copies struct twice
var d = debug.ValueRW; d.Field = x; debug.ValueRW = d;
// GOOD: direct reference
ref var d = ref debug.ValueRW; d.Field = x;
```

### GetSingleton Without RequireForUpdate
Add `state.RequireForUpdate<T>()` in `OnCreate` for every `GetSingleton<T>()` in `OnUpdate`. Missing = latent crash.

## PERFORMANCE PATTERNS
- `math.lengthsq()` vs `math.length()` for comparisons — no sqrt needed.
- `RemoveAtSwapBack(i)` vs `RemoveAt(i)` in reverse-iteration loops — O(1) vs O(n).
- Cache `EntityQuery` as class field — don't rebuild in `Update()` every frame.
- `UnsafeComponentLookup<T>` indexer write-back: `var v = lookup[e]; v.F = x; lookup[e] = v;`

## POSTTRANSFORMMATRIX REPARENTING
PTM is baked diagonal scale matrix. After reparenting, old PTM compounds with new parent's scale chain → distortion. Compensation: `float4x4.Scale(originWorldAxisScales / newParentWorldAxisScales)`. Extract per-axis world scale: `float3(math.length(m.c0.xyz), math.length(m.c1.xyz), math.length(m.c2.xyz))`. Store `bool HadPostTransformMatrix` to know whether to restore on detach.

## MANAGED COMPONENT WRAPPER PATTERN
For MonoBehaviour queryable by ECS via `SystemAPI.Query<T>`: create `public class FooComponent : IComponentData { public Foo Value; }`. Baker: `AddComponentObject(entity, new FooComponent { Value = authoring })`. Wrapper must live in same assembly as MonoBehaviour (or an assembly that references it) — never in a lower-level assembly that the MonoBehaviour's assembly depends on (circular dependency).

## MONOBEHAVIOUR PLACEMENT
ECS runtime system needs MonoBehaviour → MonoBehaviour goes in Runtime assembly (not Authoring with `UNITY_EDITOR` constraint). Only Baker stays in Authoring. Authoring asmdef must reference Runtime assembly.

## CHANGEDLIST + ALLOCATOR.TEMP LIFETIME TRAP
`ChangedList<T>` stores `NativeList<T>` by value (handle copy). If assigned a `Temp`-allocated list, allocation is reclaimed at frame end → `ObjectDisposedException` next frame. **Fix:** Use `Allocator.Persistent` field on system, clear + rebuild each frame, dispose in `OnDestroy`. Do NOT use `ChangedList.SetValue()` on an unallocated list.

## YAML EDITING SAFETY
Prefer Python for YAML find-replace: `open(path).read()` → `.replace(old, new)` → `write`. Then `reserialize`. For adding references to serialized arrays, prefer Editor API via `exec` (SerializedObject/SerializedProperty). Direct GUID insertion risks nullification on reserialize.

## ASMDEF SAFETY
Inspect current asmdef first. Identify exact missing reference. Change only minimal required set. Compile. Verify. No stacked guesses. When struct from assembly B has fields from C: A must reference BOTH B and C (`CS8377` + `CS0012` = missing transitive reference).

## TransformUsageFlags
Use `Dynamic` for authoring whose runtime system queries `LocalTransform`. `None` may strip `LocalTransform` → system query returns zero entities.

## SPECIAL PATTERNS

### PlayableDirector in Subscene
`FindObjectOfType<PlayableDirector>()` returns null from parent scene context. Open subscene additively first, find object, close after.

### Healing Area Trigger Physics
For the `Healing Area/Healer Trigger` object, the `PhysicsShapeAuthoring` collision response must be set to **Raise Trigger Events**. Without this, the stateful trigger timeline will not receive enter events and healing will not fire.

### Inspecting Authoring Components via SerializedObject
```csharp
var comp = go.GetComponent("TargetsAuthoring"); // string lookup — no using needed
var so = new UnityEditor.SerializedObject(comp);
var sp = so.GetIterator();
while (sp.NextVisible(true)) { if (sp.name == "m_Script") continue; /* read sp */ }
```

### Baker ECB Pattern (BakingSystems)
```csharp
var ecb = new EntityCommandBuffer(Allocator.Temp);
foreach (var binding in SystemAPI.Query<RefRO<TrackBinding>>().WithOptions(...))
    if (!SystemAPI.HasComponent<T>(target)) ecb.AddComponent<T>(target);
ecb.Playback(state.EntityManager);
ecb.Dispose();
```

### FixedString Burst Compatibility
`FixedString.Append("literal")` causes Burst `BC1016` after Collections update. Remove `[BurstCompile]` from debug-only jobs that use string appends.

### SetComponent Guard for Optional Components
```csharp
if (LocalTransformLookup.HasComponent(entity))
    ECB.SetComponent(sortKey, entity, childTransform);
```

### BlendTree2D Direction Smoothing
Use `ClockData.DeltaTime` from track binding entity (respects scaled time), not `SystemAPI.Time.DeltaTime`.

### Float4x4 Zero-Scale Guard
```csharp
var scale3 = new float3(math.length(m.c0.xyz), math.length(m.c1.xyz), math.length(m.c2.xyz));
if (math.lengthsq(scale3) > 1e-12f) { m.c0.xyz /= scale3.x; m.c1.xyz /= scale3.y; m.c2.xyz /= scale3.z; }
```

## TAG/KEY UNIQUENESS
When building lookup structures keyed by byte/int id: verify all keys are unique. Duplicate keys = silent wrong-target resolution (first match wins). Enumerate all schema assets, print ids, check for duplicates.

## ENTITYLINK DEBUGGING PATTERN

EntityLinks: `EntityLinkSource` (component) + `EntityLink` buffer (`DynamicHashMap<ushort, Entity>`) on root entities.

```bash
cat << 'CSHARP' | unity-cli exec --usings Unity.Entities,BovineLabs.Timeline.EntityLinks.Data,BovineLabs.Core.Iterators
var em = World.DefaultGameObjectInjectionWorld.EntityManager;
var q = em.CreateEntityQuery(typeof(EntityLinkSource));
var entities = q.ToEntityArray(Unity.Collections.Allocator.Temp);
int i = 0;
while (i < entities.Length) {
    var e = entities[i];
    if (em.GetName(e) == "Player" && em.HasBuffer<EntityLink>(e)) {
        var map = em.GetBuffer<EntityLink>(e).AsHashMap<EntityLink, ushort, Entity>();
        int k = 0;
        while (k < 10) {
            if (map.TryGetValue((ushort)k, out var target))
                return "key=" + k + " -> " + em.GetName(target) + " exists=" + em.Exists(target);
            k++;
        }
    }
    i++;
}
q.Dispose();
return "No links found";
CSHARP
```
If all targets show `exists=False` with `Version=1` → entity remapping failed. See Dynamic Hash Map section.

`EntityLinkSourceAuthoring` uses `Schemas[]` (array of `EntityLinkSchema` ScriptableObjects), each with an `id` int field. Root entity = `EntityLinkRootAuthoring` GameObject. Baker builds single `EntityLink` buffer with all (key, entity) pairs.

## TIMELINE QUERY EXAMPLES

```bash
# Count active clips at runtime
cat << 'CSHARP' | unity-cli exec --usings Unity.Entities,BovineLabs.Timeline.Data
var em = World.DefaultGameObjectInjectionWorld.EntityManager;
var q = em.CreateEntityQuery(typeof(ClipActive));
return "Active clips: " + q.CalculateEntityCount();
CSHARP

# Inspect timeline asset at edit time (not in play mode)
cat << 'CSHARP' | unity-cli exec --usings UnityEngine.Playables,UnityEngine.Timeline
var pd = UnityEngine.Object.FindObjectOfType<PlayableDirector>();
if (pd == null) return "No PlayableDirector";
var tl = pd.playableAsset as TimelineAsset;
if (tl == null) return "No TimelineAsset";
var sb = new System.Text.StringBuilder();
var roots = new System.Collections.Generic.List<TrackAsset>(tl.GetRootTracks());
sb.AppendLine("Timeline: " + tl.name + " tracks=" + roots.Count);
int t = 0;
while (t < roots.Count) {
    var track = roots[t];
    var binding = pd.GetGenericBinding(track);
    var clips = new System.Collections.Generic.List<TimelineClip>(track.GetClips());
    sb.AppendLine("  [" + t + "] " + track.name + " binding=" + (binding != null ? binding.name : "null") + " clips=" + clips.Count);
    t++;
}
return sb.ToString();
CSHARP
```
- `BovineLabs.Timeline.Data` — TimelineActive, ClipActive, Clip, ClipWeight, LocalTime, TrackBinding, TimerData
- `BovineLabs.Timeline.Core` — TimelineReference, StartUI
- `BovineLabs.Timeline.Animation` — BlendGroupEntry, SmoothBlendGroupEntry, FallbackBlend, BlendTreePlaybackStateElement
- `Rukhanka` — AnimationToProcessComponent, AnimationClipBlob, BlobDatabaseSingleton

### Timeline Entities Only Exist at Runtime
At edit time: no `ClipActive`, `TrackBinding`, etc. entities. At runtime: no `PlayableDirector` found by `FindObjectsOfType`.

### Reading Timeline Assets
`GetRootTracks()` and `GetClips()` return `IEnumerable<T>` — no indexer. Wrap: `new List<T>(enumerable)`.

### Timeline Debugging Order
1. Check PlayableDirector generic bindings (`m_SceneBindings` via SerializedObject)
2. Check clip serialized properties (LinkSchema, ResolveRule, TransformFlags)
3. Resolve LinkSchema to byte id
4. Check `EntityLookupStoreData` buffer — verify each entry's `Tag` and `em.Exists(entry.Value)`
5. If entity refs invalid → baking storage wrong (blob vs buffer)
6. If refs valid but wrong target → duplicate tag ids
7. Walk ResolveRule logic manually
8. After fix: stop + re-enter play mode (baker must re-run). Verify `EntityLinkAttachState.IsAttached`.

## QUILL DEBUG DRAWING
Requires editor prefs:
```bash
cat << 'CSHARP' | unity-cli exec
UnityEditor.EditorPrefs.SetBool("draw.enabled-global", true);
UnityEditor.EditorPrefs.SetBool("draw.editor-playmode", true);
return "Draw prefs enabled";
CSHARP
```
For grids: use `Drawer.Line()` not `Drawer.Cuboid()` (filled box is nearly invisible). Systems must declare `state.RequireForUpdate<DrawSystem.Singleton>()`.

### Assigning / Creating Materials
```bash
# Load existing material
cat << 'CSHARP' | unity-cli exec
var go = UnityEngine.GameObject.Find("Cube");
var mat = UnityEditor.AssetDatabase.LoadAssetAtPath<UnityEngine.Material>("Assets/Materials/MyMat.mat");
if (mat != null) go.GetComponent<UnityEngine.Renderer>().material = mat;
return mat != null ? "assigned" : "not found";
CSHARP

# Create new material from shader
cat << 'CSHARP' | unity-cli exec
var mat = new UnityEngine.Material(UnityEngine.Shader.Find("Standard"));
mat.color = new UnityEngine.Color(1f, 0.5f, 0f);
UnityEngine.GameObject.Find("Cube").GetComponent<UnityEngine.Renderer>().material = mat;
return "assigned";
CSHARP
```

## EDITOR TOOLING UX PATTERN
When improving Unity custom inspectors, bias toward native Unity behavior:
- Left click selects; doesn't mutate unless clearly an edit field/button
- Shift-click extends range selection; Ctrl/Cmd-click toggles
- Right click: `GenericMenu.ShowAsContext()` with conventional actions
- Numeric data: visible `IntField`/`FloatField`, not only painted cells
- Support Ctrl+C, Ctrl+V, Ctrl+A when selection exists
- Show raw data in scroll-contained foldout
- Keep editors scroll-contained; never let grids overtake inspector
- Preserve destructive/global actions like Clear All when replacing custom UI
1. `find Packages -name "*.cs" | xargs grep -rn "OldName"`
2. `find Library/PackageCache -name "*.cs" | xargs grep -rn "OldName"`
3. `find . -name "*.asset" -o -name "*.unity" | xargs grep -l "OldName"`
4. Compile, check errors.
5. If type in serialized assets: stop play mode first, then `reserialize`.

## AFTER CODE CHANGES: STANDARD VERIFY SEQUENCE
```bash
unity-cli refresh_unity --mode force --compile request
sleep 5 && unity-cli exec "return 42;"   # reconnect after compile
unity-cli console --filter error          # must be empty
unity-cli console --clear true
unity-cli manage_editor --action play
sleep 8                                   # wait for subscene load
# verify runtime state
unity-cli console --filter error          # must be empty
```

## REPORTING STYLE
Order: (1) what was inspected, (2) what was changed, (3) compilation result, (4) direct verification result, (5) remaining blocker if any. Never compress into a vague success statement.

## MISC
- `embedded Unity package requires package.json` at `Packages/<name>/` root.
- `reserialize` cannot run during play mode. Stop first.
- `foreach` keyword works in exec; if it fails, use `while` with index.
- Debug systems: wrap in `#if UNITY_EDITOR || BL_DEBUG`.
- ECS test leak detection: `TestLeakDetectionAttribute` AfterTest runs before `ECSTestsFixture.TearDown()` — avoid on `ECSTestsFixture` methods.
- `TryVerb` pattern: prefer `bool TryResolveTarget(..., out Entity target)` over returning nullable Entity.
- MonoBehaviour ↔ ECS state: if both MB and system write same ECS component, they race. System is single writer.
- Stub detection: method always returning `Entity.Null`/`default` → it's a TODO. Implement it.
- Duplicate file detection: `find Packages -name "*.cs" | xargs grep -l "ClassName"`. Fix: keep canonical version (lower-level assembly), delete other, check callers.

## REFERENCES

- [Editor World Architecture](references/editor-world-architecture.md) — Editor world lifecycle, system ordering, PlayableGraph preview, `[DisableAutoCreation]` bootstrapping, `EnableSystemSorting` pattern. Read before any editor-time ECS work.

[Check Script Structure](/ScriptStructure.md)
