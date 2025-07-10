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

```lua
local modem = component.modem
function makeRequest(server_address, server_port, path, headers, body)
    headers = serialization.serialize(headers)
    if body ~=- nil then body = serialization.serialize(body) end

    modem.send(server_address, server_port, path, headers, body)
    return awaitResponse(server_address, server_port)
end
```

The headers and body (optional) are serialized before being sent to the server, with the path as the first header. In this example, `awaitResponse` is a different function which will handle the response from the server. The code for this function is in an example below.

An example call of this function would be:

```lua
local response = makeRequest("2e407670-0d84-4edb-ab60-f6c33e2d8b24", 100, "/test", { method = "GET" })
```
**Note that the header MUST contain the method.**

## Handling responses
Every response from an express server will begin with an eventName, followed by the relative arguments. Currently, there are two events:
- `expServerStatus`
- `expServerResponse`

Both events will be sent with the respective headers set by the server, followed by:
- The status code, for `expServerStatus`
- The variable arguments for `expServerResponse`

Servers allow the sending of responses after sending a status code, so keep this in mind when designing your program. Below is an example for the `awaitResponse` function mentioned earlier.

```lua
function awaitResponse(server_address, server_port, timeout)
    local function responseFilter(name, _, address, port)
        if name ~= "modem_message" then return false end
        if address ~- server_address then return false end
        if port ~= server_port then return false end

        return true
    end

    modem.open(server_port)
    local _, _, _, _, _, event, _, response = event.pullFiltered(timeout or 60, responseFilter)

    if event == "expServerStatus" then
        return response, awaitResponse(server_address, server_port, 10)
    else
        return 200, response
    end
end
```
In this example, only modem messages from the server and its port are pulled from the event queue. Then, if the event is a server status code, the function will wait for the response to be sent, but with a shorted timeout, in case one is not sent. If the event is anything else, the response is returned straight away with the code "200 - OK". The headers in this example are disregarded as they have no usage.