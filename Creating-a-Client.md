This is a brief tutorial on the best practices for creating a client to make and receive OCExpress server requests. There is currently no module (although currently in development) to act as a wrapper for this.

## Making a request
Making a request to an express server is no more difficult than normal networking. You must know:
- The address of the network card for the express server
  - Use of a DNS setup is strongly recommended to simplify this
- The port that the express server is listening on

### Requirements
Every request must contain two things as a minimum:
1. The path the request is being made to, e.g "/test"
2. A serialized headers table

Optionally, a serialized body table can be sent to parse arguments to the server.

### Sending a request
Below is an example, simple request function:

```
local serialization = require("serialization")
local component = require("component")

local modem = component.modem
function makeRequest(server_address, path, headers, body)
    headers = serialization.serialize(headers)
    body = serialization.serialize(body)

    modem.send(server_address, path, headers, body)
    awaitResponse(server_address)
end
```


