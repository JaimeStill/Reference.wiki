## Persistent Connections

### Startup Configuration

```csharp
// Identifies the endpoint where the clients must be
// connected to consume services
app.MapSignalR<EchoConnection>("/realtime/echo");
```

#### Offload SignalR Configurations to a Class File

```csharp
// Startup.cs
public class Startup
{
    public void Configuration(IAppBuilder app)
    {
        SignalRConfig.Setup(app);
    }
}

// SignalRConfig.cs
public class SignalRConfig
{
    public static void Setup(IAppBuilder app)
    {
        app.MapSignalR<EchoConnection>("/realtime/echo");
    }
}
```

### Server-Side Class Definition

```csharp
public class EchoConnection : PersistentConnection
{
    // Use static members to maintain state due to volatility of PersistentConnection
    private static int connections = 0;

    protected override Task OnConnected(IRequest request, string connectionId)
    {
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

```javascript
var connection = $.connection("/realtime/echo");
// This call is asynchronous
connection.start();

// Connection needs to be established before data is sent
connection.start(function () {
    connection.send(/*something*/);
});

// Promise pattern available as well
connection.start().done(function () {
    connection.send(/*something*/);
}).fail(function () {
    alert("Error");
});
```