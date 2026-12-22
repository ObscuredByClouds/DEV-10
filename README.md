### General description:

We create an application for AI Data Center modeling. The general aim is to build a cloud modeling tool, capable of modeling wide scope of AI scenarios, including NN training, inference, Agentic workloads, tool calls, network transfers, user endpoints and other effects.
The focus now is Agentic workloads (multiple user sessions from different endpoints, loading the cluster, inference services and network). We have backend part almost ready. And now we are going to develop flexible and scalable microservice architecture to provide best SaaS as possible. 


### Target micro-services:

We separate frontend and business logic.
We propose three main micro-services and couple of helpers:

1) **Backend** (python, DES, takes declarative model description, launch simulation, throw back intermediate and final results).
Backend service, playing it's part only when "run" clicked by user. Sequence of commands reaches the backend, it gets the lightweight model and run it, performing progress/warnings/errors events push back to IR and frontend. This is basically View-Model-Controller architecture modification. Here model and controller are united in IR, and also separate backend micro-service is used for model simulation.
2) **Intermediate** (python) Representation (Service that manages frontend and backend interaction, stores the full model user edit now in frontend). We also aim to support collaborative boards and canvases, so multiple users can edit the same model.
Intermediate representation (IR), keeping all 100k blocks inside, but without frontend machinery. Other blocks are rendered and instantiated in GUI only if nested block is entered. And also there is a third model, instantiated only at "run". IR is a logic owner, responsible for most business logic, focusing on model creation.
3) **Frontend** (html, css, javascript, vue) Thin handle for user to manage the model. The model is nested, multi-layered. Each time user operates with certain part of model (hardware editor / software editor / ML model editor / N-deep nested layer of ML model or hardware). Frontend is a lightweight representation and micro-service, responsible only for displaying and user interaction.
Frontend service, managed by user. sending commands to IR (intermediate service), utilizing command/event stream;
Frontend contains canvas (multiple), each responsible for different part of model specs. Each canvas supports certain blocks presets (blocks library, the panel on the left), from which the user constructs the model. Each preset (block) have certain parameters one can set. This parameters are polymorphic. Some parameters depend on others, some are not visible at certain values of other parameters, some parameters change block icon, size, number of ports and etc. Blocks can be connected through ports.
There are 3 main canvas pages in our tool.
   a) hardware editor (and canvas with hardware components (cpu, ram, servers));
   b) software editor (tools, agents, llm-applications);
   c) ML model editor (matmuls, collecive ops, data-dependency graph of AI model).
In this readme, the model editor is discussed mostly. The other ones are symmetrical.
4) **Protocols** service, that responsible for schema-based unified command/event structures generation for all microservices.
5) All micro-services combined as git submodules in general **Platform** service, that manages shcema structure generation SaaS deployment and other shared top level logic.

Our task now is to implement general architecture of `Intermediate` micro-service, setup and define all interfaces, requests and responses, utilizing `command/event pattern`. And below is mroe detailed description.


### Terms and definitions:

1) **{red}(Shape \(type\) inference)** - In ML model editor - the process of tensor's shape-type propagation and translation
   (a) from "`IN`" ports to "`OUT`" ports of arbitrary block X;
   (b) from every "OUT" port of block X to corresponding "IN" port of connected block Y.

   **Example**: If port "out" of `MatMul1` got value (`Tensor[10x10], Float16`) and connected to some port "`IN`" of other block, then shape is inherited as is (`Tensor[10x10], Float16`). If `MatMul1` have any input port connected to some other output, then "`OUT`" port value is inherited according to block internal shape-type inference rules (axb \* bxc -\> axc).

2) We separate several kinds of frontend-IR interaction to leverage and balance user experience and architectural complexity:

   * **{red}(Pessimistic change) -** do nothing until IR says.
   * **{red}(Optimistic change)** - do the logic (or part), assuming it will comply with IR updates.
   * **{red}(O-P change)** - do the logic (or part) for quick response, but this action can be invalidated by IR later.

3) **{red}(Parallel Domain)** - is a subgraph in ML model directed graph, node set, that can be executed (traversed) independently
   from other model parts (domains). Represent, for example, single parallel rank. Domains are usually connected with collective operation or multi-processing primitives (Reduce, Scatter, Gather, Send/Recv, AllReduce, ReduceScatter, AllGather, AllToAll, AllToAllv, etc.). Single domain maps to single device.


