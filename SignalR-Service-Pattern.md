### Currently Editing

## Establishing a SignalR Service Pattern

Rather than having SignalR code scattered throughout multiple services, it would be better to be able to isolate SignalR specific code to a single service. This will demonstrate re-writing the file upload and line chart SignalR functionality into Angular services. 

### Conventions and Patterns

SignalR services should be named in the format {serviceName}Rt.js, where Rt stands for real time.

At the very least, a SignalR service will define the following:
* a private object that represents the hub proxy
* one or more public SignalR server functions
* private SignalR client functions that correspond to the server function that calls it

SignalR services cannot receive any Angular construct that also has the SignalR service injected into it; this would create a circular dependency. Instead, any objects or functions that the service needs to be aware of when executing SignalR functions should be initialized into private objects and functions. This is done through public facing initialize functions.

To determine the objects and functions from dependent Angular constructs that implement the SignalR service, ask the following questions:
* What, if any, objects or functions are needed from the Angular construct that executes the server function?
* What, if any, objects or functions are needed from the Angular construct that is impacted by the client execution function?

Note that not all SignalR services will define both an **initializeServer** and **initializeClient** function.

Given SignalR's promise based architecture, services wrapping SignalR functionality heavily rely on [Angular's $q service](https://github.com/JaimeStill/Reference/wiki/AngularJS-WebAPI-Service). Server methods defined in the service should return a $q promise to allow the caller to execute code whenever the server method has completed.

#### Basic SignalR Service Structure

```javascript
(function () {
    var demoRt = function ($q) {
        // Private
        var
            demoHub = $.connection.demoHub,
            serviceCallback = function () { },
            clientScope = {};

        demoHub.client.demoFunction = function () {
            clientScope.$apply(function () {
                serviceCallback();
            });
        };

        // Public
        var
            send = function () {
                var deferred = $q.defer();

                $.connection.hub.start().done(function () {
                    demoHub.server.send().done(function () {
                        deferred.resolve();
                    });
                });

                return deferred.promise;
            },
            initializeServer = function (serviceFunction) {
                serviceCallback = serviceFunction;
            },
            initializeClient = function (scope) {
                clientScope = scope;
            };

        return {
            send: send,
            initializeServer: initializeServer,
            initializeClient: initializeClient
        };
    };

    demoRt.$inject = ['$q'];
    demoApp.factory('demoRt', demoRt);
}());
```

This is a little more code than the other implementation, but this is a small trade off for separating concerns and streamlining the maintainability of client side SignalR functionality. Now that a convention has been defined, these patterns can be applied to the file upload and line chart components.

### Upload SignalR Service

In order to isolate the SignalR functionality for the file upload component, **demoSvc.getRecords** is needed for client execution. To do this, a fileCallback variable is created, which is assigned a value whenever the **initializeClient** function is called.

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

In **uploadSvc**, whenever a file is uploaded, **uploadRt.send** is executed to alert connected clients that the application state has changed.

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

In **demoSvc**, whenever a file is deleted, **uploadRt.send** is executed to alert connected clients that the application state has changed. Also, **uploadRt.initializeClient** is executed to assign the private **fileCallback** function the value of **demoSvc.getRecords**.

```javascript
// demoSvc.js
var demoSvc = function ($http, $q, uploadRt, toastrSvc) {
    ...
    deleteRecord = function (id) {
        ...
        $http({
            ...
        }).success(function (data) {
            ...
            uploadRt.send().then(function () {
                ...
            });
            ...
        });
        ...
    };
    ...
    uploadRt.initializeClient(getRecords);
    ...
};
``` 

### Chart SignalR Service

In order to isolate the SignalR functionality for the line chart component, the following items are needed:
* Server:
  * chartSvc.updateChart
  * chartSvc.updateSample
* Client:
  * $scope

To do this, **chartCallback**, **sampleCallback**, and **clientScope** are created as private variables, and assigned via the **initializeServer(updateChart, updateSample)** and **initializeClient(scope)** functions. Also, a send function that receives the chart and sample data is defined that calls **ChartHub.Send**, which in turn passes the data to the client **updateChart** method. When **chartHub.client.updateChart** is executed, it wraps the execution of the callbacks into the client scopes **$apply** function to ensure that any affected bindings are updated.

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