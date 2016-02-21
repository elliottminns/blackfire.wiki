# Getting Started

You must have Swift 2.2 or later installed. You can learn more about Swift 2.2 at [Swift.org](http://swift.org)

Blackfish is tested using the latest Swift **Development** snapshots, with current testing using snapshot [February 8, 2016](https://swift.org/download/)

## Setting up the project.

Starting the app is a simple process.

`Package.swift`

```swift
dependencies: [
    // Other dependencies
    .Package(url: "https://github.com/elliottminns/blackfish.git", majorVersion: 0)
]
```

Then, in your `main.swift` file create an instance of Blackfish

`main.swift`
```swift
import Blackfish

let app = Blackfish()

// Add routes
app.get("/") { request, response in
    response.send(text: "Hello World!")
}

app.listen(port: 3000) { error in
    if error == nil {
        print("Example app listening on port 3000")
    }
}
```

If you are having trouble connecting, make sure your ports are open. Check out `apt-get ufw` for simple port management.