### Monotonically Increasing State Mechanism (Undo/Redo)
For convinient canvas usage, we propose redo undo and etc. We utilize delta approach with versioning.
IR contains cyclic array with states. Each state is a number assosiated with delta- to previous version and delta+ to next version (redo, if any future state exist).
When block added, delta+ is blocks_added event. delta- is blocks_removed event metadata.
Events REUSED to represent deltas for versioning on IR side. Deltas not sent to frontend (client).

For versioning and correct undo/redo:
- Per state version a pair is stored (forward_events, inverse_events), where inverse events are complete (a blocks_removed inverse is a full blocks_added with the old snapshot and the same IDs). Inverse generation happens inside IR at apply time, when the old state is still available.
- Undo/redo produce a new version (version never decrements) whose events are the inverse set; they are broadcast like any other change.
- Multi‑user: use per‑user undo of own commands, rejected if any touched entity has rev.version > the version being undone( entry version) (someone else edited it since) and rev.writer ≠ this client.
- Some commands are not undoable (save_model, run_model, get_*, load_model, undo, redo, enter_system, copy_selection.). Redo stack is cleared on any new mutating command.

#### Core Principles

* **Single source of truth** – IR stores the current model state version (`version`) and increments it by 1 after each successful processing of a request that modifies the model.

* **Monotonicity** – the version never decreases, never resets, and is never reused throughout the entire lifecycle of the model on the server.

* **Version always passed** – all frames sent by IR to clients contain a `version` field indicating the model version. Note: some commands does not change the version.
Version on every frame = current model version after processing.
Mutated: true if this frame carries a new version.
Read‑only commands repeat the current version. Note: load_model is mutating.

* **Every mutation is fully described by the emitted events**, independent of who initiated it. The initiating client applies them idempotently (removing an already‑removed block is a no‑op; setting geometry it already has is a no‑op).

* **Atomicity** Request batch = transaction. Batch is atomic. Any failure → whole batch rejected, mutated:false, no version bump. Undo unit = one batch.

* **Any event that can naturally be emitted N times in one transaction should be a list event** (blocks_transformed, port_values_updated, connections_removed, …).

* **Use effect normalization** added+removed → nothing; removed+added -> apply in this order.

* **Edge cases**
- If the system with client inside gets removed (undo of create_subsystem, another user deletes it, load_model), IR resets that client's scope to the nearest surviving ancestor and sends it a snapshot. Frontend treats an unsolicited snapshot as "navigate here".
- Every client see each other, editing this model. If client 1 observers a system A with client 2 inside - the system is highlighted. Client 2 see desplay message "user '1' is 1 layer above you". On same canvas they should see the coursors of each other.

#### IR Operation Rules

Every block/connection/port/parameter carries rev = (version, writer_client_id), where version is the model version at which entity  was last modified. 

* Upon receiving a request:

1. Pre-cheks
   1.1 if version - base_version > MAX_LAG (e.g. 200) → reject with stale_client, client resyncs;
   1.2 if base_version > version → protocol_error.

2. Per-command checks:
   2.1 Existence / structural check (always, for everyone): all referenced entities exist; referenced ports still belong to the block; command is applicable. Fails → not_found / validation_error.

   2.2 Foreign-writer check (only for structural commands): Reject with state_conflict only if a touched entity has 
   (rev.version > base_version and rev.writer != this client). Your own pending writes never conflict.

   2.3 Last-writer-wins (no revision check at all): transform_blocks, rename_block, plain value changes. Two users dragging the same block: the last one lands.

#### Frontend Operation Rules

* Client keeps 'local_version' = 'max version seen on any frame', and a pending map {request_id → optimistic ops}.

* Every request carries base_version = local_version.

* On a response frame (parent_request_id ≠ null):
{status: ok} → drop pending map entry, apply events idempotently.
{status: failed} → roll back that entry's optimistic ops (and later pending ops depending on the same entities), show errors;
if any code ∈ {state_conflict, stale_client, protocol_error} → resync with enter_system(current_scope).

* On a broadcast frame: apply events idempotently (they may touch entities you also have pending changes on — last write from IR wins visually).

* Sanity: a frame with {mutated: true} and {version > local_version + 1} on a live connection is a protocol bug → log, enter_system(current_scope).

* Reconnect: send get_events_since { from_version: local_version }; apply replay or snapshot.

* Unsolicited snapshot = forced navigation (scope removed / model loaded).

