## Message Transport Structure:
> To server: {*[channel_type], *[endpoint], [message]} <BR>
> To client: {[recipient_id], [display_target], [message]}

_note_: (`*[]` are optional)

### channel-type:
* **direct**: Message is transferred directly to incoming_message() of websocket client object for processing
* **deliver**: Sends message through message queue to inbox of client object 

### endpoint (channel-type = 'deliver'):
* **coupler**: Message is processed by client object
* **client**: Message is passed directly to client endpoint without processing

***

## Message Components
> `dictionary = {<type>, <property>, <values = {<attribute = parameters>}> }`

_example_: `msg = {"type": "state", "property": "users", "values": {"count": 1}}`

### type:
* **directive**: command actions for the client endpoint (eg, restart) 
* **setting**: configuration values for client object (eg, refresh_interval)
* **display**: data to be displayed by client endpoints (eg, connected_boards)

### property:
* **users**: information about users ([dashboard](dashboard-messages))
* **active_boards**: information about connected Claver Boards ([dashboard](dashboard-messages))

### values:
* **restart**: command (directive)