## [Hubs](http://www.asp.net/signalr/overview/guide-to-the-api)

### [Configuration](https://github.com/JaimeStill/Reference/wiki/SignalR-Framework-Reference-Configuration)

```csharp
// Does not require specific mapping
// Default URL is "/signalr"
app.MapSignalR();

// Modify default path and adapt
// to specific needs or preferences
app.MapSignalR("/realtime", new HubConfiguration());
```

### Server-Side Class Definition

When a client needs to send data to a Hub, it invokes one of its methods and supplies it the required parameters. There is not a single point for receiving information on the server side. As many methods as are needed can be implemented, each acting as a possible point of entry and implementation of processing logic.

```csharp
// Optionally override Hub reference name in
// the JavaScript hub proxy
[HubName("EchoService")]
public class EchoHub : Hub
{
    public void Broadcast(string text) { ... }

    // Optionally override method reference name in
    // the JavaScript hub proxy
    [HubMethodName("SendPrivate")]
    public void Message(string to, string text) { ... }

    // Only the number of parameters supplied to a method
    // are considered when overloading methods
    
    // Valid overload
    public Task Send(string message) { ... }
    public Task Send(string message, string target) { ... }

    // Invalid overload
    public Task Send(string message, string target) { ... }
    public Task Send(string message, MessageType type) { ... }
}
```

### Client-Side Service Definition

```javascript
// Complete graphs can be sent to methods and
// serialized into complex CLR object
person {
    name: ...
    age: ...
    address: {
        street: ...
        zip: ...
    }
}
```