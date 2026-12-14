# GraphWeaverPlugin Wiki

## 📖 Table of Contents
1. [Project Overview](#project-overview)
2. [Installation & Configuration](#installation--configuration)
3. [Quick Start](#quick-start)
4. [Undo & Redo](#undo--redo)
5. [Blueprint Nodes Deep Dive](#blueprint-nodes-deep-dive)
6. [API Reference](#api-reference)
7. [Advanced Usage](#advanced-usage)
8. [Example Projects](#example-projects)
9. [FAQ](#faq)
10. [Performance Optimization Guide](#performance-optimization-guide)

---

## Project Overview

### What is GraphWeaverPlugin?

**GraphWeaverPlugin** is a Blueprint plugin for Unreal Engine 5 that lets you build graph / tree data structures of any shape at runtime. Dialogue trees, quest networks, skill trees, AI state machines, level unlock flows, item-crafting trees — anything that can be described as "nodes with parent-child and sibling relationships" fits this plugin.

The plugin ships dedicated K2 nodes (`SpawnGraphView`, `SpawnGraphNode`, `GetDCStruct`, `DCStructDeserialize`, …) so you never have to write C++ to use it, and it includes a complete save / load path for your graphs.

> 🆕 **New in this release: full undo / redo support.** `Ctrl+Z` and `Ctrl+Y` now work correctly on every GraphWeaver node. See [Undo & Redo](#undo--redo).

### Version Compatibility

| Unreal Engine | Branch / Folder | Plugin Version |
|---------------|-----------------|----------------|
| 5.3 | `UE_5.3` | 1.0.5 |
| 5.4 | `UE_5.4` | 1.0.5 |
| 5.5 | `UE_5.5` | 1.0.5 |
| 5.6 | `UE_5.6` | 1.0.5 |
| 5.7 | `UE_5.7` | 1.0.5 |
| 5.8 | `UE_5.8` | 1.0.5 |
| 5.9 | `UE_5.9` | 1.0.5 |

> **All seven versions share identical runtime logic.** The only differences between them are the `#include` paths inside the headers (they point at different engine module locations per UE version). Every node, pin, function name and behaviour described in this wiki is therefore valid for **UE 5.3 through 5.9**.

> **Platform:** the plugin declares `PlatformAllowList: Win64` for both of its modules, so it is currently a Windows-only plugin.

### Module Layout

The plugin contains two modules:

| Module | Type | Purpose |
|--------|------|---------|
| `GraphWeaverPlugin` | `Runtime` | The data classes (`UGraphView`, `UGraphNode`, `UNodeInfoBase_GraphWeaver`, `UFunctionTools_GraphWeaver`, …) and all runtime logic. |
| `UK2NodeTools` | `UncookedOnly` | The editor-side K2 nodes, plus the per-user GUID used for collaboration protection. |

Module dependencies:

- `GraphWeaverPlugin` → `Core`, `GameplayTags` (public); `CoreUObject`, `Engine`, `Slate`, `SlateCore` (private)
- `UK2NodeTools` → `Core`, `GraphWeaverPlugin`, `UnrealEd`, `Kismet`, `KismetCompiler`, `BlueprintGraph` (public); `CoreUObject`, `Engine`, `Slate`, `SlateCore` (private)

> Optional integration hook: `FunctionTools.h` and `K2NodeForGraph.h` will `#include "../../../Source/GraphWeaverFive/GraphWeaverFive.h"` automatically **if that file exists**. This is an optional place to declare your own log category (`GraphWeaverLog`) used by the plugin's test-code paths. The plugin compiles fine without it.

### Core Class Analysis

- **UGraphView** — Owns and maintains the entire graph structure. It is the central controller: almost every operation on the structure should be performed through it. Its Blueprint-visible state includes `RealNodes`, `Clans`, `WayToDealSameNode`, `ErrorCodeForConstructView`, `NodeRemoved`, and the two "waiting" lists `WillVerticalAwakeNode` / `WillHorizontalAwakeNode`.

- **UGraphNode** — Represents one node *as seen by the Blueprint designer*. It is only a carrier: it holds the name input (`NamesInput`) and forwards it to the `GraphView`. It cannot be serialized by itself, so the graph stores a **mirror** of it (`NamesInputNodeMirror`) inside `RealNodes`.

- **UNodeInfoBase_GraphWeaver** (Blueprint display name: `NodeInfoBase`) — The base class that actually stores node information. It holds `Family` (parents / children / brothers), `IndexInRealNodes`, `Tags` (a `FGameplayTagContainer`), `ExplicitName`, `NamesInputNodeMirror` and `Activated`. Create your own subclass if you need to attach extra data to every node.

  > To use a custom subclass, set the **`RealNodesType`** pin on `SpawnGraphView` to your class. The `GraphView` then instantiates that class for every node it creates.

- **FDCBasicInfoForWholeView** — The "basic information" of a whole `GraphView`, used as the primary save/load carrier. Its four fields are `Clans`, `WillVerticalAwakeNode`, `WillHorizontalAwakeNode` and `NodeRemoved`. Everything else about the view (owner, name, construction config) is re-supplied by the `SpawnGraphView` node at runtime.

- **FDCStruct_GraphWeaver** (Blueprint display name: `DCStruct`) — A snapshot of a single node's information. Its fields are `Names` (a `FNamesInputNodeMirror`), `Family`, `Tags`, `IndexInRealNodes` and `Activated`. Define your own struct inheriting from it to store extra per-node data.

- **UDCWrapper_GraphWeaver** — The Blueprint-facing container that exposes a `DCStruct`. **Whenever you define a custom `DCStruct`, you must also define a matching custom `DCWrapper`**, because the `GetDCStruct` node uses the wrapper's `GetStructType()` to decide the type of its output array.

### Core Blueprint Nodes Overview

- **SpawnGraphView** — Creates a `UGraphView`. Use this instead of `SpawnActorFromClass`; the K2 node wires up owner, name, construction config and the pre-allocation for you.

- **SpawnGraphNode** — Creates a `UGraphNode`. Do not use `SpawnActorFromClass` for this either.

- **GetDCStruct** — Serialises every node of a `GraphView` into an array of `DCStruct`s, for saving / archiving.

- **DCStructDeserialize** — Restores every node of a `GraphView` from an array of `DCStruct`s.
  ⚠️ Before using it you **must** call `ResetBasicInformFromBasicDC` on the target `GraphView`.

- **ValidateRankingConsistency** / **ValidateRankingConsistencyLight** — Verify that the `Ranking` values inside `Family` are still consistent. The `…Light` variant performs the same check but prints no logs.

> ✅ All of the nodes above fully support **undo (`Ctrl+Z`) and redo (`Ctrl+Y`)**, as well as copy/paste and multi-select editing. See [Undo & Redo](#undo--redo).

### Special Mechanics

#### How a node finds its view

`SpawnGraphNode` and `GetDCStruct` are bound to a `SpawnGraphView` through its **GraphViewName**:

1. When you create a `SpawnGraphView`, the plugin generates a unique 5-character **GraphViewName** (read-only pin) and a hidden **LinkName**.
2. You type (or paste) that `GraphViewName` into the `GraphViewName` pin of your `SpawnGraphNode`.
3. As soon as the name matches a known view, the node silently fills its own hidden `ViewLinkName` pin with that view's `LinkName`.
4. At runtime the node resolves its `GraphView` through that `LinkName`.

Because of this, when you rename a `SpawnGraphView`, every node pointing at it is updated automatically — you never have to edit them one by one.

> There is **no** "Link vs. Name" switch and **no** Blueprint-family picker in this version. Binding is done purely through `GraphViewName`.

#### Collaboration and the PerUserGuid mechanism

Every GraphWeaver node stores the GUID of the user who created it. A node created by someone else cannot be modified or deleted by you, so teams can work on the same Blueprint without stepping on each other.

Because the GUID is stored locally per machine, switching computers means you lose the ability to modify the nodes you created on the original machine. To regain access, copy the following entry from the original computer:

```
[/Script/UK2NodeTools.GraphWeaverPerUserGuid]
UserGuid = xxx
```

and overwrite the corresponding entry on your current computer. The UserGuid is typically stored at:

**YourProject → Saved → Config → WindowsEditor → EditorPerProjectUserSettings.ini**

<img width="440" height="60" alt="image" src="https://github.com/user-attachments/assets/2088e949-00c0-4b2a-8da7-f7c47adf9472" />

---

## Installation & Configuration

### Method 1: Install via Fab Marketplace (Recommended)

1. Open the Epic Games Launcher and go to the **Fab** Marketplace.
2. Search for **"GraphWeaver"**.
3. Click **"Install to Engine"**.
4. Open the plugin window and enable **Graph Weaver Plugin**.

### Method 2: Manual install from the source repository

The source is published per engine version. Copy the folder that matches your engine version:

```
<YourProject>/Plugins/GraphWeaverPlugin/
```

i.e. copy the whole `UE_5.x/GraphWeaverPlugin` directory from the repository into your project's `Plugins` folder, then enable the plugin and regenerate project files.

---

## Quick Start

### Step 1: Create the GraphView

1. In any Blueprint, right-click and search for **"SpawnGraphView"**.
2. Place the node in the Event Graph.
3. Configure the pins:
   - **GraphViewName** — *read-only*. A unique 5-character random string is generated automatically. You never need to type it; other nodes point at it by copying it.
   - **WayToDealSameNode** — How to react when two nodes share the same `SelfName` (see [Duplicate Node Handling](#duplicate-node-handling-strategy)).
   - **RealNodesType** — The `NodeInfoBase` subclass used to store node data. Leave it as `NodeInfoBase_GraphWeaver` unless you have a custom subclass.
   - **AllocateSize** — The approximate number of nodes you expect to add (excluding the built-in root). Setting it pre-reserves the internal array and makes construction slightly faster.
   - **ConstructConfig** — Expands into two sub-pins:
     - **NamingOfRules** — `true` by default. Turns on prefix-based ("family") indexing. Set to `false` to save memory if your node names follow no common pattern.
     - **Precision** — How many leading characters of a name define a family. `1` by default. Ignored when `NamingOfRules` is `false`.
   - **LinkName** — *hidden*. An internal unique identifier used to bind nodes to this view. You should not touch it.

### Step 2: Add GraphNodes

1. Right-click and place a **"SpawnGraphNode"** node.
2. Configure the pins:
   - **GraphViewName** — Type (or paste) the `GraphViewName` of the target `SpawnGraphView`. As soon as it matches a view, the node silently binds itself to it.
   - **NamesInput** — Expand the struct pin and fill in:
     - **SelfName** — The unique name of this node (e.g. `"A1"`). It **must not** be `"Root"`, because every `GraphView` already owns a root node named `Root`.
     - **ParentNames** — Array of parent node names. If the array is empty, or contains an empty string, the parent defaults to the **`Root`** node.
     - **BroNames** — Array of sibling node names. An empty array means "no siblings". The array must not contain an empty string or `"Root"` — the root node can never be a sibling.
   - **AutoBuild** — *hidden pin*; toggle it in the node's **Details** panel. When enabled (default), the node automatically joins the graph as soon as it executes. When disabled, you must call `ProcessInformAuto` yourself.

> **Duplicate names are your responsibility.** The plugin does not scan for repeated strings inside `ParentNames` / `BroNames`. If you list the same parent twice, you will create a duplicated relationship. Check your data before building.

> The full pin list of every node is documented in [Blueprint Nodes Deep Dive](#blueprint-nodes-deep-dive).

### Step 3: Build a simple graph

**Example: a root node, a parent node and a child node**

```蓝图
Event Begin Play
   └─ SpawnGraphView (GraphViewName = auto-generated)
        └─ SpawnGraphNode (SelfName = "A1", ParentNames = [""])
             └─ SpawnGraphNode (SelfName = "B1", ParentNames = ["A1"])
                  └─ Print String ("Graph construction completed!")
```

**Node data example:**

- Node `A1`: `SelfName="A1"`, `ParentNames=[""]`
- Node `B1`: `SelfName="B1"`, `ParentNames=["A1"]`
- Node `C1`: `SelfName="C1"`, `ParentNames=["A1"]`, `BroNames=["B1"]`

### Step 4: Query the graph data

| What you want | Where |
|---------------|-------|
| The `NodeInfo` that belongs to a `GraphNode` | `GraphNode → ObtainSelfNodeInfo` |
| All activated descendants of a node | `GraphNode → ObtainAllActivatedChildNodeInfo` or `FunctionTools → ObtainAllActivatedChildNodeInfo` |
| All activated siblings of a node | `GraphNode → ObtainAllActivatedBroNodeInfo` or `FunctionTools → ObtainAllActivatedBroNodeInfo` |
| Only the *direct* children + siblings | `FunctionTools → ObtainDirectActivatedChildAndBroNodeInfo` |
| All children, regardless of `Activated` | `FunctionTools → ObtainAllChildNodeInfo` |
| The `GraphView` and index of a `GraphNode` | `FunctionTools → GetViewAndIndexFromNode` |

All of these return **indexes into `GraphView.RealNodes`**, not object references. Use `RealNodes` (or `ObtainSelfNodeInfo`) to turn an index back into data.

### Step 5: Runtime dynamic modification

```蓝图
// Dynamically add a new node
SpawnGraphNode (SelfName = "D1", ParentNames = ["C1"])
   └─ (AutoBuild enabled → the node joins the graph automatically)
```

```蓝图
// Dynamically delete the NodeInfo behind a GraphNode
GraphView
   └─ RemoveNodes
```

```蓝图
// Re-add a previously deleted node back into the GraphView
GraphView
   └─ ReAddNode (GraphNode*)
```

```蓝图
// Repair the Ranking values of every Family entry in the GraphView
GraphView
   └─ FixupRanking
```

> `RemoveNodes` and `FixupRanking` are **static functions of `UFunctionTools_GraphWeaver`** (the "GraphWeaver|FunctionTools" category), not member functions of `GraphView`. `GraphNode` additionally exposes a convenience wrapper called **`RemoveSelfInfo(RemoveChild, ReorderRanking)`**.

### Step 6: Serialisation and deserialisation of a GraphView

**1.** Create a variable of type **`DCBasicInfoForWholeView`** to hold the view's basic information.

<img width="390" height="110" alt="image" src="https://github.com/user-attachments/assets/277ba08c-db44-4d2f-9fcd-a756341299f7" />

**2.** Create an array variable of type **`DCStruct`** (or your own custom struct) to hold the information of each node.

<img width="400" height="62" alt="image" src="https://github.com/user-attachments/assets/73a500fe-c0e6-4a7c-9eff-73c26483b171" />

**3.** Use **`GetBasicDCForWholeView`** to fill `BasicViewInfo`.

<img width="493" height="147" alt="image" src="https://github.com/user-attachments/assets/b504207e-45cc-405d-af17-d28c95c272d3" />

**4.** Use the **`GetDCStruct`** node to fill the `DCStruct` array (or your own custom array).

> ⚠️ *The screenshot below was taken on an older build. On UE 5.3 – 5.9 the node has a `DCWrapper` class pin and a `GraphView` object pin instead of the old "Get View Way / Graph View In" pins — see [GetDCStruct](#getdcstruct) for the current pin list.*

<img width="568" height="259" alt="image" src="https://github.com/user-attachments/assets/1a1d2b2e-f95e-4001-a748-fc741a4c061a" />

**5.** On load, call **`ResetBasicInformFromBasicDC`** first — this restores the view's basic information. **This step must be performed first.**

Then call **`DCStructDeserialize`** to restore every node from the `DCStruct` entries. **This must be done as the second step.**

<img width="643" height="265" alt="image" src="https://github.com/user-attachments/assets/52a581dc-07c5-40ff-b8ea-0eecfcbbcfec" />

---

## Undo & Redo

### 🆕 Undo and redo are now fully supported

Earlier versions of this plugin explicitly forbade `Ctrl+Z` / `Ctrl+Y` on GraphWeaver nodes, because they would corrupt the graph. **That restriction has been removed.** In the current version (UE 5.3 – 5.9) you can freely:

- ✅ Undo (`Ctrl+Z`) and redo (`Ctrl+Y`) any GraphWeaver node operation
- ✅ Delete a `SpawnGraphView` / `SpawnGraphNode` and bring it back with undo
- ✅ Copy and paste nodes
- ✅ Multi-select and edit several nodes at once
- ✅ Undo and redo changes made to the `NamesInput` pins

### Why it used to break, and how it works now

The plugin keeps its registry of views and nodes in **native C++ singletons**. Unreal's undo system only rolls back `UObject` state — it cannot roll back a C++ singleton, so an old undo used to leave the plugin's registry pointing at nodes that no longer existed.

To solve this, `SpawnGraphView` and `SpawnGraphNode` now keep a small **redo/undo stack** (`RedoUndoStackHelper`) that counts how many operations each node has performed. When the editor performs an undo or a redo, the plugin:

1. Re-registers the view in the global view registry — or removes it again if the node was deleted.
2. Re-synchronises the hidden `ViewLinkName` of **every** node that points at that view, so the node↔view binding survives the operation.
3. Re-registers / unregisters the node itself in the global node registry.

The result is that undoing the creation of a `SpawnGraphNode` cleanly detaches it, and redoing it cleanly re-attaches it — no orphaned views, no broken links, no build errors.

`GetDCStruct` and `DCStructDeserialize` rebuild their pins during node reconstruction, so their output pin type is restored correctly after an undo or redo as well.

---

## Blueprint Nodes Deep Dive

### SpawnGraphView

**Node tooltip:** *A central controller for managing all node information*

**Input pins**
| Pin | Type | Notes |
|-----|------|-------|
| `Exec` | Execution flow | Entry |
| `GraphViewName` | String | **Read-only.** Auto-generated 5-character unique name. Copy this value to point other nodes at this view. |
| `WayToDealSameNode` | `EWayToDealSameGraphNode` | `NothingToDo` / `OnlyWarningSameNode`. |
| `RealNodesType` | Class | Defaults to `NodeInfoBase_GraphWeaver`. Set your custom `NodeInfoBase` subclass here. |
| `AllocateSize` | Integer | Expected node count, used for pre-allocation. Default `0`. |
| `ConstructConfig` | Struct | Expands into `NamingOfRules` (bool) and `Precision` (int). |
| `LinkName` | String | **Hidden.** Internal binding id. |

**Output pins**
| Pin | Type | Notes |
|-----|------|-------|
| `Then` | Execution flow | Exit |
| `GraphView` | `GraphView` object | The created view. |

**Notes**
- ✅ **Undo / redo are supported.** Creating and deleting this node can be freely undone and redone.
- ℹ️ **Copying** this node creates an *independent* new view with a freshly generated `GraphViewName` and `LinkName`. The copy does **not** inherit the original's nodes — you still have to add nodes to it yourself.
- ✅ Changing `GraphViewName` propagates to every node that references it.

### SpawnGraphNode

**Node tooltip:** *A node specifically designed for generating GraphNode*

**Input pins**
| Pin | Type | Notes |
|-----|------|-------|
| `Exec` | Execution flow | Entry |
| `GraphViewName` | String | Type in the name of the target `SpawnGraphView`. The node binds itself automatically once the name matches. |
| `NamesInput` | Struct `NamesInput` | Expands into `SelfName`, `ParentNames`, `BroNames`. |
| `AutoBuild` | Boolean | **Hidden pin** — toggle it in the node's Details panel. Default `true`. |
| `ViewLinkName` | String | **Hidden.** Filled in automatically. |
| `NodeName` | String | **Hidden.** Internal unique id of this node. |

**Output pins**
| Pin | Type | Notes |
|-----|------|-------|
| `Then` | Execution flow | Exit |
| `GraphNode` | `GraphNode` object | The created node. |

**`NamesInput` sub-pins**
- `SelfName` — unique name of the node; must not be `Root`.
- `ParentNames` — array of parent names; empty / empty-string means `Root`.
- `BroNames` — array of sibling names; must not contain `""` or `"Root"`.

**Notes**
- ✅ **Undo / redo are supported**, including changes to the `NamesInput` pins.
- ℹ️ **Copying** this node creates a new node with a new internal id. If you paste it somewhere it cannot reach the original view, its `GraphViewName` is cleared so that you can re-point it manually.
- ⚠️ The brother relationship is declared **unidirectionally** — declare it on one side only.
- ✅ `GraphViewName` can be changed at any time; the node re-binds automatically.

### GetDCStruct

**Node tooltip:** *Retrieve the corresponding data from each 'NodeInfo' for serialization.*

**Pins**
- `Exec` / `Then` — execution flow.
- `DCWrapper` — Class pin, defaults to `DCWrapperForDefaultStruct`. Pick your own wrapper class here if you defined one.
- `GraphView` — the target view.
- `DCStruct` — **output array**, whose element type is decided by the wrapper's `GetStructType()`.

> ⚠️ *An earlier screenshot of this node is still visible in [Step 6](#step-6-serialisation-and-deserialisation-of-a-graphview); it shows the legacy pin layout. The pin list above is the current one.*

### DCStructDeserialize

**Node tooltip:** *Deserialize each 'NodeInfo' based on the stored data. Note that before using the node, you must first call GraphView::ResetBasicInformFromBasicDC to initialize the 'GraphView' information.*

**Pins**
- `Exec` / `Then` — execution flow.
- `DCWrapper` — Class pin (not connectable), defaults to `DCWrapperForDefaultStruct`.
- `GraphView` — the target view.
- `DCStruct` — input array of structs.

### ValidateRankingConsistency / ValidateRankingConsistencyLight

Pure nodes (no execution pins).

- `GraphView` — the view to check.
- `IgnoredNodeIndices` — optional int array; nodes with these indexes are skipped.
- `Consistency` — bool output.

`ValidateRankingConsistency` prints detailed errors to the screen and the log. `ValidateRankingConsistencyLight` performs the same validation silently and is the better choice for a cheap runtime assertion.

---

## API Reference

### UGraphView

#### Properties

```cpp
// The meta-type actually stored inside 'RealNodes'. Set through the 'RealNodesType' pin of 'SpawnGraphView'.
UPROPERTY(BlueprintReadOnly, Category = "GraphWeaver|GraphView")
TObjectPtr<UClass> RealNodesType;

// External owner. Automatically set by the 'SpawnGraphView' node.
UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "GraphWeaver|GraphView")
UObject* Owner;

// The name of this view.
UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "GraphWeaver|GraphView")
FString GraphViewName;

// Internal binding id.
UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "GraphWeaver|GraphView")
FString ViewLinkName;

// Construction configuration ('NamingOfRules' + 'Precision').
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "GraphWeaver|GraphView")
FConstructConfig ConstructConfig;

// Family index. Only used when 'ConstructConfig.NamingOfRules == true'.
UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "GraphWeaver|GraphView")
TArray<FClanInfo_GraphWeaver> Clans;

// The actual graph data.
UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "GraphWeaver|GraphView")
TArray<TObjectPtr<UNodeInfoBase_GraphWeaver>> RealNodes;

// Nodes whose parents are not fully linked yet / whose brothers are not fully linked yet.
UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "GraphWeaver|GraphView")
TArray<int32> WillVerticalAwakeNode;
UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "GraphWeaver|GraphView")
TArray<int32> WillHorizontalAwakeNode;

// Result of the last construction attempt.
UPROPERTY(BlueprintReadOnly, Category = "GraphWeaver|GraphView")
TEnumAsByte<NAGraphConstructErrorCode::EErrorCodeForConstructView> ErrorCodeForConstructView;

// Duplicate-node strategy.
UPROPERTY(VisibleAnywhere, BlueprintReadWrite, Category = "GraphWeaver|GraphView")
TEnumAsByte<NAWayToDealSameGraphNode::EWayToDealSameGraphNode> WayToDealSameNode;

// SelfNames of the nodes removed through 'RemoveNodes'.
UPROPERTY(VisibleAnywhere, BlueprintReadWrite, Category = "GraphWeaver|GraphView")
TArray<FString> NodeRemoved;
```

#### Main methods

```cpp
// Pre-allocates the internal array to speed up construction.
// Automatically called by the 'SpawnGraphView' node.
UFUNCTION(BlueprintCallable, Category = "GraphWeaver|GraphView")
void AllocateGraphViewSize(int32 Size);

// Adds a new 'GraphNode' to the 'GraphView'. You should not call this manually;
// it is invoked automatically when 'AutoBuild' is enabled on a 'SpawnGraphNode'.
UFUNCTION(BlueprintCallable, Category = "GraphWeaver|GraphView")
bool AddNewNodeIntelligent(UGraphNode* NewNode);

// Re-adds a previously deleted node back into the 'GraphView'.
// Only works for nodes whose 'SelfName' is still listed in 'NodeRemoved'.
UFUNCTION(BlueprintCallable, Category = "GraphWeaver|GraphView")
bool ReAddNode(UGraphNode* Node);

// Sets the duplicate-node handling strategy.
UFUNCTION(BlueprintCallable, Category = "GraphWeaver|GraphView")
void SetWayToDealSameNode(TEnumAsByte<NAWayToDealSameGraphNode::EWayToDealSameGraphNode> Way);

// Obtains the basic data of the 'GraphView' for serialisation / deserialisation.
// If you also need to back up the per-node information, call 'GetDCStruct' as well.
UFUNCTION(BlueprintCallable, Category = "GraphWeaver|GraphView")
FDCBasicInfoForWholeView GetBasicDCForWholeView();

// Deserialises the basic data of the 'GraphView'.
// Restores 'Clans', 'WillVerticalAwakeNode', 'WillHorizontalAwakeNode' and 'NodeRemoved'.
UFUNCTION(BlueprintCallable, Category = "GraphWeaver|GraphView")
void ResetBasicInformFromBasicDC(UPARAM(ref) FDCBasicInfoForWholeView& BasicDC);

// Resets the entire 'GraphView' to its initial state (a single, activated 'Root' node).
UFUNCTION(BlueprintCallable, Category = "GraphWeaver|GraphView")
void ResetView();
```

#### Ranking validation

```cpp
// Checks whether the 'Ranking' of every element in 'RealNodes' is consistent within
// its family relationships. 'IgnoredNodeIndices' lets you skip specific node indexes.
UFUNCTION(BlueprintPure, Category = "GraphWeaver|GraphView", meta = (BlueprintInternalUseOnly = "true"))
static bool ValidateRankingConsistency_Inner(UGraphView* GraphView, UPARAM(ref) TArray<int32>& IgnoredNodeIndices);

// Same check, but without any logging. Prefer this one for runtime assertions.
UFUNCTION(BlueprintPure, Category = "GraphWeaver|GraphView", meta = (BlueprintInternalUseOnly = "true"))
static bool ValidateRankingConsistencyLight_Inner(UGraphView* GraphView, UPARAM(ref) TArray<int32>& IgnoredNodeIndices);
```

### UGraphNode

```cpp
// Automatically joins the node into the target 'GraphView'.
// Called for you when 'AutoBuild' is enabled on the 'SpawnGraphNode'.
UFUNCTION(BlueprintCallable, Category = "GraphWeaver|GraphNode")
bool ProcessInformAuto(UGraphView* InGraph);

// Retrieves the 'NodeInfo' that corresponds to this 'GraphNode'
// from the 'RealNodes' collection of the 'GraphView'.
UFUNCTION(BlueprintPure, Category = "GraphWeaver|GraphNode")
UNodeInfoBase_GraphWeaver* ObtainSelfNodeInfo();

// Gets all child NodeInfos of this node with 'Activated == true' and returns their
// indexes in 'RealNodes'. Does not include self.
// WARNING: do NOT use this if the parent chain contains a loop
// (A is B's parent, B is C's parent, C is A's parent) — it will overflow the stack.
UFUNCTION(BlueprintPure, Category = "GraphWeaver|GraphNode")
TArray<int32> ObtainAllActivatedChildNodeInfo();

// Gets all sibling NodeInfos with 'Activated == true'. Does not include self.
// Unlike the child version, this function tolerates loops in sibling relationships.
UFUNCTION(BlueprintPure, Category = "GraphWeaver|GraphNode")
TArray<int32> ObtainAllActivatedBroNodeInfo();

// Only retrieves nodes that have a *direct* sibling or parent-child relationship
// with this node. For example, if B is A's brother, C is A's child and D is B's child,
// this returns only B and C — D has no direct relationship with A.
UFUNCTION(BlueprintPure, Category = "GraphWeaver|GraphNode")
TArray<int32> ObtainDirectActivatedChildAndBroNodeInfo();

// Retrieves all child entries of this node, regardless of 'Activated'.
UFUNCTION(BlueprintPure, Category = "GraphWeaver|GraphNode")
TArray<int32> ObtainAllChildNodeInfo();

// Removes the node behind this 'GraphNode' from the 'GraphView'.
// If 'RemoveChild' is false only the node itself is removed, otherwise all associated
// child nodes are removed as well.
UFUNCTION(BlueprintCallable, Category = "GraphWeaver|GraphNode")
void RemoveSelfInfo(bool RemoveChild = true, bool ReorderRanking = false);
```

### UFunctionTools_GraphWeaver (category `GraphWeaver|FunctionTools`)

All of these are **static** and live on the `FunctionTools` node in Blueprint. They all take the `GraphView` explicitly, because the `SourceGraphNode` pointer of a node may be stale while the view itself is always valid.

```cpp
// Gets all child NodeInfos of the given NodeInfo with 'Activated == true', and returns
// their indexes in 'RealNodes'. Does not include self.
// WARNING: do NOT use this if the parent chain contains a loop — it will overflow the stack.
UFUNCTION(BlueprintPure, Category = "GraphWeaver|FunctionTools")
static TArray<int32> ObtainAllActivatedChildNodeInfo(UGraphView* SourceGraphView, UNodeInfoBase_GraphWeaver* NodeInfo);

// Gets all sibling NodeInfos with 'Activated == true'. Does not include self.
// Unlike 'ObtainAllActivatedChildNodeInfo', this function allows loops in sibling relationships.
UFUNCTION(BlueprintPure, Category = "GraphWeaver|FunctionTools")
static TArray<int32> ObtainAllActivatedBroNodeInfo(UGraphView* SourceGraphView, UNodeInfoBase_GraphWeaver* NodeInfo);

// Only retrieves nodes with a direct sibling or parent-child relationship to the given node.
UFUNCTION(BlueprintPure, Category = "GraphWeaver|FunctionTools")
static TArray<int32> ObtainDirectActivatedChildAndBroNodeInfo(UGraphView* SourceGraphView, UNodeInfoBase_GraphWeaver* NodeInfo);

// Retrieves all child entries of the given NodeInfo, regardless of 'Activated'.
UFUNCTION(BlueprintPure, Category = "GraphWeaver|FunctionTools")
static TArray<int32> ObtainAllChildNodeInfo(UGraphView* SourceGraphView, UNodeInfoBase_GraphWeaver* NodeInfo);

// Each NodeInfo stored in the GraphView has a 'Ranking' indicating its position within
// a certain object. After operations such as 'RemoveNodes', these values may change and
// need to be corrected. Each call may incur significant performance overhead, so avoid
// calling it frequently unless necessary.
UFUNCTION(BlueprintCallable, Category = "GraphWeaver|FunctionTools")
static void FixupRanking(UGraphView* DisorderedView);

// Removes the given node and clears it from 'RealNodes'. If 'RemoveChildren' is false,
// only the node itself is removed; otherwise all associated child nodes are removed too.
// The function handles the relationships between the nodes automatically.
// If 'ReorderRanking' is true it may incur significant performance overhead. If you need
// to delete several nodes in a row without immediately using the 'Family.Ranking' property,
// call 'FixupRanking' once after all deletions are complete.
// When 'RemoveChildren' is false, the Ranking values are force-corrected automatically.
UFUNCTION(BlueprintCallable, Category = "GraphWeaver|FunctionTools")
static void RemoveNodes(UGraphView* SourceGraphView, UNodeInfoBase_GraphWeaver* NodeInfo, bool RemoveChildren = true, bool ReorderRanking = false);

// Retrieves the GraphView and the index of the NodeInfo within that GraphView from a GraphNode.
UFUNCTION(BlueprintPure, Category = "GraphWeaver|FunctionTools")
static UGraphView* GetViewAndIndexFromNode(UGraphNode* Target, int32& Index);
```

---

## Advanced Usage

### Performance Optimization Tips

#### 1. Choose the Precision value wisely

**Principle:** the smaller the `Precision`, the larger each family becomes, and the larger the search scope inside that family.

```cpp
// Bad: no common prefix at all
A1, B2, C3, D4       // Precision = 1, one huge family -> slow lookups

// Good: group by function
Quest_Main_01, Quest_Main_02   // Precision = 11 ("Quest_Main_")
Quest_Side_01, Quest_Side_02   // Precision = 10 ("Quest_Side")
```

#### 2. Pre-allocate capacity

```蓝图
// When creating the SpawnGraphView, set 'AllocateSize'.
// If you expect to create 50 nodes, set AllocateSize = 50.
// This reserves the internal array up front and avoids repeated reallocations.
```

#### 3. Error handling strategy

```蓝图
// Development phase:  WayToDealSameNode = OnlyWarningSameNode
// Release phase:      WayToDealSameNode = NothingToDo   (best performance)
```

### Dynamic Graph Modification

#### Adding nodes at runtime

```蓝图
Event: Player completes quest
   └─ SpawnGraphNode (SelfName = "D1", ParentNames = ["C1"])
        └─ AutoBuild is enabled by default, so the node joins the graph automatically.
           (If you disabled AutoBuild, call ProcessInformAuto on the GraphNode yourself.)
```

#### Deleting nodes at runtime

```cpp
// Via FunctionTools:
static void RemoveNodes(UGraphView* SourceGraphView, UNodeInfoBase_GraphWeaver* NodeInfo, bool RemoveChildren = true, bool ReorderRanking = false);

// Via GraphNode:
void RemoveSelfInfo(bool RemoveChild = true, bool ReorderRanking = false);
```

> Remember that removed names are recorded in `NodeRemoved` and will not re-enter the graph automatically.

### Error Code Handling

**`EErrorCodeForConstructView`** (readable from `GraphView.ErrorCodeForConstructView`):

| Value | Meaning |
|-------|---------|
| `None` | No error |
| `NameSameAsRoot` | The node's `SelfName` is `"Root"` (or empty) — this is reserved for the built-in root node |
| `BroNameSameAsRoot` | A brother name is `"Root"` or an empty string — the root node can never be a sibling |

**Handling suggestions**

```蓝图
// Check 'GraphView.ErrorCodeForConstructView' after a construction.
// If it is not 'None', log the problem and stop further operations.
```

> These errors are also reported automatically: the plugin prints a red on-screen message and a `UE_LOG` error, so you normally only need to read the enum if you want to react programmatically.

---

## Example Projects

### Example 1: A simple dialogue system

**Goal:** a three-level dialogue tree.

**Steps:**
1. Create a `GraphView` (its `GraphViewName` is generated for you).
2. Add the root dialogue node:
   - `SelfName = "Start"`, `ParentNames = [""]`
3. Add the option nodes:
   - `SelfName = "Option_A"`, `ParentNames = ["Start"]`
   - `SelfName = "Option_B"`, `ParentNames = ["Start"]`
4. Add the result nodes:
   - `SelfName = "Result_A1"`, `ParentNames = ["Option_A"]`
   - `SelfName = "Result_A2"`, `ParentNames = ["Option_A"]`
   - `SelfName = "Result_B1"`, `ParentNames = ["Option_B"]`

**Blueprint query**

```蓝图
// Get all activated child nodes of the selected option
FunctionTools → ObtainAllActivatedChildNodeInfo (GraphView, Option_A's NodeInfo)
```

### Example 2: A skill tree with a custom node payload

1. Create a Blueprint class inheriting from `NodeInfoBase_GraphWeaver` and add your own fields (e.g. `Cost`, `Icon`).
2. On the `SpawnGraphView` node, set the **`RealNodesType`** pin to your class.
3. Build nodes as usual — every node in `RealNodes` will now be an instance of your class, so you can read the extra fields from `GraphNode → ObtainSelfNodeInfo`.

### Example 3: Saving and loading a player-specific tree

1. Build the tree at runtime with `SpawnGraphView` + `SpawnGraphNode`.
2. Save: `GetBasicDCForWholeView` → `BasicViewInfo`, and `GetDCStruct` → `DCStructArray`. Store both in your save slot.
3. Load: create a fresh `GraphView` with `SpawnGraphView`, then
   1. `ResetBasicInformFromBasicDC(BasicViewInfo)` **first**,
   2. `DCStructDeserialize(DCStructArray)` **second**.

---

## FAQ

### Q1: Why aren't my nodes connecting correctly?

**Possible causes:**
1. **Name typo** — the names in `ParentNames` must exactly match the target node's `SelfName`.
2. **Case sensitivity** — name matching is case-sensitive.
3. **Wrong construction config** — `Precision` / `NamingOfRules` on the `SpawnGraphView` must match the naming pattern of your nodes.
4. **`AutoBuild` is off** — if you unchecked `AutoBuild` in the Details panel of `SpawnGraphNode`, you must call `ProcessInformAuto` yourself.
5. **The parent arrives later** — if the parent node has not been created yet, the child is parked in `WillVerticalAwakeNode` and is connected automatically as soon as the parent appears. The order in which you execute the spawn nodes therefore matters for *when* the link appears, but not for whether it appears.

### Q2: Performance issues — lag with many nodes?

**Optimisation measures:**
1. **Enable `NamingOfRules`** (default `true`) so lookups use the prefix index instead of a linear scan.
2. **Set `Precision` appropriately** — a larger precision means smaller families and faster lookups.
3. **Pre-allocate capacity** — set `AllocateSize` on the `SpawnGraphView`.
4. **Batch your operations** — avoid adding nodes every frame.
5. **Use `NothingToDo` in release builds** — `OnlyWarningSameNode` adds screen messages and log output.

### Q3: Cross-Blueprint communication fails?

**Troubleshooting steps:**
1. Make sure the `GraphViewName` string in Blueprint A and Blueprint B is **identical**.
2. Make sure the `SpawnGraphView` in Blueprint A has actually run before the `SpawnGraphNode` in Blueprint B executes — the node binds to the view by its name at compile time, but the *runtime* view is resolved through the hidden `LinkName`.
3. Check that `AutoBuild` is enabled (or call `ProcessInformAuto` manually).

> If the `GraphViewName` on a `SpawnGraphNode` does not match any `SpawnGraphView`, the compiler reports: *"'SourceGraphView' cannot be null. Please specify a valid GraphView object."*

### Q4: Saving & loading exceptions

When loading, you **must** first call **`ResetBasicInformFromBasicDC`** to restore the basic information of the `GraphView`, and only then call **`DCStructDeserialize`**. This order is extremely important — please make sure you follow it.

`ResetBasicInformFromBasicDC` restores `Clans`, `WillVerticalAwakeNode`, `WillHorizontalAwakeNode` and `NodeRemoved`. The `DCStructDeserialize` node then recreates the node entries and restores each node's `Names`, `Family`, `Tags`, `IndexInRealNodes` and `Activated`.

### Q5: How do I customise `DCStruct`?

Create a struct of your own that inherits from **`FDCStruct_GraphWeaver`**, and add the extra fields you need. Then read the detailed reference in Q6/Q7.

### Q6: Why can't `GetDCStruct` return my custom `DCStruct`?

You need to create a class that inherits from **`UDCWrapper_GraphWeaver`** and override `virtual UScriptStruct* GetStructType()`. In addition you must write a **static** function named **`GetDCStruct_` + your wrapper class name**, and a static function named **`ResetPerNode_` + your wrapper class name**.

The plugin validates all of this at compile time and reports clear errors:
- *"The DCWrapper value cannot be empty"*
- *"The 'DCStruct' value specified by 'DCWrapper' is null. Please check the 'GetStructType' function corresponding to the 'DCWrapper'"*
- *"I cannot find the corresponding function 'GetDCStruct_'+DCWrapper class name in 'DCWrapper'"*
- *"The function 'GetDCStruct' is missing a parameter that is expected to inherit from UGraphView"*
- *"The function 'GetDCStruct' does not have the 'static' tag"*

> ⚠️ If the three functions above are missing, you are very likely to hit a crash when launching the editor. Implement all three.

Reference implementation:

```cpp
USTRUCT(BlueprintType, DisplayName = "DCStruct")
struct GRAPHWEAVERPLUGIN_API FDCStruct_GraphWeaver
{
	GENERATED_BODY()

	UPROPERTY(BlueprintReadOnly, Category = "GraphWeaver|Save")
	FNamesInputNodeMirror Names;

	UPROPERTY(BlueprintReadOnly, Category = "GraphWeaver|DataCarrier")
	FNodeKinInfoPtr_GraphWeaver Family;

	UPROPERTY(BlueprintReadWrite, Category = "GraphWeaver|DataCarrier")
	FGameplayTagContainer Tags;

	UPROPERTY(BlueprintReadOnly, Category = "GraphWeaver|DataCarrier")
	int32 IndexInRealNodes;

	UPROPERTY(BlueprintReadWrite, Category = "GraphWeaver|DataCarrier")
	bool Activated;

	FDCStruct_GraphWeaver()
	{
		IndexInRealNodes = -1;
		Activated = false;
	}
	FDCStruct_GraphWeaver(TObjectPtr<UNodeInfoBase_GraphWeaver> NodeInfo)
	{
		Names = NodeInfo->NamesInputNodeMirror;
		Family = NodeInfo->Family;
		Tags = NodeInfo->Tags;
		IndexInRealNodes = NodeInfo->IndexInRealNodes;
		Activated = NodeInfo->Activated;
	}
	virtual ~FDCStruct_GraphWeaver(){}

	virtual void ResetNodeInfo(TObjectPtr<UNodeInfoBase_GraphWeaver> NodeInfo)
	{
		NodeInfo->NamesInputNodeMirror = Names;
		NodeInfo->Family = Family;
		NodeInfo->Tags = Tags;
		NodeInfo->IndexInRealNodes = IndexInRealNodes;
		NodeInfo->Activated = Activated;
	}
};

UCLASS(BlueprintType, DisplayName = "DCWrapperForDefaultStruct")
class GRAPHWEAVERPLUGIN_API UDCWrapperForDefaultStruct_GraphWeaver : public UDCWrapper_GraphWeaver
{
	GENERATED_BODY()
public:
	UDCWrapperForDefaultStruct_GraphWeaver(){}
	virtual UScriptStruct* GetStructType() override
	{
		return FDCStruct_GraphWeaver::StaticStruct();
	}
	virtual ~UDCWrapperForDefaultStruct_GraphWeaver() override {}

	// Must be declared static so that UK2Node_CallFunction can invoke it.
	UFUNCTION(BlueprintCallable, Category = "GraphWeaver|Save", meta = (BlueprintInternalUseOnly = "true"))
	static TArray<FDCStruct_GraphWeaver> GetDCStruct_UDCWrapperForDefaultStruct_GraphWeaver(UGraphView* GraphView)
	{
		int32 ConstructNum = GraphView->RealNodes.Num();
		TArray<FDCStruct_GraphWeaver> rr;
		rr.Reserve(ConstructNum); // Reserve does not invoke constructors or modify Num
		for (int i = 0; i < ConstructNum; i++)
			rr.Emplace(GraphView->RealNodes[i]);
		return rr;
	}

	UFUNCTION(BlueprintCallable, Category = "GraphWeaver|Save", meta = (BlueprintInternalUseOnly = "true"))
	static void ResetPerNode_UDCWrapperForDefaultStruct_GraphWeaver(UGraphView* GraphView, UPARAM(ref)TArray<FDCStruct_GraphWeaver>& DCArray)
	{
		// Index 0 is the built-in 'Root' node, so we only create the remaining ones.
		for (int i = 1; i < DCArray.Num(); i++)
			GraphView->AddNodeInfo();

		for (int32 i = 0; i < DCArray.Num(); i++)
			DCArray[i].ResetNodeInfo(GraphView->RealNodes[i]);
	}
};
```

You can also use the source code in **Engine → Plugins → Marketplace → GraphWeaver → Source → GraphWeaverPlugin → Public → GraphView.h**, **lines 390 – 493**, as a reference when writing your own implementation.

### Q7: Why can't `DCStructDeserialize` accept my custom `DCStruct` array?

You need to define a function in your wrapper class named **`ResetPerNode_` + your wrapper class name**. It must be `static`, take a `UGraphView`-derived parameter and an array of structs that inherits from `FDCStruct_GraphWeaver`, and the array parameter must be passed by reference (`UPARAM(ref)` or `const`) — the plugin checks this and reports:

- *"Function 'ResetPerNode_XXX' is missing a required parameter. Expected either a UGraphView-derived UObject pointer, or a TArray of structs derived from FDCStruct_GraphWeaver."*
- *"Parameter 'DCArray' of function 'ResetPerNode_XXX' is missing the 'const' or 'UPARAM(ref)' specifier."*

### Q8: Can I use `Ctrl+Z` / `Ctrl+Y` on GraphWeaver nodes?

**Yes.** Undo and redo are fully supported in this version — for node creation, node deletion, pin edits and copy/paste. See [Undo & Redo](#undo--redo) for the details.

> Older documentation and older plugin versions stated that undo / redo was forbidden on these nodes. That restriction no longer applies.

---

## Performance Optimization Guide

### How the plugin actually performs

| Setting / Operation | Effect |
|---------------------|--------|
| `NamingOfRules = true` (default) | Node lookup uses the **prefix family index** (`Clans`). Searching a parent or brother scans only the nodes of the matching family. |
| `NamingOfRules = false` | Node lookup performs a **linear scan** over all recorded nodes. Slower, but uses less memory (no `Clans` array). |
| `Precision` | The smaller the family, the shorter the scan. A `Precision` that matches your actual naming scheme is the single biggest optimisation. |
| `AllocateSize` | Reserves the `RealNodes` array up front (`RealNodes.Reserve(Size + 1)`), avoiding repeated reallocations while the graph is built. |
| `WayToDealSameNode = NothingToDo` | Avoids on-screen messages and log output for every duplicate check. |
| `FixupRanking` | Recomputes every `Ranking` value in the graph. It is a full-graph operation — call it **once** after a batch of deletions, not after every deletion. |
| `RemoveNodes(..., ReorderRanking = false)` | Skips the ranking rebuild entirely; you take responsibility for calling `FixupRanking` later. |
| `ObtainAllActivatedChildNodeInfo` | Uses a stack-allocated visited-hash, so it is safe to call frequently — but it walks the **whole subtree**. Use `ObtainDirectActivatedChildAndBroNodeInfo` when you only need one level. |

### Best Practices Checklist

- [ ] When node count > 100, keep `NamingOfRules` enabled.
- [ ] When node count > 50, set `AllocateSize`.
- [ ] Use `NothingToDo` for `WayToDealSameNode` in a production build.
- [ ] Never call `AddNewNodeIntelligent` from `Tick` — batch your insertions.
- [ ] Never declare a brother relationship in both directions.
- [ ] Never reuse a `SelfName` that is still listed in `NodeRemoved` without calling `ReAddNode`.
- [ ] Keep mobile projects at a moderate node count (a few hundred at most) and prefer `ObtainDirectActivatedChildAndBroNodeInfo` over full-subtree queries.

### Memory Management

- **Automatic GC handling:** `GraphNode` objects are owned by the external holder (the Blueprint's `self` object), so they are garbage-collected together with their owner. The `GraphView` lifecycle follows the same owner. The mirrored `NodeInfo` objects are owned by the `GraphView` itself.
- The `Clans` array only exists when `NamingOfRules` is enabled — this is where the "reduce memory usage" trade-off comes from.

---

**Thanks for using GraphWeaver!** 🎉

If this plugin has helped you, please give the repository a ⭐Star!

---

**Disclaimer:** This wiki was written against the plugin source code for UE 5.3 – 5.9. Please adjust it according to the final plugin version you actually use.

Unreal® Engine and its logo are trademarks of Epic Games, Inc.
Screenshots in this wiki are edited to remove trademarked elements and are provided for educational purposes only.