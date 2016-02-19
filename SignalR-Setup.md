### Currently Editing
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

### Establishing a SignalR Service Pattern

#### Chart SignalR Service

Rather than having SignalR code scattered throughout multiple services, it would be better to be able to isolate SignalR specific code to a single service. This will demonstrate re-writing the lineChart SignalR service functionality into its own service.

```javascript
// chartRt.js
(function () {
    var chartRt = function ($q) {
        // Private
        var
            chartHub = $.connection.chartHub,
            chartCallback = function () { },
            sampleCallback = function () { },
            clientScope = {};

        chartHub.client.updateChart = function (labels, datasets, samples) {
            clientScope.$apply(function () {
                chartCallback(labels, datasets);
                sampleCallback(samples);
            });
        };

        // Public
        var
            send = function (labels, dataset, samples) {
                var deferred = $q.defer();

                $.connection.hub.start().done(function () {
                    chartHub.server.send(labels, datasets, samples).done(function () {
                        deferred.resolve();
                    });
                });

                return deferred.promise;
            },
            initializeServer = function (updateChart, updateSample) {
                chartCallback = updateChart;
                sampleCallback = updateSample;
            },
            initializeClient = function (scope) {
                clientScope = scope;
            };

        return {
            send: send,
            initializeServer: intializeServer,
            initializeClient: initializeClient
        };
    };

    chartRt.$inject = ['$q'];
    referenceApp.factory('chartRt', chartRt);
}());
```

Now, in the randomizeChart function in chartSvc, the updateChart and updateSample functions can be passed into the chartRt service via the initializeServer function, then the send method can be called directly from chartRt:

```javascript
randomizeChart = function () {
    ...
    chartRt.initializeServer(updateChart, updateSample);
    chartRt.send(labels, datasets, sampleData.samples).then(function () {
        toastrSvc.alertSuccess("chartHub.server.send");
    });
    ...
};
```

In the demoLayoutCtrl of the demoLayout directive, the directive scope can be passed into the chartRt service using the initializeClient function. This enables scope.$apply to be called inside of the client execution function:

```javascript
var demoLayoutCtrl = function ($scope, $timeout, chartSvc, chartRt) {
    ...
    chartRt.initializeClient($scope);
    ...
};
```

This is a little more code than the other implementation, but this is a small trade off for separating concerns and streamlining the maintainability of client side SignalR functionality.

#### Upload SignalR Service

```javascript
(function () {
    var uploadRt = function ($q) {
        // Private
        var
            fileHub = $.connection.fileHub,
            fileCallback = function () { };

        fileHub.client.getRecords = function () {
            fileCallback();
        };

        // Public
        var
            send = function () {
                var deferred = $q.defer();

                $.connection.hub.start().done(function () {
                    fileHub.server.send().done(function () {
                        deferred.resolve();
                    });
                });

                return deferred.promise;
            },
            initializeClient = function (getRecords) {
                fileCallback = getRecords;
            };
        return {
            send: send,
            initializeClient: initializeClient
        };
    };

    uploadRt.$inject = ['$q'];
    referenceApp.factory('uploadRt', uploadRt);
}());
```

```javascript
var uploadSvc = function ($http, $q, uploadRt, toastrSvc) {
    var
        ...
        uploadFiles = function (url) {
            ...
            $http({
                ...
            }).success(function (data) {
                ...
                uploadRt.send().then(function () {
                    toastrSvc.alertSuccess("fileHub.server.send");
                });
                ...
            })...;
            ...
        };
        ...
    };
    ...
};
```

```javascript
// demoSvc.js
var demoSvc = function ($http, $q, uploadRt, toastrSvc) {
    ...
    uploadRt.initializeClient(getRecords);
    ...
};
``` 