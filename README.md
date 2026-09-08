&nbsp;

### General description:

We create an application for NN modeling. The general aim is to build a cloud version, suitable for different models, workloads and hardware.

It is needed to separate the frontend and business logic. Frontend must be a lightweight representation and micro-service, responsible for displaying and user interaction.

Our task now is to implement general architecture of `Intermediate` micro-service, setup and define all interfaces, requests and responses, utilizing `command/event pattern`. And below is detailed description.

### Terms and definitions:

1) **{red}(Shape \(type\) inference) -** the process of tensor's shape-type propagation and translation
   (a) from "`IN`" ports to "`OUT`" ports of arbitrary block X;
   (b) from every "OUT" port of block X to corresponding "IN" port of connected block Y.

   **Example**: If port "out" of `MatMul1` got value (`Tensor[10x10], Float16`) and connected to some port "`IN`" of other block, then shape is inherited as is (`Tensor[10x10], Float16`). If `MatMul1` have any input port connected to some other output, then "`OUT`" port value is inherited according to block internal shape-type inference rules (axb \* bxc -\> axc).

2) We separate several kinds of frontend-IR interaction to leverage and balance user experience and architectural complexity:

   * **{red}(Pessimistic change) -** do nothing until IR says.
   * **{red}(Optimistic change)** - do the logic (or part), assuming it will comply with IR updates.
   * **{red}(O-P change)** - do the logic (or part) for quick response, but this action can be invalidated by IR later.

3) **{red}(Domain)** - is a subgraph in model directed graph, node set, that can be executed (traversed) independently from other model parts (domains). Represent, for example, single parallel rank. Domains are usually connected with collective operation or multi-processing primitives (Reduce, Scatter, Gather, Send/Recv, AllReduce, ReduceScatter, AllGather, AllToAll, AllToAllv, etc.). Single domain maps to single device.

### Target micro-services:

Three microservices are about to be built:

1. **Frontend** service, managed by user. sending commands to IR (intermediate service), utilizing command/event stream;
2. **Intermediate** representation (IR), keeping all 100k blocks inside, but without frontend machinery. Other blocks are rendered and instantiated in GUI only if nested block is entered. And also there is a third model, instantiated only at "run". IR is a logic owner, responsible for most business logic, focusing on model creation.
3. **Backend** service, playing it's part only when "run" clicked by user. Sequence of commands reaches the backend, it gets the lightweight model and run it, performing progress/warnings/errors events push back to IR and frontend. This is basically View-Model-Controller architecture modification. Here model and controller are united in IR, and also separate backend micro-service is used for model simulation.

### Monotonically Increasing State Version Mechanism

To keep frontend-IR sync in tact, we employ monotonically increasing state, that is incremented on IR and checked on frontend.
It is designed to ensure strict consistency between the model state on the IR side and the local representation of the frontend client. It allows the client to unambiguously determine whether its local copy of the model is up-to-date and prevents the application of commands based on outdated data on the IR side.

#### Core Principles

* **Single source of truth** – IR stores the current model state version (`version`) and increments it by 1 after each successful processing of a request that modifies the model.

* **Monotonicity** – the version never decreases, never resets, and is never reused throughout the entire lifecycle of the model on the server.

* **Version on every event** – all events sent by IR to clients contain a `version` field indicating the model version **after** the changes that caused this event have been applied.

* **Validation on command reception** – every command from the client contains a `base_version` field. IR compares it with the current version before execution. IR have a queue of requests, processed in order.

* **Every mutation is fully described by the emitted events**, independent of who initiated it. The initiating client applies them idempotently (removing an already‑removed block is a no‑op; setting geometry it already has is a no‑op).

#### IR Operation Rules

* Upon receiving a command:

  * If `base_version` is **less than** the current `version`, IR rejects the command, returning `command_failed` with the error code `state_conflict` and the actual current version.

  * If it **equals** the current version, IR executes the command.

  * After successful execution, IR increments `version` by 1 and generates a response containing events for new version.

#### Frontend Operation Rules

* **Tracking the latest version**: the client keeps track of local `version` – the maximum version received from IR.

* **Sending commands**: when forming a command, the client includes `base_version`. This means: "I am basing my actions on model version X."

* **Event handling**:

  * Upon receiving an event with a `version`, the client updates local `version`.

  * If a gap is detected (got version+2), the client understands that it has missed some delta events for previous and send a re-synchronization command.

