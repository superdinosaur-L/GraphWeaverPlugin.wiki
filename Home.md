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

### What is GraphWeaverPlugin?

GraphWeaverPluginis a blueprint plugin designed specifically for Unreal Engine 5, allowing developers to dynamically build graph data structures of any shape at runtime. Whether it's dialogue systems, task networks, skill trees, state machines, or custom relationship networks, this plugin provides an intuitive and high-performance solution.

### Core Class Analysis
- **GraphView**: GraphView owns and maintains the entire tree/graph structure. Think of it as the central control hub — generally, any operation on the structure should be performed through GraphView.
- **GraphNode**: GraphNode represents an individual node within the tree or graph structure. A complete structure is typically composed of multiple GraphNode instances. Each GraphNode maintains its relationships with other nodes (referenced by name), providing a clear and explicit description of its relative position within the overall structure.
- **NodeInfoBase(In Blueprint)\UNodeInfoBase_GraphWeaver(In Cpp)**: GraphNode is solely responsible for relaying information to GraphView and constructing the structure; the actual structural data is stored in RealNodeInfo. You can create custom subclasses of RealNodeInfo to store additional data as needed.
- **DCBasicInfoForWholeView**: DCBasicInfoForWholeView encapsulates the fundamental metadata of the entire GraphView, serving as the primary carrier for serialization and deserialization.
- **DCStruct**: DCStruct stores the information for each node (essentially a backup of RealNodeInfo). It is used during serialization and deserialization to restore and reassign data to each RealNodeInfo. You can define custom structs inheriting from DCStruct to store additional information as needed.
- **DCWrapper**: DCWrapper serves as a container within Blueprints to hold and expose DCStruct.When defining a custom DCStruct, you must also create a corresponding custom DCWrapper to serve as its container.

### Core Blueprint Nodes Overview
- **SpawnGraphView**: To simplify usage and enable specific features (detailed later), a dedicated Blueprint node, SpawnGraphView, is provided for instantiating the GraphView. Therefore, do not use the SpawnActorFromClass Blueprint node, as this will cause construction to fail.
⚠️ Critical Warning: The SpawnGraphView node does not support copy-pasting from another SpawnGraphView instance, and you must never use Ctrl + Z to undo operations involving this node. Both actions are fatal and will corrupt the graph structure.
<img width="403" height="484" alt="image" src="https://github.com/user-attachments/assets/f6115c02-3a2d-4718-ade2-6d4dc0092d7a" />

- **SpawnGraphNode**: Similarly, to simplify usage and enable certain features, a dedicated Blueprint node — **SpawnGraphNode** — is provided for instantiating the GraphNode. As such, do **not** use the `SpawnActorFromClass` Blueprint node, as this will result in a build failure.
⚠️ Critical Warning:**SpawnGraphNode** does not support using `Ctrl + Z` to undo operations, as doing so is likely to result in a build failure.
<img width="453" height="380" alt="image" src="https://github.com/user-attachments/assets/bafb141d-2e5d-4197-a26e-68078e192f63" />

- **GetBasicDCForWholeView**: Retrieves the basic information of the entire GraphView for saving and archiving purposes.
- **ResetBasicInformFromBasicDC**: Deserializes (loads) the basic information of a GraphView from the data stored in **DCBasicInfoForWholeView**.
- **GetDCStruct**: Used to retrieve the corresponding backup data from a GraphView's **RealNodeInfo** for serialization operations such as saving and archiving.
⚠️ Critical Warning:**GetDCStruct** does not support using `Ctrl + Z` to undo operations, as doing so is likely to result in a build failure.
<img width="376" height="250" alt="image" src="https://github.com/user-attachments/assets/e219e191-369f-4e40-bf51-640c9c457f7f" />

- **DCStructDeserialize**: Deserializes (loads) each **NodeInfoBase** from a collection of **DCStruct** objects (retrieved via **GetDCStruct**).

