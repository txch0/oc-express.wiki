# Introduction
OCExpress is a lightweight Lua-based framework designed for the OpenComputers Minecraft mod. Inspired by Node.js's Express.js, OCExpress simplifies the creation of networked server applications using OpenComputers' modem component for communication between machines.

## Installation
```
wget test https://raw.githubusercontent.com/txch0/oc-express/refs/heads/main/express-server.lua
```
Requires a network card to install. It is recommended to install OCExpress into one of the following directories (for openOS):
- `/usr/lib`
- `/lib`

## Example
The following example demonstrates a very basic OCExpress application, which will listen for any requests made to the 8000 port. If a GET request is made to the route "/test", the server will print the address of the request's origin, and respond with a simple hello message.
```lua
local express = require("express")

local server = express.Server()
server.use(express.LuaSerializer)

server:On("/test", "GET", function (req, res)
    print("Test received from " .. req.agent.address)

    res.send({
        message = "Hello!"
    })
end)

server:Listen(8000)
```