### Currently Editing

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

#### IUserProvider

SignalR interface for determining the name of the user. 

Default Implementation:

```csharp
public class PrincipalUserIdProvider : IUserIdProvider
{
    public string GetUserId(IRequest request)
    {
        if (request == null)
            throw new ArgumentNullException("request");
        if (request.User != null && request.User.Identity != null)
            return request.User.Identity.Name;
        else
            return (string)null;
    }
}
```

Custom Cookie Provider:

```csharp
public class CookieUserIdProvider : IUserIdProvider
{
    public string GetUserId(IRequest request)
    {
        if (request == null)
            throw new ArgumentNullException("request");
        
        Cookie cookie;
        if (request.Cookies.TryGetValue("username", out cookie))
        {
            return cookie.Value;
        }
        else
        {
            return (string)null;
        }
    }
}
```

Registering Custom IUserIdProvider:

```csharp
// Startup.cs Configuration or custom SignalR configuration class
GlobalHost.DependencyResolver.Register(typeof(IUserProvider), 
    () => new CookiesUserIdProvider());
```

### Server-Side Class Definition

When a client needs to send data to a Hub, it invokes one of its methods and supplies it the required parameters. There is not a single point for receiving information on the server side. As many methods as are needed can be implemented, each acting as a possible point of entry and implementation of processing logic.

```csharp
// Optionally override Hub reference name in
// the JavaScript hub proxy
[HubName("EchoService")]
public class EchoHub : Hub
{
    public void Broadcast(string text) 
    {
        Clients.All.receiveMessage(text);
    }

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

    // Directly return any type to the client that made the call
    public int Sum(int a, int b)
    {
        return a + b;
    }

    // Asynchronous method simulating a process too
    // costly and depends on external factors
    public Task<int> Sum(int a, int b)
    {
        return Task.Run(() =>
        {
            Thread.Sleep(5000);
            return a + b;
        });
    }

    // async / await pattern
    public async Task<int> Sum(int a, int b, int c)
    {
        var partial = await DoSum(a, b);
        return await DoSum(partial, c);
    }    
}
```

#### Clients Hub Property

Clients offers a wide variety of tools to determine the recipients of a message and invoke functions in a simple way thanks to the flexibility provided by .NET dynamic types. The objects defined in Clients represent dynamic objects that can be used to directly code the call to the function that should be executed on the relevant clients associated with the dynamic object.

At the server, all invokations to methods made on the dynamic object are captured and, following the **[command pattern](https://en.wikipedia.org/wiki/Command_pattern)**, their specifications are entered into a data packet, which is what is really sent to the clients. When the information reaches the other end, the data will be interpreted to execute whatever logic has been implemented.

Example structure sent from server to client:

```javascript
{
    "C": "d-B,2|F,2|G,3|H,0",
    "M": [
        {
            "H": "EchoHub",
            "M": "receiveMessage",
            "A": ["Some message sent to people"]
        }
    ]
}
```

No checks are performed at the server on the name of the method or the validity of its signature, parameters, or types. There would be no way to do so, because they are physically separated. The call specification will simply be packaged; if a mistake is made, no error will be generated. The packet will be sent to the recipients, but they will not know how to interpret it.

Dynamic objects available to Clients for sending messages to recipients:

**Clients.All**: Send to all clients connected to the hub, including the sender.

**Clients.AllExcept(connections)**: Send to all but the clients specified by connectionIds in the connections string array argument.

**Clients.Caller**: Send only to the client that made the call to the currently executed Hub method.

**Clients.Client(connectionId)**: Send only to the client connectionId specified by the string argument.

**Clients.Clients(connectionIds)**: Send only to the client connectionIds specified by the string array argument.

**Clients.Others**: Send to all but the client that made the call to the currently executed Hub method.

**Clients.Group(groupName, excludeConnectionIds)**: Send to the group specified by groupName. Optionally exclude any client connectionIds specified by the excludeConnectionIds string array.

**Clients.Groups(groupNames, excludeConnectionIds): Send to all of the groups specified by the groupNames string array. Optionally exclude any client connectionIds specified by the excludeConnectionIds string array.

**Clients.OthersInGroup(groupName)**: Send to all clients in the group specified by groupName, except the client that made the call to the currently executed Hub method.

**Clients.OthersInGroups(groupNames)**: Send to all groups specified by the groupNames array, except the client that made the call to the currently executed Hub method.

**Clients.User(userName)**: Send to all clients that are authenticated in the system as the name specified by userName.

Note that a client is equivalent to a connection and has a unique identifier, whereas a user can have several active connections, each with a different identifier.

#### State Maintenance

Clients automatically include state information in the calls they make to the methods of a hub. This information consists of a key-value dictionary that contains data that might be of use to either end.

These values are defined on the client side via the state property of the hub proxy:

```javascript
hubProxy.state.someString = "String from client";
```

These value are accessed on the server side via the Caller property of the Clients hub property:

```csharp
var clientString = Clients.Caller.someString; // String from client
```

Data transformations performed on values at the server, that were originally sent from the client, will be returned to the client in a modified state. For instance, if an integer is incremented on the server, the property will reflect the updated value on the client.

#### Hub Request Context

To access context data, the Hub class defines a Context property, of type HubCallerContext.

Properties:
* ConnectionId - Id of the calling client.
* Headers - Gets the request headers.
* QueryString - Gets the querystring for the request.
* Request - Gets the Microsoft.AspNet.SignalR.IRequest for the current HTTP request.
* RequestCookies - Gets the cookies for the request.
* User - Gets the System.Security.Principal.IPrincipal for the request.

#### Hub Connection Events

The following events are defined as virtual Tasks on the base Hub class, which can be overridden to allow functionality to be executed when the events occur:

* OnConnected() - Executes when a client connects to the hub.
* OnDisconnected(bool stopCalled) - Called when a connection disconnects from the hub gracefully or due to a timeout.
* OnReconnected() - Called when the connection reconnects to this hub instance.

#### Group Management

The same caveats for Groups that apply to **[Persistent Connections](https://github.com/JaimeStill/Reference/wiki/SignalR-Framework-Reference-Persistent-Connections)** also apply to Hubs.

```csharp
public Task Join(string groupName)
{
    return Groups.Add(Context.ConnectionId, groupName);
}

public Task Leave(string groupName)
{
    return Groups.Remove(Context.ConnectionId, groupName);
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