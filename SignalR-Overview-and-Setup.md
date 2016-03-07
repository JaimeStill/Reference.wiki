## [SignalR](http://www.asp.net/signalr)

### Overview

> ASP.NET SignalR is a library for ASP.NET developers that simplifies the process of adding real-time web functionality to applications. Real-time web functionality is the ability to have server code push content to connected clients instantly as it becomes available, rather than having the server wait for a client to request new data.

> **[Introduction to SignalR](https://www.asp.net/signalr/overview/getting-started/introduction-to-signalr)**

Essentially, anytime you want to maintain a common state between multiple clients connected to a web app, SignalR provides a framework for integrating real time functionality while abstracting compatibility issues away from the developer. This provides best case performance and optimization for a web app and allows the developer to focus on the problem SignalR should solve rather than getting mired in the details of implementing the technology.

### Setting Up SignalR in ASP.NET MVC 5

Install the latest SignalR package to the web project.

```powershell
// Reference.Web
Install-Package Microsoft.AspNet.SignalR (2.2.0)
```

By default, SignalR dynamically generates a proxy for making calls between the client and server. It lets the client know how to call any server methods based on any hubs that are defined in the project. The generated proxy does not have to be used, but if it is, a reference to the "signalr/hubs" script file is needed.

```html
<!-- _Layout.cshtml -->
...
@Scripts.Render("~/bundles/core")
<script src="signalr/hubs"></script>
@RenderSection("scripts", required: false)
```

The SignalR JavaScript library needs to be added to the core **ScriptBundle**.

```csharp
// BundleConfig.cs
bundles.Add(new ScriptBundle("~/bundles/core").Include(
    ...
    "~/Scripts/jquery.validate*",
    "~/Scripts/jquery.signalR-{version}.js",
    ...));
```
The MapSignalR extension method needs to be executed in the Startup configuration to define the route that clients will use to connect to hubs and setup additional configuration options. By default, this route is **/signalr**.

```csharp
// Startup.cs
public void Configuration(IAppBuilder app)
{
    app.CreatePerOwinContext(AppDbContext.Create);
    app.CreatePerOwinContext<UserManager>(UserManager.Create);
    app.MapSignalR();
}
```

The convention for storing SignalR Hubs is to place them in a Hubs folder in the web project root.