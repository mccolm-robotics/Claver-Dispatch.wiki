## Terminology
* **Client Endpoint**: Refers to the web-portal interface or a Claver Board.
* **Client Object**: Refers to the server's data object associated with each websocket connection.

***
## Message Queue Setup (RabbitMQ)
### Exchanges
* **claver.events**: Direct distribution by routing key (narrow broadcast)
* **claver.system**: Fanout distribution (general broadcast)
* **default_exchange**: Direct distribution by queue name (single delivery)

***

## Message Transport Structure:
> dictionary = {*[channel_type], *[endpoint], [message]}

_note_: (`*[]` are optional)

### channel-type:
* **direct**: Message is transferred directly to incoming_message() of websocket client object for processing
* **deliver**: Sends message through message queue to inbox of client object 

### endpoint (channel-type = 'deliver'):
* **coupler**: Message is processed by client object
* **client**: Message is passed directly to client endpoint without processing

***

## Message Structure
> `dictionary = {<type>, <property>, <values = {<attribute = parameters>}> }`

_example_: `msg = {"type": "state", "property": "users", "values": {"count": 1}}`

### type:
* **directive**: command actions for the client endpoint (eg, restart) 
* **setting**: configuration values for client object (eg, refresh_interval)
* **display**: data to be displayed by client endpoints (eg, connected_boards)

### value:
* **restart**: command (directive)