* **Handling `command_failed` with `state_conflict`**:

  1. Roll back all optimistic changes associated with the rejected command.
  2. Notify the user about the conflict.
  3. Request the current state.
  4. After the update, the user can retry the action.

### Pipelines for every interaction:

#### **1) Block addition.**

\<Frontend\>

1. User double-clicks on block in block library, or drag-and-drop the block on current canvas.

2. immediately draw a placeholder block in this position.

3. Frontend acquire (block type, birth position, layout direction, ..), formulate request to IR (with add_block command) and sends, awaiting response;

\<IR\>

1. Get request from frontend, create IR block, sets all frontend parameters (position, size, direction). Create unique name using NameCounter (append by some id, e.g. "MatMul 12"). Evaluate parameters, hidden parameters and sends full block snapshot to frontend (block_added event), containing all necessary data.

\<Frontend\>

1. Get response from IR, parse, and create frontend block. Sets all the parameters.

&nbsp;

#### **2) Selection removal** (for blocks and connections).

\<Frontend\>

1. Utilize optimistic approach. Immediately remove block from GUI. Also remove GUI connections to other ports. This leads to better user experience, but require to write some logic to detect dependent connections for ports on frontend.

2. Send remove_selection with entity ids (connections and blocks) to IR. Listen for response.

\<IR\>

1. Get command. Apply changes to IR model. Proceed shape inference to get new port values for every dependent block (port value = None inference).

2. Prepare port update metadata. Send port_value_updated event (optional, and possibly several). Togetger with block_removed / connection_removed events.

\<Frontend\>

1. Get info from IR (port_value_updated). Display new values for related ports.

&nbsp;

#### **3) Rotate selection** (blocks. single or multiple).

\<Frontend\>

1. Utilize optimistic approach. Immediately rotate all blocks selected from common origin (center). Compute new positions. Decompose affect to move_selection and rotate_selection commands for IR (for each block there will be separate delta position). Send to IR.

\<IR\>

1. Get commands from frontend. Apply deltas to update rotations and positions of every block.

#### **4) Resize selection** (blocks. single or multiple).

\<Frontend\>

1. Utilize optimistic approach. Immediately resize all blocks selected. Alike miro or paint. Compute new positions and sizes. Decompose affect to move_selection and resize_selection commands for IR (for each block there will be separate delta position). Send to IR.

\<IR\>

1. Get commands from frontend. Apply deltas to update sizes (by multiply on scale) and positions of every block.

&nbsp;

#### **5) Move selection** (blocks. single or multiple).

\<Frontend\>

1. Utilize optimistic approach. Fronted smoothly move all selected entities together. When LMB is released - calculate delta position and send move_selection command to IR.

\<IR\>

1. Get command from frontend. Apply delta to update positions of every block.

*Commands that modify the geometry of selected blocks (`rotate_selection`, `resize_selection`, `move_selection`) contain **new absolute values** for every changed block.*

#### **6) Change block parameter.**

\<Frontend\>

1. When new value is set in UI block settings, perform simple checks on the value to ensure it is within the acceptable range
2. Send set_block_parameter command to IR, containing new target value.

\<IR\>

1. Get command from frontend. Validate value conversion from string to native type (Enums, tensors, regular types).

2. If conversion/validation failed - send corresponding message back to Frontend. In Frontend - print message for user. If no updates from user at settings dialog closed - fall back to original value.

3. If value conversion passed, and value is valid - update the parameter. Evaluate new rejected (hidden) parameters for frontend, new icon (id needed by polymorphic behavior) and new size, new port set (if changed ports amount), evaluate new shapes and types (if needed). Delete connections if some port of block disappeared.

4. Construct response with (parameter_updated, icon_updated(optional), size_changed(optional), ports_updated(optional), port_value_updated(optional, several)) events. Send to Frontend.

\<Frontend\>

1. Process events from IR. Update view.

&nbsp;

#### **7) Connect ports** - hybrid (O-P) approach for better user experience.

\<Frontend\>

1. When ports are connected - immediately draw a connection. Send add_connection command to IR.
2. The frontend *must* do cheap syntactic checks
3. Never let the frontend *reject* silently on a rule IR doesn't share — anything ambiguous goes to IR.

\<IR\>

1. Get data. Validate connection (port types, shapes, connection conflicts, other rules).

2. If invalid - send connection_failed and connection_removed events to Frontend. Remove connection.

3. If Valid - process chain shape inference, send connection_added and port_value_updated (optional and several) event(s) to Frontend.

