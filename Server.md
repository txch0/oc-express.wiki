The Server object is the heart of OCExpress. It handles routing, request validation, and responding to incoming modem messages over a specified port.

## Constructor
```lua
local express = require("express")
local app = express.Server()
```
Creates and returns a new Server instance.

## Methods
### `:on(route, method[, ...middleware], handler)`
Registers a listener for a specific route and HTTP-style method (e.g., "GET", "POST"). You can chain middleware using next, see [middleware](https://github.com/txch0/oc-express/wiki/Middleware#listener-middleware) page for more information.
```lua
app:on("/status", "GET", function(req, res)
  res:Send({ status = "OK" })
end)
```
#### Parameters:
- `route`: Path to match (e.g., "/status")
- `method`: Method to match (e.g., "GET")
- `...middleware`: Methods that can be chained using `next()`
- `handler`: The main function (req, res)

### `:once(route, method[, ...middleware], handler)`
Same as `:on`, but removes the listener after it is triggered once.

### `:use(middleware)`
Registers global middleware that is called on every request before routing and response. Useful for logging, request/response modification, etc.

```lua
app:use(function(req)
  if req.__type ~= "Request" then return end
  print("Incoming request from", req.agent.address)
end)
```

### `:listen(port)`
Starts listening on the specified port for modem_message events.

```lua
app:Listen(123)
```

#### Returns:
- The Server object (for chaining)

## Internal Fields
These fields are used internally, but may be useful if extending:

Field | Description
-- | --
__listeners | List of registered routes and handlers
_users | Global middleware stack
__listening | Boolean tracking runtime status
__coroutine | Coroutine running the listener loop