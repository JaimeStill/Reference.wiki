## Startup Configuration

### Configuration Parameters

<hr />

**TransportConnectionTimeout**: TimeSpan that specifies the length of time a client is to allow for the connection to be made using a transport, before falling back to another with inferior features or before the connection fails.

**default**: 5 seconds

<hr />

**ConnectionTimeout**: TimeSpan that specifies length of time for which a connection must remain open and inactive before a timeout occurs.

**default**: 110 seconds

<hr />

**DisconnectTimeout**: Length of time from when a connection is closed until the **disconnect()** event is fired.

**default**: 30 seconds

<hr />

**KeepAlive**: Nullable TimeSpan specifies length of time between messages sent to the server indicating the client remains active. Can be disabled by setting null. Cannot enter a value smaller than 2 seconds, nor greater than 1/3rd the value of **DisconnectTimeout**.

**default**: 10 seconds

<hr />

**DefaultMessageBufferSize**: Integer indicating size of the message buffer for a specific signal (connection, groups, users, and so on).

**default**: 1,000

<hr />

**LongPollDelay**: TimeSpan that allows a specified length of time a client must wait before opening a new long polling connection after having sent data to the server.

**default**: 0

<hr />

### Configuration

```csharp
// SignalR Configuration Parameters
GlobalHost.Configuration.DisconnectTimeout = TimeSpan.FromSeconds(30);

// Identifies the persistent connection endpoint 
// where the clients must be connected to consume services
app.MapSignalR<EchoConnection>("/realtime/echo");

// Map the access to hubs url at default "/signalr"
app.MapSignalR();

// Map access to hubs at modified URL with
// alternate configuration details
app.MapSignalR("/realtime", new HubConfiguration());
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