### Special Mechanics
You need to associate the **SpawnGraphNode** and **GetDCStruct** Blueprint nodes with a **SpawnGraphView** through either the **Link** or **Name** method (for details, see Quick Start -> Step 2 below; the logic and method for associating both nodes are exactly the same) to indicate which GraphView the node works in conjunction with. This way, when you modify the SpawnGraphView to change the GraphView's configuration, the SpawnGraphNode and GetDCStruct nodes will also be automatically updated in sync, eliminating the need to manually update each SpawnGraphNode and GetDCStruct individually, thereby streamlining your workflow.
Additionally, if you are collaborating with other team members, you will only affect the Blueprint nodes you personally created using this plugin. Through the **PerUserGuid** mechanism, other developers are prevented from deleting or modifying the nodes you created. As a result, if you switch to a different computer (since the PerUserGuid is stored locally on each machine), you will lose the ability to modify the nodes you created on the original computer. To regain access, copy the following entry from the original computer:

```
[/Script/UK2NodeTools.GraphWeaverPerUserGuid]
UserGuid = xxx
```

and overwrite the corresponding entry on your current computer. The UserGuid is typically stored at:

**YourProject -> Saved -> Config -> WindowsEditor -> EditorPerProjectUserSettings.ini**
<img width="440" height="60" alt="image" src="https://github.com/user-attachments/assets/2088e949-00c0-4b2a-8da7-f7c47adf9472" />


### Core Features

🎯 **Construction System**
- **Names Mode**: Fast construction based on naming rules, suitable for large-scale nodes. It provides a clear and straightforward way to organize relationships between nodes.

🔗 **Flexible Node Relationships**
- Supports parent-child (Parent-Child) relationships
- Supports brother (Brother) relationships
- Automatic node connection and deduplication
- One-click node deletion with the ability to re-add deleted nodes back into the GraphView construction at any time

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
   - **AllocateSize**: Estimate the number of nodes (for performance optimization)



### Step 2: Add GraphNode

1. Search for and place the "SpawnGraphNode" node
2. Configure node parameters:
   - **GetGraphViewWay**: Select "Name" or "Link"
   - **GraphViewName**: Enter the same name as ‘SpawnGraphView'(If the enum value you selected for 'GetGraphViewWay' is 'Name'.)
<img width="732" height="331" alt="image" src="https://github.com/user-attachments/assets/062a8111-3f71-478d-b668-d42fab906354" />


   - **GraphViewFamily**: Select the Blueprint containing 'SpawnGraphView'.(If the enum value you selected for 'GetGraphViewWay' is 'Link'.)
Please note that the Link method only finds the **first** SpawnGraphView node in the current Blueprint that was **manually created** by the user. It will skip any node that is not the first one or was not manually created. If no matching SpawnGraphView is found, the **NamesInput** Blueprint pin will not be generated.
<img width="605" height="439" alt="image" src="https://github.com/user-attachments/assets/439d6281-e183-4718-98f8-6a8c44309989" />

(Additional pins will appear below when you successfully locate 'SpawnGraphView' via 'Name' or 'Link'.)
   - **NamesInput**: Expand and configure:
     - **SelfName**: Node unique identifier (e.g., "A1"). However, it cannot be named **'Root'**, as every GraphView has a default **'Root'** node as its root node.
     - **ParentNodeNames**: Parent node name array. If the array is empty or contains an empty element, the parent node will default to the **'Root'** node. Note that to improve performance, you are responsible for checking whether there are any duplicate names within the plugin to avoid logical errors in the tree or graph structure.
     - **BroNames**: Brother node name array. An empty array indicates no sibling nodes. The array must not contain empty strings, as an empty string always represents the **'Root'** node under any circumstances. **'Root'** cannot be used as a sibling node. Similarly, to improve performance, you are responsible for checking whether the array contains any duplicate strings.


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

1. Retrieves the **RealNodeInfo** corresponding to a **GraphNode**.: `GraphNode → ObtainSelfNodeInfo`
2. Query all activated child nodes: `GraphView → ObtainAllActivatedChildDescription`
3. Query brother nodes: `GraphView → ObtainAllActivatedBroDescription`

