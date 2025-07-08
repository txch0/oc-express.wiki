## Listener Middleware
Listener middleware is where multiple functions are chained together in a `:on` or `:once` listener. Every argument after the method parameter is considered middleware, except for the final parameter which is the handler. The first middleware function will be called when the request is made, and the next function can be called using `next()` within the first one. 

```lua
server:on("/route", "GET", middleware1, middleware2, handler)
```

By not calling `next()`, the request is stopped - therefore allowing for various applications including request authentication. However, it is still recommended to send a response if the request is stopped.

`next()` does not take any arguments. To parse information to the next piece of middleware, you should create a new attribute to the Request object.

**Note: The final function in the stack, the "handler" will not receive `next()` as a parameter.**

### Example
```lua
function auth(req, res, next)
    if req.agent.distance < 10 then
        next()
    else
        res.send({ err: "Not authorized." })
    end
end

function handler(req, res)
    res.send({
        accountNumber: 123456789
    })
end

server:on("/account-details", "GET", auth, handler)
```
In this example, the `/account-details` route is protected by the `auth` middleware. The auth function will be the first to be called, and calling `next()` will then call the next function in the middleware stack, repeating until either one function doesn't call the next one, or the final function in the stack is called.

## Global Middleware
Global middleware is executed for every single request **and** response. It can be extremely useful for logging, but can also override default methods.

Global middleware, unlike listener middleware, requires a return value. All global middleware must return a boolean indicating whether or not the middleware stack should be continued (true) or if it should be terminated (false). If false, a second return value can also be provided, which will be an error message to be sent back.

### Example
An example of global middleware is the `express.LuaSerializer` middleware, provided by defualt in the express module. The LuaSerializer middleware converts the headers and bodies of all incoming requests to tables, from strings, using the serialization API, and also serializes any arguments sent in responses by overriding the response's send method.

```lua
express.LuaSerializer = function (req, res)
    req.headers = serialization.unserialize(req.headers)
    req.body = serialization.unserialize(req.body)

    function res:send(...)  
        if self.__sent then return false end
        self.vargs = ...

        local serializedArgs = {}
        for _, arg in pairs({self.vargs}) do
            if type(arg) == "table" then
                table.insert(serializedArgs, serialization.serialize(arg))
            else
                table.insert(serializedArgs, arg)
            end
        end
        self.vargs = table.unpack(serializedArgs)

        local success = modem.send(self.__request.agent.address, self.__request.agent.port, "expServerResponse", self.headers, self.vargs)
        self.__sent = success
        return success
    end

    return true
end
```
This makes it significantly simpler to use express as it is not needed to serialize and un-serialize every header and body manually.