\<Frontend\>

1. Get data, update port values. Apply other changes needed.

&nbsp;

#### **8) Disconnect ports** - optimistic.

\<Frontend\>

1. Immediately disconnect GUI connection. Send request to IR.

\<IR\>

1. Get data. Remove connection from model. Perform shape inference on dependent blocks.

2. Construct port_value_updated (optional, several) events and send to Frontend.

\<Frontend\>

1. Get data, update port values.

&nbsp;

#### **9) Save model**

\<Frontend\>

1. Send save_model command, containing save path (on server, dedicated user space) to IR.

\<IR\>

1. Serialize model (json-like) and save. Notify user on saving (through message to Frontend).

&nbsp;

#### **10) Load model**

\<Frontend\>

1. Send load request to IR (contain load path on server);

\<IR\>

1. Get command. Use serialization module to instantiate IR model. Restore blocks, connections, NameCounter. Prepare complete model snapshot and send to Frontend (series of block_added, connection_added events for top-level nested system).

\<Frontend\>

1. Get model snapshot. Clear old model from canvas (if any). Display new model (top level nested system).

&nbsp;

#### **11) Run model**

\<FRONTEND\>

1. Block model (canvas) from editing;

2. Send run command to IR (F -\> IR interaction_5);

3. Listen through web sockets:

4. (Get and Display message on simulation start on interaction_1)

5. (Get and Display messages on simulation progress and status on interaction_2)

6. (Get and display simulation end message. Display results on interaction_3)

\<INTERMEDIATE\>

1. On interaction_5:

   1) Get command from frontend;
   2) Validate model;
   3) Construct lightweight model for backend;
   4) Assign simulation_id
   5) Send run command with model representation to backend (IR -\> B interaction_4)
   6) Send "Simulation started" message event to frontend (IR -\> F interaction_1)
   7) Assign separate subscription to Backend events

2. interaction_2: Listen to events from backend. Process and send certain Events to frontend on interaction_6.

3. interaction_3: Catch, process and redirect to Frontend) on interaction_7.

\<BACKEND\>

1. On interaction_4:
   1) Get simulation command with all the data.
   2) Create Executor for this simulation_id
   3) Start simulation.
   4) Send Progress events (or any other necessary events) to IR stream (B -\> IR interaction_6). Some real-time metrics, statuses, warnings, errors.
   5) End simulation, prepare results
   6) Send "Simulation End" event together with results (if any other) (B -\> IR interaction_7)

&nbsp;

#### **12) Cancel run**

\<Frontend\>

1. Send cancel_run command;

\<IR\>

1. Get command. Send cancel_run command to Backend;

\<Backend\>

1. Terminate execution safely. Clean-up. Send run_cancelled event to IR;

\<IR\>

1. Get event. Send alike event to frontend.

\<Frontend\>

1. Get event on cancellation. Possibly with some results. Display message.

&nbsp;

#### **13) Copy**

\<Frontend\>

1. Serialize internally. Do not send anything to IR. Keep local snapshot.

&nbsp;

#### **14) Paste**

\<Frontend\>

1. Use serialized data to construct and send paste_selection command to IR;

\<IR\>

1. Get command. Create selected objects from scratch.

2. Generate new names, according to NameCounter. Restore connections and parameters. Place blocks. Evaluate paste position, using cursor position, and original objects positions.

3. Perform fresh shape inference. Prepare block_added and connection_added event series. Send to frontend.

\<Frontend\>

1. Get data from IR. Spawn new objects.

#### **15) Resync**

\<Frontend\>

1. Fontend is responsible for keeping its state consistant with IR state
2. In these cases frontend requests resync from IR, by sending load_model command:
   1. receiving any event with "version" ≠ "base_version"\+1
   2. receiving error "state_conflict"

\<IR\>

1. create snapshot using state in internal memory. Send to IR.

\<Frontend\>

1. Make smooth transition between recieved and current state


### **Planned features:**

#### **15) Switch to/from hardware/model editor.**

\<Frontend\>

1. Switch to another dedicated canvas with separate blocks library (operators and proxy-level controls for model building / npus, cpus, switches, sockets, wires for hardware building). Send switch_editor command to IR.

\<IR\>

1. Prepare last-used nested system snapshot and send to frontend.

\<Frontend\>

1. Render corresponding library panels and objects on canvas. Get snapshots from IR.

&nbsp;

#### **16,17,18) Parameter change, connect/disconnect for hardware editor**

