## Integrating SignalR

To help identify where SignalR should be integrated, the following questions should be asked:
* What details about my application need to be maintained in real time?
* Where are these details modified in my application?
* What needs to happen as a result of these modifications?

The following sections will walk through integrating SignalR to enable real time functionality to the file upload and line chart components.

### fileUpload SignalR Integration

For this component, every time files are added or removed from the application, this change should be replicated across all currently connected client sessions. Here are the answers to the questions posed above:
* The files that are uploaded to the application
* When files are uploaded or deleted from the upload service
* Connected clients need to execute the getRecords function defined on the demo service

FileHub SignalR class is defined in the Hubs folder at the web project root.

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

//demoSvc.js
(function () {
    var demoSvc = function ($http, $q, toastrSvc) {
        ...
        deleteRecord = function (id) {
            ...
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