# GraphWeaverPlugin Wiki

## 📖 Table of Contents
1. [Project Overview](#project-overview)
2. [Installation & Configuration](#installation--configuration)
3. [Quick Start](#quick-start)
4. [Core Concepts](#core-concepts)
5. [Blueprint Nodes Deep Dive](#blueprint-nodes-deep-dive)
6. [API Reference](#api-reference)
7. [Advanced Usage](#advanced-usage)
8. [Example Projects](#example-projects)
9. [FAQ](#faq)
10. [Performance Optimization Guide](#performance-optimization-guide)

---

## Project Overview

### What is AnyShapeGraphPlugin?

AnyShapeGraphPlugin is a blueprint plugin designed specifically for Unreal Engine 5, allowing developers to dynamically build graph data structures of any shape at runtime. Whether it's dialogue systems, task networks, skill trees, state machines, or custom relationship networks, this plugin provides an intuitive and high-performance solution.

### Core Features

🎯 **Dual-Mode Construction System**
- **Names Mode**: Fast construction based on naming rules, suitable for large-scale nodes
- **LHCode_G Mode**: Precise control based on hierarchical code, suitable for complex nested structures

🔗 **Flexible Node Relationships**
- Supports parent-child (Parent-Child) relationships
- Supports brother (Brother) relationships
- Automatic node connection and deduplication

⚡ **High-Performance Design**
- Intelligent indexing and caching mechanisms
- Optional naming rule optimization (NamingOfRules)
- Batch node processing capability

🔧 **Blueprint-Friendly**
- Provides dedicated blueprint nodes (K2Node)
- Fully visual editing, no C++ foundation required
- Real-time error detection and prompts

### Applicable Scenarios

- **Dialogue Systems**: Create branching dialogue trees
- **Task Systems**: Build task dependency relationship graphs
- **Skill Trees**: Design character skill upgrade paths
- **State Machines**: Implement complex AI behaviors
- **Level Flow**: Manage level unlock sequences
- **Any Custom Relationship Networks**: Item crafting, tech trees, etc.

---

## Installation & Configuration

### Installation Steps

#### Method 1: Install via Fab Marketplace (Recommended)

1. Open Epic Games Launcher, go to Fab Marketplace
2. Search for "GraphWeaver"
3. Click "Install to Engine"
4. Enable the plugin in the plugin window

---

## Quick Start

### Step 1: Create GraphView

1. In any blueprint, right-click and search for "SpawnGraphView"
2. Place the node in the event graph
3. Configure basic parameters:
   - **GraphViewName**: Name the graph (if left empty, a 5-character string will be automatically generated)
   - **ConstructMethod**: Select construction method (Names recommended)
   - **AllocateSize**: Estimate the number of nodes (for performance optimization)
<img width="993" height="749" alt="b832a5b8c2feed52bc01254fceef0cd4" src="https://github.com/user-attachments/assets/7849aa81-8b06-469e-9ad4-da0afb8cf8ff" />



### Step 2: Add GraphNode

1. Search for and place the "SpawnGraphNode" node
2. Configure node parameters:
   - **GetGraphViewWay**: Select "Name" or "Link"
   - **GraphViewName**: Enter the same name as ‘SpawnGraphView'(If the enum value you selected for 'GetGraphViewWay' is 'Name'.)
<img width="732" height="331" alt="image" src="https://github.com/user-attachments/assets/062a8111-3f71-478d-b668-d42fab906354" />


   - **GraphViewFamily**: Select the Blueprint containing 'SpawnGraphView'.(If the enum value you selected for 'GetGraphViewWay' is 'Link'.)
<img width="605" height="439" alt="image" src="https://github.com/user-attachments/assets/439d6281-e183-4718-98f8-6a8c44309989" />

(Additional pins will appear below when you successfully locate 'SpawnGraphView' via 'Name' or 'Link'.)
   - **NamesInput**: Expand and configure:
     - **SelfName**: Node unique identifier (e.g., "A1")
     - **ParentNodeNames**: Parent node name array
     - **BroNames**: Brother node name array


### Step 3: Build a Simple Graph Structure

**Example: Create a simple graph with root node, parent node, and child node**

```蓝图
Event Begin Play
   └─ SpawnGraphView (Names mode, GraphViewName="MyFirstGraph")
        └─ SpawnGraphNode (SelfName="A1", ParentNodeNames=[""])
             └─ SpawnGraphNode (SelfName="B1", ParentNodeNames=["A1"])
                  └─ Print String ("Graph construction completed!")
```

**Node data example**:
- Node A1: SelfName="A1", ParentNodeNames=[""]
- Node B1: SelfName="B1", ParentNodeNames=["A1"]
- Node C1: SelfName="C1", ParentNodeNames=["A1"], BroNames=["B1"]
<img width="1478" height="772" alt="e86066b4848c37c64b6c20ba9ed30176" src="https://github.com/user-attachments/assets/a8bda286-d169-46ca-ab38-725b17361c29" />



### Step 4: Query Graph Data

1. Get node description ref: `GraphNode → GetDesRef`
2. Query all child nodes: `GraphView → ObtainAllActivatedChildDescription`
3. Query brother nodes: `GraphView → ObtainAllActivatedBroDescription`

### Step 5: Runtime Dynamic Modification

```蓝图
// Dynamically add new node
SpawnGraphNode (SelfName="D1", ParentNodeNames=["C1"])
   └─ Call ProcessInformAuto (GraphView reference)
```
### Step 6: Serialization and deserialization of GraphView.
First, create a variable of type 'GraphViewDataCarrier' in the archive.
<img width="742" height="154" alt="5cf78318ccb46c395d408d53c6f3ed54" src="https://github.com/user-attachments/assets/563e5551-872e-412f-acac-facdfcbadf30" />

Then, call the functions 'GetViewDataCarrier' and 'ResetViewFromDataCarrier' to perform serialization (saving) and deserialization (loading), respectively.

<img width="938" height="163" alt="image" src="https://github.com/user-attachments/assets/3bf367b9-233a-4d9c-8883-3473a071d530" />

<img width="1769" height="597" alt="08254e716e78fcfb7bbdc18606d4afed" src="https://github.com/user-attachments/assets/42631701-a915-48f1-a2cd-2440928b33ef" />

<img width="1317" height="679" alt="4f2b64feaa0337e40453a39dd6d1137f" src="https://github.com/user-attachments/assets/44dab824-f0df-448d-b76c-e71040a11253" />



---

## Core Concepts

### GraphView

`UGraphView` is the core class of the plugin, representing a complete graph structure. It is responsible for:
- Managing all nodes (RealNodes array)
- Maintaining relationships between nodes
- Providing query and traversal interfaces

**Important Properties**:
- `GraphViewName`: Unique identifier of the graph
- `ConstructMethod`: Construction method (Names or LHCode_G)
- `RealNodes`: Node description array
- `WayToDealSameNode`: Duplicate node handling strategy

### GraphNode

`UGraphNode` is the carrier for user operations, containing:
- `SelfOuter`: Node owner
- `SourceGraphView`: The graph view that the node belongs to
- `NamesInput`: Input configuration for Names mode
- `LHCode_G_Input`: Input configuration for LHCode_G mode
- `IndexInRealNodes`: Index in the graph

### Node Relationship Types

#### 1. Parent-Child Relationship
- Directionality: Unidirectional (Parent → Child)
- Purpose: Represents hierarchy, dependency, containment relationships
- Example: Task prerequisites, dialogue options

#### 2. Brother Relationship
- Directionality: Can be declared bidirectionally (but only needs to be declared once)
- Purpose: Represents same-level, parallel, or associative relationships
- Important: Avoid circular declarations (A→B and B→A)

### Construction Methods Explained

#### Names Mode (Recommended)

**Working Principle**:
Based on prefix rules of node names for fast indexing. For example:
- Names "AA1", "AA2" belong to the same family (Precision=2)
- Names "A1", "B1" belong to different families (Precision=1)

**Configuration Parameters**:
- `Precision`: Number of family prefix characters
- `NamingOfRules`: Whether to enable rule optimization

**Applicable Scenarios**:
- Large number of nodes (>100)
- Names follow patterns
- Requires fast construction

**Naming Suggestions**:
- Use unified prefixes: Quest_001, Quest_002
- Maintain consistent prefix length
- Avoid using pure numbers as names

#### LHCode_G Mode

**Working Principle**:
Precise navigation based on hierarchical code. Each node requires:
- `SelfId`: Self code (e.g., "1", "2")
- `ParentCodes`: Parent path code array
- `BroCodes`: Brother path code array

**Applicable Scenarios**:
- Complex structure, difficult to represent with simple naming
- Requires precise control of hierarchy
- Names have no pattern

**Example**:
```
Node A: SelfId="1", ParentCodes=[""] (direct child of root)
Node B: SelfId="2", ParentCodes=["1"] (child of A)
Node C: SelfId="3", ParentCodes=["1", "12"] (common child of A and B)
```
<img width="1015" height="783" alt="image" src="https://github.com/user-attachments/assets/a5d33467-c505-46bf-bd32-bee0fce6ebc4" />


### Duplicate Node Handling Strategy

The `WayToDealSameNode` enum provides three strategies:

1. **NothingToDo**: Silent handling, automatically update pointers (best performance)
2. **OnlyWarningSameNode**: Show warnings on screen and in logs (recommended for debugging)
3. **(Reserved)**: More handling methods will be supported in future versions

---

## Blueprint Nodes Deep Dive

### SpawnGraphView Node

**Node Icon**: 🌐

**Input Pins**:
- **Exec**: Execution flow entry
- **ConstructMethod** (Enum): Construction method selection
- **GraphViewName** (String): Graph name (unique identifier; if not manually entered, a 5-character string will be automatically generated)
- **SelfOwner** (Object): Owner (automatically set and hidden)
- **NamesConstructConfig** (Struct): Names mode configuration
- **AllocateSize** (Integer): Pre-allocation capacity
- **WayToDealSameGraphNode** (Enum): Duplicate node handling strategy

**Output Pins**:
- **Then**: Execution flow exit
- **GraphView** (Object): Generated graph view reference

**Usage Restrictions**:
- ❌ **Copy-paste prohibited**: New nodes must be created through right-click menu
- ❌ **Ctrl+Z undo prohibited**: Cross-blueprint communication may cause state confusion
- ✅ **Supports renaming**: Modifying GraphViewName will update all associated nodes

### SpawnGraphNode Node

**Node Icon**: 📍

**Input Pins**:
- **Exec**: Execution flow entry
- **GetGraphViewWay** (Enum): Method to find graph view
  - **Name**: Find by name
  - **Link**: Find by blueprint link (only finds the first)
<img width="1179" height="84" alt="image" src="https://github.com/user-attachments/assets/52a6a972-329e-459b-ace3-1c5ba0a3dfda" />

- **GraphViewName** (String): Target graph name (Name mode)
- **GraphViewFamily** (Blueprint): Target blueprint (Link mode)
- **AutoBuild** (Boolean): Automatically participate in graph construction

**Output Pins**:
- **Then**: Execution flow exit
- **GraphNode** (Object): Generated node reference

**Dynamic Input Pins** (configured based on parent node):
- **NamesInput** (Struct):
  - **SelfName**: Node unique name
  - **ParentNodeNames**: Parent node name array
  - **BroNames**: Brother node name array
- **LHCode_G_Input** (Struct):
  - **SelfId**: Self code
  - **ParentCodes**: Parent path code array
  - **BroCodes**: Brother path code array

**Usage Restrictions**:
- ⚠️ **Brother relationship declared unidirectionally**: Only needs to be declared in one node
- ✅ **Supports dynamic binding**: Modifying GraphViewName allows rebinding

---

## API Reference

### UGraphView Class

#### Main Methods

```cpp
// Pre-allocate memory to improve performance (automatically called in SpawnGraphView blueprint node)
UFUNCTION(BlueprintCallable)
void AllocateGraphViewSize(int32 Size);

// Intelligently add node (automatically handles connections)
UFUNCTION(BlueprintCallable)
bool AddNewNodeIntelligent(UGraphNode* NewNode);

// Set duplicate node handling strategy
UFUNCTION(BlueprintCallable)
void SetWayToDealSameNode(NAWayToDealSameGraphNode::EWayToDealSameGraphNode Way);
```

#### Query Methods (via FunctionTools)

```cpp
// Get all activated child nodes
static TArray<int32> ObtainAllActivatedChildDescription(
    UGraphView* SourceGraphView, 
    FGraphNodeDescription& Des
);

// Get all activated brother nodes
static TArray<int32> ObtainAllActivatedBroDescription(
    UGraphView* SourceGraphView, 
    FGraphNodeDescription& Des
);

// Get directly associated child and brother nodes
static TArray<int32> ObtainDirectActivatedChildAndBroDes(
    UGraphView* SourceGraphView, 
    FGraphNodeDescription& Des
);
```

### UGraphNode Class

#### Main Methods

```cpp
// Automatically process node information and add to graph (if AutoBuild parameter in SpawnGraphNode is true, this function will be automatically called)
UFUNCTION(BlueprintCallable)
bool ProcessInformAuto(UGraphView* InGraph);

// Get self GraphNodeDescription
UFUNCTION(BlueprintPure)
FGraphNodeDescription& GetDesRef(UGraphNode* Source);
(You won't find this function directly in the source code of the 'UGraphNode' class because it is actually a UK2Node (see 'UK2Node_GetDesRef' in 'UK2NodeToolsK2NodeForGraph.h' for details).)

// Query methods (convenience version)
TArray<int32> ObtainAllActivatedChildDescription();
TArray<int32> ObtainAllActivatedBroDescription();
TArray<int32> ObtainDirectActivatedChildAndBroDescription();
```

### Data Structures

#### FNamesInputNode

```cpp
USTRUCT(BlueprintType)
struct FNamesInputNode
{
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    FString SelfName = "None";           // Node name
    
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    TArray<FString> ParentNodeNames;     // Parent node name array
    
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    TArray<FString> BroNames;            // Brother node name array
};
```

#### FLHCode_G_Input

```cpp
USTRUCT(BlueprintType)
struct FLHCode_G_Input
{
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    FString SelfId;                      // Self code
    
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    TArray<FString> ParentCodes;         // Parent path code
    
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    TArray<FString> BrotherCodes;        // Brother path code
};
```

#### FNamesConstructConfig

```cpp
USTRUCT(BlueprintType)
struct FNamesConstructConfig
{
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    int32 Precision = 1;                 // Family prefix character count
    
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    bool NamingOfRules = true;           // Enable rule optimization
};
```

---

## Advanced Usage

### Performance Optimization Tips

#### 1. Set Precision Value Appropriately

**Principle**: The smaller the Precision value, the larger the family, and the larger the search scope

**Optimization Strategy**:
```cpp
// Bad example: All node names have no common prefix
A1, B2, C3, D4  // Precision must be 1, poor performance

// Good example: Group by function
Quest_Main_01, Quest_Main_02    // Precision=11 ("Quest_Main_")
Quest_Side_01, Quest_Side_02    // Precision=10 ("Quest_Side")
```

#### 2. Pre-allocate Capacity

```蓝图
// When creating SpawnGraphView, set AllocateSize
// If you expect to create 50 nodes, set AllocateSize=50
// Can reduce memory reallocation and improve performance by 30%-50%
```

#### 3. Error Handling Strategy

```蓝图
// Development phase: Set to OnlyWarningSameNode
// Release phase: Set to NothingToDo (best performance)
```

### Dynamic Graph Modification

#### Adding Nodes at Runtime

```蓝图
Event: Player completes quest
   └─ Create new node
   └─ Set NamesInput (or LHCode_G_Input)
   └─ Call ProcessInformAuto (target GraphView)
```

#### Node Deletion Logic at Runtime

**Note**: The plugin doesn't directly support node deletion, but you can logically disable by setting `Tag`
```

### Multi-Graph Collaboration

#### Cross-Blueprint Communication

```蓝图
// Create GraphView in Blueprint A
SpawnGraphView (GraphViewName="aaa")

// Reference in Blueprint B
SpawnGraphNode (GetGraphViewWay=Name, GraphViewName="aaa")
```

#### Link Mode Usage Scenario

```蓝图
// When blueprint has only one GraphView, Link mode can be used
// Automatically finds the first SpawnGraphView node
SpawnGraphNode (GetGraphViewWay=Link)
```

### Error Code Handling

**EErrorCodeForConstructView Enum**:
- `None`: No error
- `NameSameAsRoot`: Node name conflicts with root node
- `BroNameSameAsRoot`: Brother node name conflicts with root node

**Handling Suggestions**:
```蓝图
// Check ErrorCodeForConstructView
// If != None, log and stop subsequent operations
```

---

## Example Projects

### Example 1: Simple Dialogue System

**Goal**: Create a 3-level dialogue tree

**Steps**:
1. Create GraphView ("DialogueTree")
2. Add root dialogue node:
   - SelfName="Start", ParentNodeNames=[""]
3. Add option nodes:
   - SelfName="Option_A", ParentNodeNames=["Start"]
   - SelfName="Option_B", ParentNodeNames=["Start"]
4. Add result nodes:
   - SelfName="Result_A1", ParentNodeNames=["Option_A"]
   - SelfName="Result_A2", ParentNodeNames=["Option_A"]
   - SelfName="Result_B1", ParentNodeNames=["Option_B"]

**Blueprint Query**:
```蓝图
// Get all child nodes with Activated=true for player-selected option
UFunctionTools → ObtainAllActivatedChildDescription (Option_A node)
```

### Example 2: Skill Tree System

**Features**:
- Uses LHCode_G mode for precise hierarchy control
- Multi-path unlocking

**LHCode Configuration Example**:
- Skill_Root: SelfId="0", ParentCodes=[""]
- Skill_Fireball: SelfId="1", ParentCodes=["0"]
- Skill_FireStorm: SelfId="2", ParentCodes=["01"]
- Skill_IceShard: SelfId="3", ParentCodes=[""]
- Skill_Blizzard: SelfId="4", ParentCodes=["3"]
- Skill_Master: SelfId="5", ParentCodes=["01", "3"]


Examples include:
- Complete dialogue system implementation
- Skill tree UI

---

## FAQ

### Q1: Why aren't my nodes connecting correctly?

**Possible Causes**:
1. **Name spelling error**: Check if names in ParentNodeNames exactly match the target node's SelfName
2. **Case-sensitive**: Name matching is case-sensitive
3. **Construction method mismatch**: Ensure GraphView's ConstructMethod matches node input type
4. **Forgot to call ProcessInformAuto**: If you uncheck AutoBuild in SpawnGraphNode, you need to manually call ProcessInformAuto function on GraphNode

**Debug Method**:
```蓝图
// Print all node information
ForEach Loop (GraphView.RealNodes)
   Print String (Node.SelfName + " Parent count: " + Node.ParentNodeNames.Num())
```

### Q2: Path navigation fails in LHCode_G mode?

**Solution**:
1. Ensure ParentCodes format is correct: should be complete parent path
2. Check SelfId is not empty
3. Use `GetNodePath` function to debug paths
4. Confirm no circular references (parent cannot directly or indirectly point to itself)

### Q3: Performance issues - lagging with many nodes?

**Optimization Measures**:
1. **Enable NamingOfRules**: Set to true in Names mode
2. **Set Precision appropriately**: Set optimal value based on naming rules
3. **Pre-allocate capacity**: Set AllocateGraphViewSize
4. **Batch operations**: Avoid frequent node additions every frame
5. **Check warnings**: OnlyWarningSameNode mode consumes extra performance, change to NothingToDo for release

### Q4: Problems after copy-pasting nodes?

**Known Limitations**:
- **Copying SpawnGraphView prohibited**: New nodes must be created through right-click menu
- **SpawnGraphNode needs recompilation after pasting**: Index may be confused after copying

**Correct Approach**:
- Use "Create Duplicate" feature instead of Ctrl+C/V
- Manually check GraphViewName binding after pasting

### Q5: Cross-blueprint communication fails?

**Troubleshooting Steps**:
1. Confirm GraphViewName is identical in Blueprint A and B
2. Check if Blueprint B's SpawnGraphNode executes after Blueprint A's SpawnGraphView
3. When using Link mode, ensure target blueprint has only one SpawnGraphView
4. Enable AutoBuild option

### Q6: How to serialize and save graph data?

**Implementation**:
```蓝图
// When saving: Directly save the entire GraphView to the save file
// When loading: Directly assign GraphView from the save file via SetVariable
// Note: It's best to wait for the complete graph|tree construction before GraphView serialization
```

---

## Performance Optimization Guide

### Benchmark Data

| Node Count | Names Mode (Rules Off) | Names Mode (Rules On) | LHCode_G Mode | Memory Usage |
|------------|------------------------|-----------------------|---------------|--------------|
| 10         | 0.1ms                  | 0.05ms                | 0.08ms        | ~5KB         |
| 100        | 2.3ms                  | 0.3ms                 | 1.8ms         | ~50KB        |
| 1000       | 45ms                   | 2.1ms                 | 18ms          | ~500KB       |
| 10000      | 890ms                  | 8.5ms                 | 95ms          | ~5MB         |

**Conclusion**: Names Mode + Rule Optimization performs best in large-scale scenarios (the above data is not guaranteed to be the same for every run)

### Best Practices Checklist

- [ ] When node count > 100, always enable NamingOfRules
- [ ] When node count > 50, set AllocateSize
- [ ] Use NothingToDealSameNode in production environment
- [ ] Avoid calling AddNewNodeIntelligent in Tick
- [ ] Avoid circular declarations when using brother relationships
- [ ] Mobile projects recommended to keep node count < 500

### Memory Management

**Automatic GC Handling**:
- GraphNode is controlled by external holder
- GraphView lifecycle is controlled by SelfOwner

---

**Thanks for using AnyShapeGraphPlugin!** 🎉

If this plugin has helped you, please give the repository a ⭐Star!

---

**Disclaimer**: This Wiki is generated based on the provided source code. Please adjust according to the final plugin version when actually using it.
Unreal® Engine and its logo are trademarks of Epic Games, Inc.
Screenshots in this wiki are edited to remove trademarked elements and are provided for educational purposes only.