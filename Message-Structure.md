## Message Transport Structure:
> To server: {*[channel_type], *[endpoint], [message]} <BR>
> To client: {[route_id], [message]}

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
* **directive**: command actions for the client endpoint 
> _restart_ 
* **setting**: configuration values for client object 
> _refresh_interval_
* **display**: data to be displayed by client endpoints 
> _connected_boards_
* **request**: information to be provided by the user
> _authorization code_

### property:
* **users**: information about users ([dashboard](dashboard-messages))
* **active_boards**: information about connected Claver Boards ([dashboard](dashboard-messages))

### values:
* **restart**: command (directive)