### Pipelines for every interaction:

#### **1) Block addition.**
\<Frontend\>
1. User double-clicks on block in block library, or drag-and-drop the block on current canvas.
2. immediately draw a placeholder block in this position.
3. Frontend acquire (block type, birth position, layout direction, ..), formulate request to IR (with add_block command) and sends, awaiting response;

\<IR\>
1. Get request from frontend, create IR block, sets all frontend parameters (position, size, direction). Create unique name using NameCounter (append by some id, e.g. "MatMul 12"). Evaluate parameters, hidden parameters and sends full block snapshot to frontend (blocks_added event), containing all necessary data.

\<Frontend\>
1. Get response from IR, parse, and create frontend block. Sets all the parameters.


#### **2) Selection removal** (for blocks and connections).
\<Frontend\>
1. Utilize optimistic approach. Immediately remove block from GUI. Also remove GUI connections to other ports. This leads to better user experience, but require to write some logic to detect dependent connections for ports on frontend.
2. Send remove_selection with entity ids (connections and blocks) to IR. Listen for response.

\<IR\>
1. Get command. Apply changes to IR model. Proceed shape inference to get new port values for every dependent block (port value = None inference). If nested systems: childs removed.
2. Prepare port update metadata. Send port_values_updated, blocks_removed, connections_removed.

\<Frontend\>
1. Get info from IR. Display new values for related ports. If any update already applied optimistically - use no-op.


#### **3) Move/Rotate/Resize selection** (blocks. single or multiple).
Command that modify the geometry of selected blocks ('transform_bocks')
contain **new absolute values** for every changed block.*
\<Frontend\>
Utilize optimistic approach.
1. Rotate: Immediately rotate all blocks selected from common origin (center). Compute new positions.
2. Resize: Immediately resize all blocks selected. Alike miro or paint. Compute new positions and sizes.
3. Move: Fronted smoothly move all selected entities together. When LMB is released - calculate new positions.
4. Send transform_blocks commands for IR.

\<IR\>
1. Get command from frontend. Apply values to update rotations and positions of every block.

\<Frontend\>
1. Get events from IR. No-op if applied.


#### **4) Change block parameter.**
\<Frontend\>
1. When new value is set in UI block settings, perform simple checks on the value to ensure it is within the acceptable range
2. Send set_block_parameter command to IR, containing new target value.

\<IR\>
1. Get command from frontend. Validate value conversion from string to native type (Enums, tensors, regular types).
2. If conversion/validation failed - send corresponding status and errors to Frontend. In Frontend - print message for user. If no updates from user at settings dialog closed - fall back to original value.
3. If value conversion passed, and value is valid - update the parameter. Evaluate new rejected (hidden) parameters for frontend, new icon (id needed by polymorphic behavior) and new size, new port set (if changed ports amount), evaluate new shapes and types (if needed). Delete connections if some port of block disappeared.
4. Construct response with (parameter_updated, icon_updated(?), blocks_transformed(?), ports_updated(?), port_values_updated(?), connections_removed(?)) events. Send to Frontend.

\<Frontend\>
1. Process events from IR. Update view.


#### **5) Connect ports** - hybrid (O-P) approach for better user experience.
\<Frontend\>
1. When ports are connected - immediately draw a connection. Send add_connection command to IR.
2. The frontend *must* do cheap syntactic checks
3. Never let the frontend *reject* silently on a rule IR doesn't share — anything ambiguous goes to IR.

\<IR\>
1. Get data. Validate connection (port types, shapes, connection conflicts, other rules).
2. If invalid - send frame status "failed" events to Frontend. Remove connection using optimistic mapping on frontend.
3. If Valid - process chain shape inference, send connections_added and port_values_updated(?) event(s) to Frontend.

\<Frontend\>
1. Get data, update port values. Apply other changes needed.

#### **6) Disconnect ports**
Same as selection removal.

#### **7) Save model**
\<Frontend\>
1. Send save_model command, containing save path (on server, dedicated user space) to IR.

\<IR\>
1. Serialize model (json-like) and save. Notify user on saving (through message to Frontend).


#### **8) Load model**
load_model replaces the live model for all clients of the session → it is mutating (bring new version), broadcast model_loaded { root_system_id, name } then each client gets a snapshot of the root system and its scope resets to root. Version is session‑scoped, continues incrementing; history is cleared.
\<Frontend\>
1. Send load request to IR (contain load path on server);

