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
In the uploadFiles function of the uploadSvc, if the Web API call is successful, the Send method on the FileHub is called. 

In the deleteRecord function of the demoSvc, if the Web API call is successful, the Send method on the FileHub is called.

```javascript
// uploadSvc.js
(function () {
    var
        fileHub = $.connection.fileHub,
        ...
        uploadFiles = function (url) {
            ...
            $http({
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
            $http({
                ...
            }).success(function (data) {
                ...
                $.connection.hub.start().done(function () {
                    fileHub.server.send();
                });
                ...
            });
        };
        ...
    };
    ...
}());
```

The SignalR getRecords function is defined in the demoSvc and calls the demoSvc.getRecords() function when executed.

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