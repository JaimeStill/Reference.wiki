## [Persistent Connections](https://github.com/SignalR/SignalR/wiki/PersistentConnection)

### [Configuration](https://github.com/JaimeStill/Reference/wiki/SignalR-Framework-Reference-Configuration)

```csharp
// Startup.cs or SignalR configuration class
app.MapSignalR<EchoConnection>("/realtime/echo");
```

### Server-Side Class Definition

```csharp
public class EchoConnection : PersistentConnection
{
    // Use static members to maintain state due to volatility of PersistentConnection
    private static int connections = 0;

    protected override Task OnConnected(IRequest request, string connectionId)
    {
        // Additional data can be retrieved from the request
        string user = request.User.Identity.Name;

        // Access data from a cookie
        Cookie cookie;
        var username = request.Cookies.TryGetValue("username", out cookie)
                       ? cookie.Value : connectionId;

        // Access data from the query string
        var name = request.QueryString["username"] ?? connectionId;

        Interlocked.Increment(ref connections);
        Debug.WriteLine("Connections: " + connections);
        return base.OnConnected(request, connectionId);
    }

    protected override Task OnDisconnected(IRequest request, string connectionId)
    {
        Interlocked.Decrement(ref connections);
        Debug.WriteLine("Connections: " + connections);
        return base.OnDisconnected(request, connectionId);
    }

    protected override Task OnReceived(IRequest request, string connectionId, {data})
    {
        // {data} represents any CLR object to be received by the service
        // Similar to arguments received in Web API POST / PUT methods
        return Connection.Broadcast(data);

        // optional string[] parameter of connectionIds to NOT send to
        // in this case, send to all but sender
        return Connection.Broadcast(data, connectionId);

        // Send only to specified connection
        return Connection.Send(connectionId, data);

        // Groups in PersistentConnections
        // Do not need to exist previously, nor do they require additional management
        // Created when the first connection is added, and eliminated when empty
        var args = data.Split(new []{" "}, StringSplitOptions.RemoveEmptyEntries);

        if (args.length == 2 && args[0].ToLower() == "join")
        {
            return Groups.Add(connectionId, args[1]);
        }

        if (args.length == 2 && args[0].ToLower() == "leave")
        {
            return Groups.Remove(connectionId, args[1]);
        }

        // Send information to a group
        int i;
        if ((i = data.IndexOf(":")) > -1)
        {
            var groupName = data.SubString(0, i);
            var message = data.SubString(i + 1);
            return Groups.Send(groupName, message);
        }

        // Send to list of groups
        var groupNames = new [] { "firstGroup", "secondGroup" };
        Groups.Send(groupNames, data);
    }

    // Can also use async / await pattern
    protected override async Task OnConnected(IRequest request, string connectionId)
    {
        await Connection.Broadcast(connectionId + " now online");
    }

    protected override Task OnReconnected(IRequest request, string connectionId)
    {
        
    }

    protected override Task OnRejoiningGroups(IRequest request, string connectionId)
    {
        
    }
}
```

### Client-Side Service Definition

> For full list of connection events: [SignalR JS Client](https://github.com/SignalR/SignalR/wiki/SignalR-JS-client)

```javascript
var connection = $.connection("/realtime/echo");
// This call is asynchronous
connection.start();

// Connection needs to be established before data is sent
connection.start(function () {
    connection.send(/*something*/);
});

// Detect errors on the connection
connection.error(function (err) {
    alert("Error: " + err.message);
});

// Store data in a cookie
var username = prompt("Username:");
document.cookie = "username=" + username;

// Store data in the query string
// SignalR client allows an additional parameter to be specified
// at the point at which the connection is defined.
// Key-Value mappings can be added, either in the form
// of a string, or an object.
var name = prompt("Username:");
var conn = $.connection("/realtime/echo", "username=" + name);
// or
var conn = $.connection("/realtime/echo", { username: name });

// Promise pattern available as well
connection.start().done(function () {
    connection.send(/*something*/);
}).fail(function () {
    alert("Error");
});

// Receive messages from the server
connection.received(function (msg) {
    // Do something with msg
});

// Close the connection
connection.Stop();

// Perform action when connection is detected to be slow or unstable
connection.connectionSlow(fn);

// Invoked when state of the connection changes
connection.stateChanged(fn);

// When a client reconnects after connection has 
// been closed due to timeout or other cause
connection.reconnected(fn);

// Get identifier
var connectionId = connection.id;
```