# Introduction
OCExpress is a lightweight Lua-based framework designed for the OpenComputers Minecraft mod. Inspired by Node.js's Express.js, OCExpress simplifies the creation of networked server applications using OpenComputers' modem component for communication between machines.

## Installation
```
wget -f https://raw.githubusercontent.com/txch0/oc-express/refs/heads/main/express-server.lua express.lua
```
Requires a network card to install. It is recommended to install OCExpress into one of the following directories (for openOS):
- `/usr/lib`
- `/lib`

## Example
The following example demonstrates a very basic OCExpress application, which will listen for any requests made to the 8000 port. If a GET request is made to the route "/test", the server will print the address of the request's origin, and respond with a simple hello message.
```lua
local express = require("express")

local server = express.Server()
server:use(express.LuaSerializer)

server:on("/test", "GET", function (req, res)
    print("Test received from " .. req.agent.address)

    res.send({
        message = "Hello!"
    })
end)

server:listen(433)
```

## Best Practices
### LuaSerializer
The `LuaSerializer` middleware is extremely useful for the majority of express applications. It will automatically un-serialize all headers and bodies from requests, using OpenComputers' serialization API, as well as serializing any information sent via the Response object.

**This is essential if you are using serialized tables for requests.**

Implementing the `LuaSerializer` is extremely simple, after initialising the Server object, add the following code:
```lua
server:use(express.LuaSerializer)
```

If you are only serializing the request or response, and not both, there are two variations of the `LuaSerializer` middleware: `LuaSerializerRequestsOnly` and `LuaSerializerResponseOnly`. They are implemented in the same way:

```lua
server:use(express.LuaSerializerRequestsOnly)
server:use(express.LuaSerializerResponseOnly)
```