\<IR\>
1. Get command. Use serialization module to instantiate IR model. Restore blocks, connections, NameCounter. Prepare complete model snapshot and broadcast to Frontend (model_loaded, snapshot[per client]). Snapshot correspond to top-level system.

\<Frontend\>
1. Get model snapshot. Clear old model from canvas (if any). Display new model (top level nested system).


#### **9) Run model**
run executes on immutable snapshot at version V; no edit lock in multi‑user
\<FRONTEND\>
1. "no lock; show 'running model' banner".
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


#### **10) Cancel run**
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


#### **11) Copy**
clipboard is per-user (per-session).  TTL (time-to-live), bounded.
\<Frontend\>
1. Send copy_selection {block_ids, connection_ids} → clipboard_id. Remember clipboard_id on client.

\<IR\>
1. Register clipboard, assign id and send clipboard_created to frontend.

#### **12) Paste**
\<Frontend\>
1. Send paste_selection {clipboard_id, system_id, position} command to IR;

\<IR\>
1. Get command. paste { clipboard_id, target_system_id, position } Create selected objects from scratch.
2. Generate new names, according to NameCounter. Restore connections and parameters. Place blocks. Evaluate paste position, using cursor position, and original objects positions.
3. Perform fresh shape inference. Prepare blocks_added and connections_added event series. Send to frontend.

\<Frontend\>
1. Get data from IR. Spawn new objects.


#### **13) Resync**
\<Frontend\>
1. Fontend is responsible for keeping its state consistant with IR state
2. In 'state_conflict' frontend requests resync from IR, by sending load_model command:

\<IR\>
1. create snapshot using state in internal memory. Send to IR.

\<Frontend\>
1. Make smooth transition between recieved and current state


### **Planned features:**

#### **14) Switch to/from hardware/model editor.**
\<Frontend\>
1. Switch to another dedicated canvas with separate blocks library (operators and proxy-level controls for model building / npus, cpus, switches, sockets, wires for hardware building). Send switch_editor command to IR.

\<IR\>
1. Prepare last-used nested system snapshot and send to frontend.

\<Frontend\>
1. Render corresponding library panels and objects on canvas. Get snapshots from IR.


#### **15-17) Parameter change, connect/disconnect for hardware editor**
Alike for model editor.


#### **18) Create nested block** (subsystem).
\<Frontend\>
1. Collect selected entities (blocks) to be inside nested system (if any blocks selected). Or just create empty subsystem block (RMB \> create subsystem). Send create_subsystem command to IR.

\<IR\>
1. Get command. Validate operation. Detect boundary connections to process.
2. For every boundary connection create nested subsystem ports. Example: initially have bl_A, bl_B, bl_C blocks with connections \[bl_A.a -\> bl_B.b, bl_B.out -\> bl_c.in\] and bl_B, bl_C selected to be in subsystem. Then create subsystem Sys1. Outside we will have only two blocks now: bl_A and Sys1, connected with bl_A.a -\> Sys1.b. Inside Sys1 there is two blocks, connected as before - bl_B and bl_C. And also added special type "IN" block, named "a" with connection a -\> bl_B.b.
3. Collect data for frontend event. Send.

\<Frontend\>
1. Get Event from IR. Display new block. Selected blocks removed and assumed inside.


#### 19) Generate code
Send command to IR. IR generates python, torch-like code and saves to some file.py on server.


#### 20) Undo
Send undo command. get events from IR. Apply


#### 21) Redo
Send redo command. get events from IR. Apply


#### 22) Show domains
Run a graph procedure on IR, that assigns every node a domain id. Nodes inside common domain will have same domain_id. Transition nodes (communications) will be assigned source and destination domain ids. This information gathered into domains_detected Event and sent to Fronted. Every domain's nodes colored with corresponding color. Detected domains now is the part of IR model state, that can be managed by user (united/split).


#### 23) Domain set device
User switches to device placement mode of model editor and by clicking on any domain - the domain settings dialog appears. There user can set any desired device (GPU/NPU/CPU. etc), where this domain supposed to be executed. Command sent to IR.

#### 24) ungroup_subsystem - plans.

-----------------------------
### Request & response structure

We employ microservices for frontend, IR and backend (WebSocket, JSON frames; connection bound to /ws/models/{model_id}). Frontend is thin, minimal and lightweight. To avoid event and commands code duplication in services, we use scheme-based code generation for every necessary micro-service. Below is the actual structure of every (almost) event and command:

Every WS frame (request) from frontend to IR have the following format:
{
	"request_id": "req_01HZ…",
   "client_id":  "cl_8f3a",
	"base_version": 42,
	"commands": [
      { "type": "transform_blocks", "payload": {...} },
      ...
   ]
}

Every WS frame (response) from IR to frontend have format:
{
  "seq": 1187,                       // per-connection, every event
  "version": 43,
  "mutated": true,
  "status": "ok" | "failed" | null,             // null on broadcast
  "parent_request_id": "req_01HZ..." | null,    // null if caused by others / backend
  "origin_client_id": "cl_8f3a"| null,          // null = system/backend
  "events": [
      { "type": "blocks_transformed", ..., "payload": {...} }
   ],
  "errors": [
      { "command_index": 0, "code": "state_conflict", "message": "…", "details": {…} }
   ],
}

ERROR CODES:
   "01": state_conflict,
   "02": stale_client,
   "03": protocol_error,
   "04": not_found,
   "05": validation_error,
   "06": shape_mismatch,
   "07": type_mismatch,
   "08": port_occupied,
   "09": cycle,
   "10": nothing_to_undo,
   "11": permission_denied,
   "12": internal_error

Commands:
type              |  mutating  |   undoable  | conflict tier    |   events
get_block_catalog	      no	         –	            –	              block_catalog
enter_system	         no	         –	            –	              snapshot
get_events_since	      no	         –	            –	              events_replay | snapshot
add_block	            yes	      yes	         1	              blocks_added
remove_selection	      yes	      yes	         2	              connections_removed, blocks_removed, port_values_updated
transform_blocks	      yes	      yes	         3	              blocks_transformed
rename_block	         yes	      yes	         3	              block_renamed
set_block_parameter	   yes	      yes	         2	              parameter_updated, icon_updated?, blocks_transformed?,
                                                                    connections_removed?, ports_updated?, port_values_updated?
add_connection	         yes	      yes	         2	              connections_added, port_values_updated?
copy_selection	         no	         –	            1	              clipboard_created
paste_selection	      yes	      yes	         2	              blocks_added, connections_added, port_values_updated?
undo / redo	            yes	      no	            2	              inverse/forward events of the target version
save_model	            no	         –	            –	              message
load_model	            yes	      no	            –	              model_loaded, snapshot (history cleared)
run_model, cancel_run, create_subsystem, …	planned

Every command have format:
{
	"type": "add_block",
	"payload": {...}
}

Alike for events:
{
	"type": "blocks_added",
   "system_id": "c14",
	"payload": {...}
}

**Here is payload for every command:**

**get_block_catalog**: # some information can be redundant
{
  ...
}

**add_block**:
{
	"block_type": "Conv2D",
   "system_id": "c14",
	"position": [100, 200],
	"angle": 0,
}

**remove_selection**:
{
	"block_ids": ["b42"],
	"connection_ids": ["c42"]
}

**transform_blocks** - instead of rotate_selection, resize_selection and move_selection. ONLY FOR BLOCKS.
{
   "blocks": [
      {
         "block_id": xxx,
         "position": [10, 20]?,
         "size": [1.5, 2.0]?,
         "angle": 90
      },
      ...
   ]
}

**set_block_parameter**:
{
	"block_id": "b42",
	"name": "kernel_size",
	"value": 5
}

**add_connection**:
{
	"out_port_id": "p42",
	"in_port_id": "p41"
}
on frontend side optimistic connection will be removed if command fail on ir side.

**save_model**:
{
	"save_path": "folder1/model1"
}

**load_model**:
{
	"load_path": "folder1/model1"
}

**copy_selection**:
{
	"block_ids": ["b42"],
	"connection_ids": ["c31"],
}

**paste_selection**:
{
   "clipboard_id": "...",
   "system_id": "c14",
	"position": { "x": 320.0, "y": 200.0 },
}

**run_model**:
{
   "run_id"?
}

**cancel_run**:
{
   "run_id"?
}

**enter_system**:
{
   "system_id": "c14",
}

**get_events_since**:
{
   "from_version": 123,
}
leads to replayed forward events or snapshot

-------------------------------------------------------
**Here is payloads for every event:** (On IR size they are enhanced with reverse deltas for undo).
Note: every mutating event can also be issued after \[set_block_parameter, undo, redo, paste_selection\]