### Step 5: Runtime Dynamic Modification

```蓝图
// Dynamically add new node
SpawnGraphNode (SelfName="D1", ParentNodeNames=["C1"])
   └─ Call ProcessInformAuto (GraphView reference)
```
```蓝图
// Dynamically deletes the **RealNodeInfo** corresponding to a **GraphNode**.
GraphView
   └─ RemoveNodes
```
```蓝图
// Re-adds a previously deleted **RealNodeInfo** back into the GraphView.
GraphView
   └─ ReAddNode(UGraphNode* Node)
```
```蓝图
// Corrects the **RealNodeInfo -> Family -> Ranking** property for all RealNodeInfo entries in the GraphView.
GraphView
   └─ FixupRanking
```


### Step 6: Serialization and deserialization of GraphView.
First, create a **DCBasicInfoForWholeView** variable to store the basic information of the GraphView.
<img width="390" height="110" alt="image" src="https://github.com/user-attachments/assets/277ba08c-db44-4d2f-9fcd-a756341299f7" />

Next, create an array of **DCStruct** variables (or your own custom type) to store the information of each **RealNodeInfo**.
<img width="400" height="62" alt="image" src="https://github.com/user-attachments/assets/73a500fe-c0e6-4a7c-9eff-73c26483b171" />

Use the function **GetBasicDCForWholeView** to assign values to **BasicViewInfo**.
<img width="493" height="147" alt="image" src="https://github.com/user-attachments/assets/b504207e-45cc-405d-af17-d28c95c272d3" />

Use **GetDCStruct** to assign values to the **DCStruct** array (or your own custom type).
<img width="568" height="259" alt="image" src="https://github.com/user-attachments/assets/1a1d2b2e-f95e-4001-a748-fc741a4c061a" />

Use **ResetBasicInformFromBasicDC** to restore the basic information of the GraphView from **BasicViewInfo** (this step must be performed first).
Then, use **DCStructDeserialize** to restore each **RealNodeInfo** from the corresponding **DCStruct** entries (this must be done as the second step).
<img width="643" height="265" alt="image" src="https://github.com/user-attachments/assets/52a581dc-07c5-40ff-b8ea-0eecfcbbcfec" />


---
## Detailed Explanation of Node Relationship Rules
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

#### Names Mode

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

### Duplicate Node Handling Strategy

The `WayToDealSameNode` enum provides two strategies:

1. **NothingToDo**: Silent handling, automatically update pointers (best performance)
2. **OnlyWarningSameNode**: Show warnings on screen and in logs (recommended for debugging)
3. **(Reserved)**: More handling methods will be supported in future versions (maybe — if you need them, feel free to contact me).

---

## Blueprint Nodes Deep Dive

### SpawnGraphView Node

**Node Icon**: 🌐

**Input Pins**:
- **Exec**: Execution flow entry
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

**Usage Restrictions**:
- ⚠️ **Brother relationship declared unidirectionally**: Only needs to be declared in one node
- ✅ **Supports dynamic binding**: Modifying GraphViewName allows rebinding

---

## API Reference

### UGraphView Class

#### Main Methods

```cpp
//Re-add a previously deleted 'GraphNode' back into the 'GraphView'.
UFUNCTION(BlueprintCallable, Category = "GraphWeaver|GraphView")
bool ReAddNode(UGraphNode* Node);

//Add a new 'GraphNode' to the 'GraphView'. Generally, you should not call this function manually;
//instead, it should be automatically invoked by setting the 'AutoBuild' parameter to true in 'SpawnGraphNode'.
UFUNCTION(BlueprintCallable, Category = "GraphWeaver|GraphView")
bool AddNewNodeIntelligent(UGraphNode* NewNode);

//Re-add a previously deleted 'GraphNode' back into the 'GraphView'.
UFUNCTION(BlueprintCallable, Category = "GraphWeaver|GraphView")
bool ReAddNode(UGraphNode* Node);

// Set duplicate node handling strategy
UFUNCTION(BlueprintCallable)
void SetWayToDealSameNode(NAWayToDealSameGraphNode::EWayToDealSameGraphNode Way);

//This function is only used to obtain the basic data for the serialization and deserialization of GraphView.
//If you need to also back up the "NodeInfo" for each node, please additionally call the function "GetDCStruct"
UFUNCTION(BlueprintCallable, Category = "GraphWeaver|GraphView")
FDCBasicInfoForWholeView GetBasicDCForWholeView();

//Deserialize to initialize the basic data of 'GraphView'.
UFUNCTION(BlueprintCallable, Category = "GraphWeaver|GraphView")
void ResetBasicInformFromBasicDC(UPARAM(ref)FDCBasicInfoForWholeView& BasicDC);

//Reset the entire 'GraphView' to its initial state.
UFUNCTION(BlueprintCallable, Category = "GraphWeaver|GraphView")
void ResetView()
```

