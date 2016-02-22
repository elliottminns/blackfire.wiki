# Response

The `response` object represents the HTTP response that a Blackfish app sends when it gets an HTTP request.

In this documentation and by convention, the object is always referred to as `response` (and the HTTP request is `request`) but its actual name is determined by the parameters to the callback function in which you’re working.

For example:

```swift
app.get("/user/:id") { request, response in
    response.send(text: 'user ' + request.data["id"])
}
```

But you could just as well have:

```swift
app.get("/user/:id") { req, res in
    res.send(text: 'user ' + req.data["id"])
}
```