Here is design document for our project. You need to review this architecture and general structure.
You must elaborate and reveal all hidden and not well-stated aspects, as well as resolve all potential problems, conflicts and anti-patterns.Provide all reasonable changes in your opinion to make this system robust as fuck.
In future we need flexible web tool with multi-user support. Each user will have ability to login, access his space, open models, edit them, save, export, run and so on. Note that some functions are in plans, so don't mind them. Main thing is to provide sufficient architecture.


1) What will happen when we have two sequential move_selection on base_version=10 sent to IR but not yet responded? In case you proposed, there will be first update, that update some X and Y positions and its revision to 11, and then second move arrive, see that parameters already 11 revision and state conflict happen. This is ok? Why not apply? Maybe it is possible to perform less strict second-layer ordering for commands? Even if base version equal, and revision of parameter less than base_version in Command, can we still apply command and update revision to 12?
2) I don't think it is reasonable to generate UUID on frontend - this is responsibility duplication. And there can't be optimistic block addition - we still draw some placeholder, since even the icon is derieved from IR logic. Some placeholder with spinner until event arrived - i guess it is ok. Maybe in future we will push user experience to the limits, but first we need basic structure working.
3) Why system_id needed in add_connection command? IR knows all the ports, so it can add connection. We need to filter obly events, related to currently opened system, that's true. But can we just keep it inside IR state? Not to send every time. Or it is still better to include in commands, in your opinion?
4) From your words it seems like you propose two similar commands:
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
that both can lead to \[shapshot\]. Can we just use single one? And why do we need to send snapshot_required event if requested version is too old to delta recovery? Can't we just send full snapshot instead, skipping unnecessary step?
5) Hash - good. I'll remove it due fragile redundant check.
6) The only reasonable attributes to extract from block_added event (metainformation on type, not instance) seems to be parameters (and maybe ports). block_type still needed as a key, even if we extracted data. Id needed since it will still generate on IR side (to incapsulate concern), {"name": "Conv2D 3"} is needed since name correction is made on IR side, and unique name generated there. Position needed, when entered system, at least. Size as well, as angle. Icon is a polymorphic thing, that is also dynamically derieved from parameter values on IR. So, we can do get_block_catalog only to get parameter and ports default defenitions. All icons client already knows. What do you think? How is better? If it is reasonable to make something with Optimistic block addition, in your guess?
7) Why need "Coalesce port_value_updated into port_values_updated { updates: [{port_id, value}] }"? Only to reduce packet size?
8) Resize and move selection commands changed from "entity_id(s)" to "block_ids", but i am wondered what should i do if i introduce the feature to move connection (like in Miro). I should separate blocks and connection ids? And if I add something else to move or resize? Not clear. Tell how to be.
9) Yeah, single transform_blocks i guess is ok instead of three separate. By the way, block_geometry_changed is redundant as i see. size_changed can be blocks_transformed insted with same three fields (pos, size, rotation):
**blocks_transformed**:
-> No-op in client (frontend)

```
{
   items: [
      {
         block_id,
         position: [10, 20],
         size: [1.5, 2.0],
         angle: 90
      },
      ...
   ]
}
```can be issued after \[transform_blocks\]
Agree?
10) What about clipboard_id generation? It must happen on IR or client? In first case client must wait for response before able to paste.
And this is ok?

**copy_selection**:

```
{
	"block_ids": ["b42"],
	"connection_ids": ["c31"],
}
```
can lead to \[clipboard_id\]

**paste_selection**:

```
{
   "clipboard_id": "...",
   "system_id": "c14",
	"position": { "x": 320.0, "y": 200.0 },
}
```
can lead to \[block_added, connection_added, command_failed\]
11) Did not fully catch you on "ports_updated { block_id, ports: [...] } with stable port ids". Can you elaborate and show explicitly what u mean?
12) I have general question on command/event code generation. If i have client written on language A and server on language B, the classes for events and commands must be represented in both languages. Propose a practical way to do it flexible and without code duplicates.
13) What is "HTTP ack" in this context? WS used. If this just like no-op events? When they needed



Ok, there is corrected version. Some operations are not still well defined due they are in plans (like model running machinery). It is ok, no need to bother. Main goal is general flexible corpus architecture. I am also tired making defenitions and eager to start coding. So, at last, consider this description and the gaps or contradictions, according to our discussion. Resolve conflicts and typos.


Second - I started coding. Here is very top level server pseudocode on python. Everything correct? What can be improved? Provide more product-like robust version. Also include some network machinery like WS. Do not be bothered about frontend (client) side. We will make it later. That's what I preliminary got:
server.py:
from typing import Dict, Tuple

class Session():
    def __init__(self, model: Model):
        self.model = model

    def validate(self, request: Request):
        valid = True
        command_to_errors: Dict[str, list] = {}
        for command in request.commands:
            entities_exists, absent = self.all_entities_exists(command)
            if not entities_exists:
                command_to_errors[command.id].append(absent)
                valid = False
        return valid, command_to_errors

    def all_entities_exists(self, command) -> Tuple[bool, list]:
        absent_entities = []
        all_good = True
        for entity in command.entities:
            if entity not in self.model.entities():
                absent_entities.append(entity)
                all_good = False
        return all_good, absent_entities
        

class Server(): # IR itself
    def __init__(self):
        self.sessions: Dict[str, Session] = {}
        self.request_queue = heap(...) # should be per-session?

    def send_response(self, client_id, response: Response):
        pass

    def run(self):
        while True:
            request = self.request_queue.pop()
            client_id = request['client_id']
            session = self.sessions.get(client_id, None)
            if session == None:
                self.logger.error(f"Invalid client_id in request. Not found in sessions")
                continue

            valid, request_validation_result = session.validate(request) # validate every command. Aggregate CommandFailed inside
            if not valid:
                self.logger.error(f"Request invalid {validation_result.dump()}")
                response = Response(
                    seq = None,
                    version = session.version,
                    model_id = session.model_id,
                    parent_request_id = request.id,
                    origin_client_id = client_id,
                    events = request_validation_result.fails(),
                )
                self.send_response(client_id, response)

            events_set = set()
            for command in Sorter.sort_commands(request.commands):
                command_events = session.apply_command()
                events_set = events_set | command_events

            events: list = Sorter.sort_events(events_set)
            respose = Response(
                seq = session.seq,
                version = session.version,
                model_id = session.model_id,
                parent_request_id = request.id,
                origin_client_id = client_id,
                events = events,
            )
            self.send_response(client_id, response)

separate "schema" repo structure:
schemas\event.yaml
Event:
  oneOf:
    - $ref: "#/events/block_added"
    - $ref: "#/events/blocks_transformed"
    ...
schemas\events\block_transformed.yaml
...
schemas\events\block_added.yaml
block_added:
  type: object
  required: [
    type,
    system_id,
    payload
  ]
  properties:
    type: {
      const: block_added
    }
    system_id: {
      type: string
    }
    payload: {
      $ref: "#/payloads/BlockAdded"
    }
schemas\commands
...

If this right? I am first time working with schemas, might need your help     



Why enter_system is not undoable? I can dive into system, i can naturally fly-up. This fly-up is another enter system. Very natural. Why not making it reverable?

Ok. Good. Now - i am not fully understand how to manage the version if i was editing model A on version 123, and then loaded model B of version 45. Should i replace model A entirely with copy of model B and keep incrementing 124? If this undoible? Should be? Or Should I ask user what to do with model A before loading B? Or should I load B in another tab? But I have not any other tabs, and dont really want to. What happen if all users left the sessions? I should keep the version inside model on server? Or reset to 0 at new session?