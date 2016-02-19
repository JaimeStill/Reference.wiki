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

### fileUpload SignalR Integration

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

### lineChart SignalR Integration

Class that represents a Line Chart dataset

```csharp
public class DataSetModel
{
    public string label { get; set; }
    public string fillColor { get; set; }
    public string strokeColor { get; set; }
    public string pointColor { get; set; }
    public string pointStrokeColor { get; set; }
    public string pointHighlightFill { get; set; }
    public string pointHighlightStroke { get; set; }
    public int[] data { get; set; }
}
```

Class that represents table sample data

```csharp
public class SampleDataModel
{
    public string name { get; set; }
    public int setOne { get; set; }
    public int setTwo { get; set; }
    public int setThree { get; set; }
}
```

SignalR ChartHub Class

```csharp
public class ChartHub : Hub
{
    public void Send(
        string[] labels,
        IEnumerable<DataSetModel> datasets,
        IEnumerable<SampleDataModel> samples)
    {
        Clients.Others.updateChart(labels, datasets, samples);
    }
}
```

chartSvc SignalR client to server execution

```javascript
(function () {
    var chartSvc = function () {
        var
            chartHub = $.connection.chartHub,
            ...
            randomizeChart = function () {
                ...
                $.connection.hub.start().done(function () {
                    chartHub.server.send(labels, datasets, sampleData.samples);
                });
                ...
            };
            ...
    };
    ...
}();
```

demoLayout SignalR server to client execution

```javascript
(function () {
    var demoLayoutCtrl = function ($scope, $timeout, chartSvc) {
        var chartHub = $.connection.chartHub;
        ...
        chartHub.client.updateChart = function (labels, datasets, samples) {
            $scope.$apply(function () {
                chartSvc.updateChart(labels, datasets);
                chartSvc.updateSample(samples);
            });
        };
        ...
    };
    ...
}());
```
        
```