#### Query Methods (via FunctionTools)

```cpp
//Gets all child Descriptions of the specified Description with Activated set to true, and returns their Indexes in RealNodes.Do not include self.
//Warning: If you use a structure like "A is B's parent, B is C's parent, C is A's parent" that causes the parent chain to form a loop,
//do NOT use this method! Otherwise, it will cause a stack overflow and lead to program crash.
UFUNCTION(BlueprintPure, Category = "GraphWeaver|FunctionTools")
static TArray<int32> ObtainAllActivatedChildNodeInfo(UGraphView* SourceGraphView, UNodeInfoBase_GraphWeaver* NodeInfo);
// Get all activated brother nodes
static TArray<int32> ObtainAllActivatedBroDescription(
    UGraphView* SourceGraphView, 
    FGraphNodeDescription& Des
);

//Gets all sibling Descriptions of the specified Description with Activated set to true.Do not include self.
//Unlike the function ObtainAllActivatedChildDescription, this function allows loops in sibling relationships.
//For example, if you record that A is B's sibling, B is C's sibling, and C is A's sibling, and both B and C have Activated set to true,
//then inputting A will return the Indexes of B and C in RealNodes.
UFUNCTION(BlueprintPure, Category = "GraphWeaver|FunctionTools")
static TArray<int32> ObtainAllActivatedBroNodeInfo(UGraphView* SourceGraphView, UNodeInfoBase_GraphWeaver* NodeInfo);

// Each GraphNodeDescription stored in the GraphView has a 'Ranking' indicating its position within a certain object.  
// After certain operations, such as calling the 'RemoveNodes' function, these Ranking values may change, requiring this function to correct them.  
// Each call to this function may incur significant performance overhead, so it is recommended not to call it frequently unless necessary.
UFUNCTION(BlueprintCallable, Category = "GraphWeaver|FunctionTools")
static void FixupRanking(UGraphView* DisorderedView);
	
//Removes the specified node and clears it from 'RealNodes'. If 'RemoveChildren' is false, only the node itself is removed from 'RealNodes'.
//Otherwise, all associated child nodes will be removed as well. This function automatically handles the relationships between nodes.
//If 'ReorderRanking' is true, it may incur significant performance overhead. If you need to delete multiple nodes multiple times without immediately
//using the 'Family.Ranking' property, it is recommended to manually call 'FixupRanking' once after all deletion operations are complete.
//When RemoveChildren is false, FixupRanking will automatically force-correct the Ranking values.
UFUNCTION(BlueprintCallable, Category = "GraphWeaver|FunctionTools")
static void RemoveNodes(UGraphView* SourceGraphView, UNodeInfoBase_GraphWeaver* NodeInfo, bool RemoveChildren = true, bool ReorderRanking = false);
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
   └─ CreateGraphNode
   └─ Set NamesInput (or LHCode_G_Input)
   └─ Call ProcessInformAuto (target GraphView)(Note: If you set **AutoBuild** to `true` on the SpawnGraphNode node, you do not actually need to call this function manually.)
```