**model_loaded**
{
   "root_system_id": "",
   "name": ""
}

**block_catalog**: # some information can be redundant
{
   "catalog": [
      {
         block_type, display_name, category, default_size, default_icon,
         parameters: [{ name, display_name, type, default, options?, min?, max?, description }],
         port_templates: [{ name, display_name, causality, description }]
      }
   ]
   "catalog_version": "1.5.2", // (not a model version)
}

**events_replay**
{
   entries: [
      { version, origin_client_id, events: [...] } // Why origin_client_id needed?
   ]
} // ascending

**snapshot**:
{
   "system_id": "c14",
   "blocks": [...],
   "connections": [...],
   "parent_system_id": "c13",
   "parent_system_name": "ParentCNN",
}
top-level parent system name is a model name, specified by user.

**blocks_added**:
{
   "blocks": [
      {
         "command_index": 11,  // response on which command
         "block_id": "b42",
         "block_type": "Conv2D",
         "name": "Conv2D 3",
         "system_id": "c14",
         "position": [100, 200],
         "size": [1, 1],
         "angle": 0,
         "icon": "icons/blocks/conv2d_32x32.svg",
         "ports": [...],
         "parameters": [...]
      },
      ...
   ]
}

where each **parameter** is:
{
	"name": "kernel_size",
	"value": 3,
	"visible": true
} 
Note that "display_name": "Kernel", "type": "int", "options": ["relu","sigmoid"], are derieved from block_catalog.

and every **port** is
{
	"position": { "x": 1.0, "y": 0.7 },
	"size": {"width": 4.0, "height": 4.0},
	"port_id" : "p42",
	"name": "input", // like, IR name in code. Not what user sees. Not a display_name
	"value": {...}, // some tensor
}
Note that "causality": "in", "display_name": "A", are derieved from block_catalog.

position in port is relative and **value** in port is
{
	"type": "tensor",
	"shape": [?], // '?' alike None. But let user see "?"
	"dtype": "float16"
}

or
{
	"type": "tuple",
	"items": [
      {
			"type": "tensor",
			"shape": [?],
			"dtype": "float32",
		},
		{
			"type": "tuple",
			"items": [....]
		}
   ]
}

**clipboard_created**
{
   clipboard_id,
   block_count,
   bounding_box
}

**connections_added**:
{
   "connections": [
      {
         "id": "123xx",
         "out_port_id": "p42",
         "in_port_id": "p41"
      },
      ...
   ]

} 


**port_values_updated**:
{
   "updates": [
      {
         "port_id": "123xx",
         "value": {
            "type": "tensor",
            "shape": [?],
            "dtype": "float16",
         }
      },
   ]
}


**parameter_updated**:
{
	"block_id": "123xx",
	"name": "apply_bias",
	"value": false,
	"visible": false,
   "previous_value": true
}
need to add previous value of visibility? Or derive from IR? Actually why not generate same parameter_updated event with previous values in "value" and "visible" and use it as inverse delta?

**icon_updated**:
{
	"block_id": "b42",
	"icon":"icons/blocks/conv2d_2_port.svg",
}


**message**:
{
	"severity": "INFO",
   "text": "validation error",
   "meta": "block X addition",
}

**ports_updated**:
{
	"block_id": xxx,
	"ports": []
}


**blocks_transformed**:
{
   "blocks": [
      {
         "block_id": xxx,
         "position": [10, 20],
         "size": [1.5, 2.0],
         "angle": 90
      },
      ...
   ]
}
-> CAN be no-op in client (frontend) due optimisticity. But if another client is change source users - apply.


**run_complete**:
{
	"results": {...}
}


**blocks_removed:**
{
	"block_ids": ["1", "2", "3"]
}


**connections_removed:**
{
	"connection_ids": ["123xx", ...]
}

**block_renamed**
{
   "block_id": "c123",
   "name": "CausalMaskApply",
   "previous_name": "MatMul 3" // only on ir size for undo
}

**errors**
{
   "command_index": 0, // int
   "code": "...",
   "message": "...",
   "details": {...}: "...",
}


Event ordering:
   1: model_loaded,
   2: blocks_removed,
   3: connections_removed,
   4: blocks_added,
   5: ports_updated,
   6: connections_added,
   7: blocks_transformed,
   8: block_renamed,
   9: parameter_updated,
   10: icon_updated,
   11: port_values_updated,
   12: snapshot,
   13: message