Alike for model editor.

&nbsp;

#### **19) Create nested block** (subsystem).

\<Frontend\>

1. Collect selected entities (blocks) to be inside nested system (if any blocks selected). Or just create empty subsystem block (RMB \> create subsystem). Send create_subsystem command to IR.

\<IR\>

1. Get command. Validate operation. Detect boundary connections to process.

2. For every boundary connection create nested subsystem ports. Example: initially have bl_A, bl_B, bl_C blocks with connections \[bl_A.a -\> bl_B.b, bl_B.out -\> bl_c.in\] and bl_B, bl_C selected to be in subsystem. Then create subsystem Sys1. Outside we will have only two blocks now: bl_A and Sys1, connected with bl_A.a -\> Sys1.b. Inside Sys1 there is two blocks, connected as before - bl_B and bl_C. And also added special type "IN" block, named "a" with connection a -\> bl_B.b.

3. Collect data for frontend event. Send.

\<Frontend\>

1. Get Event from IR. Display new block. Selected blocks removed and assumed inside.

&nbsp;

#### 20) Generate code

Send command to IR. IR generates python, torch-like code and saves to some file.py on server.

&nbsp;

#### 21) Undo

Utilize delta approach with versioning.
IR contains cyclic array with states. Each state is just a int number assosiated with delta- on previous version and delta+ on next version (redo, if any future state exist).
When block added, delta+ is block_added event. delta- is block_removed event -like metadata. We thinking on reusing the events to represent deltas for versioning.

