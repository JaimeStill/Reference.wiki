## [SignalR](http://www.asp.net/signalr)

```powershell
// Reference.Web
Install-Package Microsoft.AspNet.SignalR
```

```html
<!-- _Layout.cshtml -->
...
@Scripts.Render("~/bundles/core")
<script src="signalr/hubs"></script>
@RenderSection("scripts", required: false)
```

```csharp
// BundleConfig.cs
bundles.Add(new ScriptBundle("~/bundles/core").Include(
    ...
    "~/Scripts/jquery.validate*",
    "~/Scripts/jquery.signalR-{version}.js",
    ...));
```

```csharp
// Startup.cs
public void Configuration(IAppBuilder app)
{
    app.CreatePerOwinContext(AppDbContext.Create);
    app.CreatePerOwinContext<UserManager>(UserManager.Create);
    app.MapSignalR();
}
```

SignalR Hubs stored in Hubs folder in Reference.Web

```csharp
public class FileHub : Hub
{
    public void Send()
    {
        Clients.All.getRecords();
    }
}
```

```javascript
// uploadSvc.js
(function () {
    var
        fileHub = $.connection.fileHub,
        ...
        uploadFiles = function (url) {
            ...
            http({
                ...
            }).success(function (data) {
                ...
                $.connection.hub.start().done(function () {
                    fileHub.server.send();
                });
                ...
            })...;
        };
}());
```

```javascript
// demoSvc.js
(function () {
    var
        fileHub = $.connection.fileHub,
        ...
    fileHub.client.getRecords = function () {
        getRecords();
    };
}());
```