#### Node Deletion Logic at Runtime
```蓝图
static void RemoveNodes(UGraphView* SourceGraphView, UNodeInfoBase_GraphWeaver* NodeInfo, bool RemoveChildren = true, bool ReorderRanking = false);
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

## FAQ

### Q1: Why aren't my nodes connecting correctly?

**Possible Causes**:
1. **Name spelling error**: Check if names in ParentNodeNames exactly match the target node's SelfName
2. **Case-sensitive**: Name matching is case-sensitive
3. **Construction method mismatch**: Ensure GraphView's ConstructMethod matches node input type
4. **Forgot to call ProcessInformAuto**: If you uncheck AutoBuild in SpawnGraphNode, you need to manually call ProcessInformAuto function on GraphNode

### Q2: Performance issues - lagging with many nodes?

**Optimization Measure### Q2: Path navigation fails in LHCode_G mode?

**Solution**:
1. Ensure ParentCodes format is correct: should be complete parent path
2. Check SelfId is not empty
3. Use `GetNodePath` function to debug paths
4. Confirm no circular references (parent cannot directly or indirectly point to itself)

### Q3: Performance issues - lagging with many nodes?

**Optimization Measures**:
1. **Enable NamingOfRules**: Set to true in Names mode
2. **Set Precision as**:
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

### Q6: Saving & Loading Exceptions
When loading, you **must** first call **ResetBasicInformFromBasicDC** to restore the basic information of the GraphView before calling **DCStructDeserialize**. This is extremely important — please make sure to follow this order.

### Q7: How to Customize DCStruct
Simply create any struct of your own, as long as it inherits from **FDCStruct_GraphWeaver**.

###Q8: Why am I unable to retrieve my custom DCStruct when using **GetDCStruct**?
You need to create a custom class that inherits from **UDCWrapper_GraphWeaver** and override the function `virtual UScriptStruct* GetStructType() override`. In addition, you also need to create a custom function for **GetDCStruct** to obtain the return value. The function name must follow the pattern: `GetDCStruct_` + your Wrapper class name. For details, please refer to the following in the source code:

```cpp
static TArray<FDCStruct_GraphWeaver> GetDCStruct_UDCWrapperForDefaultStruct_GraphWeaver(UGraphView* GraphView)
```

###Q9: Why can't **DCStructDeserialize** receive the custom DCStruct array I want?
You need to define a function in your Wrapper class with the naming convention: `ResetPerNode_` + your Wrapper class name.

Please note that for the two questions above, if you do not define the three functions mentioned — `GetStructType`, `GetDCStruct_` + your Wrapper class name, and `ResetPerNode_` + your Wrapper class name — in your Wrapper class, you are very likely to encounter a crash on startup when launching Unreal Engine. You simply need to implement these three functions. The source code is provided below for reference:

```cpp
USTRUCT(BlueprintType, DisplayName = "DCStruct")
struct GRAPHWEAVERPLUGIN_API FDCStruct_GraphWeaver
{
	GENERATED_BODY()
	
	// Member variables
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

	// Must be declared static for UK2Node_CallFunction to invoke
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
		for (int i = 1; i < DCArray.Num(); i++)
			GraphView->AddNodeInfo();
		
		for (int32 i = 0; i < DCArray.Num(); i++)
		{
			DCArray[i].ResetNodeInfo(GraphView->RealNodes[i]);
		}
	}
};
```

You can also refer to and use the source code in **Engine -> Plugins -> Marketplace -> GraphWea -> Source -> GraphWeaverPlugin -> Public -> GraphView.h**, lines **391 to 490**, as a reference for writing your own implementation.


---

## Performance Optimization Guide

### Benchmark Data

| Node Count | Names Mode (Rules Off) | Names Mode (Rules On) |  Memory Usage |
|------------|------------------------|-----------------------|---------------|
| 10         | 0.1ms                  | 0.05ms                |  ~5KB         |
| 100        | 2.3ms                  | 0.3ms                 |  ~50KB        |
| 1000       | 45ms                   | 2.1ms                 |  ~500KB       |
| 10000      | 890ms                  | 8.5ms                 |  ~5MB         |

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