![](https://i.imgur.com/QBQyXxA.png)

#### 22) Redo

Comply with Undo.

&nbsp;

#### 23) Show domains

Run a graph procedure on IR, that assigns every node a domain id. Nodes inside common domain will have same domain_id. Transition nodes (communications) will be assigned source and destination domain ids. This information gathered into domains_detected Event and sent to Fronted. Every domain's nodes colored with corresponding color. Detected domains now is the part of IR model state, that can be managed by user (united/split).

&nbsp;

#### 24) Domain set device

User switches to device placement mode of model editor and by clicking on any domain - the domain settings dialog appears. There user can set any desired device (GPU/NPU/CPU. etc), where this domain supposed to be executed. Command sent to IR.

&nbsp;

### Request & response structure

We employ microservices for frontend, IR and backend (http requests with json-like structures). Frontend is thin, minimal and lightweight. To avoid event and commands code duplication in services, we use scheme-based code generation for every necessary micro-service. Below is the actual structure of every (almost) event and command:

Every request from frontend to IR have the following format:

```
{
	request_id: xxx,
	base_version: xxx,
	commands: [...]
}
```

Every response from IR to frontend have format:

```
{
	parent_request_id: xxx,
	version: xxx,
	events: [...]
}
```

Every command have format:

```
{
	type: "add_block",
	payload: {...}
}
```

Alike for events:

```
{
	type: "block_added",
	payload: {...}
}
```

**Here is payloads for every event:**

**add_block**:

```
{
	"block_type": "Conv2D",
   "system_id": "c14",
	"position": { "x": 320.0, "y": 200.0 },
	"angle": 0,
	"parent_system": "ParentCNN_0"
}
```

can lead to \[block_added, command_failed\]

**remove_selection**:

```
{
	"block_ids": ["b42"],
	"connection_ids": ["c42"]
}
```

can lead to \[port_value_updated, command_failed, connection_removed, block_removed\]

**rotate_selection**:

```
{
	"block_id": ["b42"],
	"angle": 90
}
```

can lead to \[command_failed\]

**resize_selection**:

```
{
	"entity_id": ["b42"],
	"size": {"width": 4.0, "height": 4.0}
}
```

can lead to \[command_failed\]

**move_selection**:

```
{
	"entity_id": ["b42"]
	"position": { "x": 20.0, "y": -40.0 }
}
```

can lead to \[command_failed\]

**set_block_parameter**:

```
{
	"block_id": "b42",
	"parameter_name": "kernel_size",
	"value": "5"
}
```

can lead to \[icon_updated, parameter_updated, port_value_updated, ports_updated, size_changed, command_failed, connection_removed\]

**add_connection**:

```
{
   "system_id": "c14",
	"out_port_id": "p42",
	"in_port_id": "p41"
}
```

can lead to \[connection_added, connection_removed, port_value_updated, command_failed\]

**save_model**:

```
{
	"save_path": "folder1/model1"
}
```

can lead to \[command_failed\]

**load_model**:

```
{
	"load_path": "folder1/model1"
}
```

can lead to \[block_added, connection_added, command_failed, hash\]

**paste_selection**:

```
{
   "system_id": "c14",
	"block_id": ["b42"],
	"connection_ids": ["c31"],
	"paste_position": { "x": 320.0, "y": 200.0 },
}
```

can lead to \[block_added, connection_added, command_failed\]

**run_model**:

```
{
}
```

can lead to \[run_complete\]

**get_hash**:

```
{
}
```

can lead to \[hash\]

**enter_system**:

```
{
   system_id: "c14",
}
```

**get_snapshot**:

```
{
   system_id: "c14",
}
```
can lead to \[shapshot\]

**get_events_since**:

```
{
   from_version: "123",
}
```
can lead to \[shapshot\]
**Here is payloads for every event:**

**block_added**:

```
{
	"block_id": "b42",
	"block_type": "Conv2D",
	"name": "Conv2D 3",
   "system_id": "c14",
	"position": { "x": 320.0, "y": 200.0 },
	"size": {"width": 4.0, "height": 4.0},
	"angle": 0,
	"icon": "icons/blocks/conv2d_32x32.svg",
	"ports": [...],
	"parameters": [...]
}
```

can be issued after \[add_block, load_model, paste_selection\]

where each **parameter** is:

```
{
	"backend_name": "kernel_size",
	"display_name": "Kernel",
	"value": 3,
	"type": "int",
	"visible": true
} 
```

or

```
{
	"backend_name": "activation",
	"display_name": "Activation",
	"value": "relu",
	"type": "choice",
	"options": ["relu","sigmoid"],
	"visible": "false"
}
```

and every **port** is

```
{
	"position": { "x": 1.0, "y": 0.7 },
	"size": {"width": 4.0, "height": 4.0},
	"port_id" : "p42",
	"name": "input",
	"causality": "in",
	"value": {...}
}
```

position in  port is relative

and **value** in port is

```
{
	"type": "tensor",
	"shape": [?],
	"dtype": "float16"
}
```

or

```
{
	"type": "tuple",
	"value": {
		0: {
			type": "tensor",
			shape": [?],
			dtype": "float32",
		},
		1: {
			type": "tuple",
			value": {<tuple format value>}
		}
	}
}
```

**connection_added**:

```
{
	"connection_id": "123xx",
	"out_port_id": "p42",
	"in_port_id": "p41"
} 
```

can be issued after \[add_connection, load_model, paste_selection\]

**port_value_updated**:

```
{
	"port_id": "123xx",
	"value": {
		"type": "tensor",
		"shape": [?],
		"dtype": "float16",
	}
}
```

can be issued after \[set_block_parameter, add_connection, remove_selection\]

**parameter_updated**:

```
{
	"block_id": "123xx",
	"parameter_name": "apply_bias",
	"value": "false",
	"visible": "false"
}
```

can be issued after \[set_block_parameter\]

**icon_updated**:

```
{
	"block_id": "b42",
	"icon":"icons/blocks/conv2d_2_port.svg",
}
```

can be issued after \[set_block_parameter\]
**message**:

```
{
	"message": "internal error"
}
```

can be issued after \[any\]

**ports_updated**:

```
{
	"block_id": xxx,
	"ports": []
}
```

can be issued after \[set_block_parameter\]

**size_changed**:

```
{
	"size": {"width": 4.0, "height": 4.0}
}
```

can be issued after \[set_block_parameter\]

**run_complete**:

```
{
	"results": {...}
}
```

can be issued after \[run_model\]

**block_removed:**

```
{
	"block_id": xxx
}
```

can be issued after \[undo, redo, remove_selection\]

**connections_removed:**

```
{
	"connection_id": "123xx"
}
```

can be issued after \[undo, redo, remove_selection, add_connection, set_block_parameter\]

**command_failed:**

```
{
	"error": "msg"
}
```

can be issued after unsuccessful commands

"state_conflict" error issued after receiving command with "base_version" ≠  "version"



&nbsp;

So, that was what we came with. You need to review this architecture and general structure.
You must elaborate and reveal all hidden and not well-stated aspects, as well as resolve all potential problems, conflicts and anti-patterns. Provide all reasonable changes in your opinion.
In future we need flexible web tool with multi-user support. Each user will have ability to login, access his space, open models, edit them, save, export, run and so on.  
