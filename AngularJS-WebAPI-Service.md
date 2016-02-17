## [Angular Services](https://docs.angularjs.org/api/ng#service)

Angular provides several pre-built services as abstractions around common web development tasks (click the header link to see the core Angular services). Two services that are essential to WebAPI interactions are $http and $q.

### [$q](https://docs.angularjs.org/api/ng/service/$q)

> $q is a service that helps you run functions asynchronously, and use their return values (or exceptions) when they are done processing.

Pattern used for writing WebAPI facing services:

```javascript

var runPromise = function () {
    var deferred = $q.defer();

    // Simulate asynchronous task
    setTimeout(function () {
        try {
            // Try some complicated task that return data
            var data = someComplicatedTask();
            deferred.resolve(data);
        } catch (err) {
            deferred.reject(err);
        }
    }, 1500);

    return deferred.promise;
}

```

After invoking the runPromise function, the following callbacks are available based on the result of the promise function:

* .then(function (data) { }
  * Executes if the promise successfully executed
* .error(function (err) { }
  * Executes if an exception was thrown
* .finally(function () { } 
  * Executes after .then and .error regardless of the outcome

### [$http](https://docs.angularjs.org/api/ng/service/$http)

> $http is a service that facilitates communication with a remote HTTP server via the browser's XMLHttpRequest object or via JSONP. $http API is based on the deferred/promise APIs exposed by the $q service.

Basic pattern:

```javascript

$http({
    url: '/api/demo/someApiMethod',
    method: 'GET',
    data: someValue
}).then(function (data) {
    // Perform actions after successful completion
}).error(function (error) {
    // Perform actions if an exception is thrown
}).finally (function () {
    // Perform actions regardless of the outcome
});

```

### Writing a WebAPI Facing Angular Service

The following service will define several functions that make calls to a theoretical WebAPI controller. It covers the most common WebAPI interactions I've come across to this point.

```javascript

(function () {
    var apiSvc = function ($http, $q, someFileSvc) {
        var
            getItems = function () {
                var deferred = $q.defer();

                $http({
                    url: '/api/demo/getItems',
                    method: 'GET'
                }).then(function (data) {
                    deferred.resolve(data);
                }).error(function (error) {
                    deferred.reject(error);
                });

                return deferred.promise;
            },
            getItemById = function (id) {
                var deferred = $q.defer();

                $http({
                    url: '/api/demo/getItem/id',
                    method: 'GET'
                }).then(function (data) {
                    deferred.resolve(data);
                }).error(function (error) {
                    deferred.reject(error);
                });

                return deferred.promise;
            },
            postObject = function (model) {
                var deferred = $q.defer();

                $http({
                    url: '/api/demo/updateObject',
                    method: 'POST',
                    data: model // Complex JavaScript object
                }).then(function () {
                    // Not all WebAPI methods may return a value.
                    // Calling resolve without passing in data
                    // will alert the calling service that the
                    // asynchronous function is complete
                    deferred.resolve();
                }).error(function (error) {
                    deferred.reject(error);
                });

                return deferred.promise;
            },
            postSingleProperty = function (name) {
                var deferred = $q.defer();

                $http({
                    url: '/api/demo/getObjectByName/name',
                    method: 'POST',
                    data: name // primitive string value
                }).then(function (data) {
                    deferred.resolve(data);
                }).error(function (error) {
                    deferred.reject(error);
                });

                return deferred.promise;
            },
            postSeveralProperties = function (name, description) {
                var deferred = $q.defer();

                $http({
                    url: '/api/demo/addObject',
                    method: 'POST',
                    data: { name: name, description: description }
                }).then(function (data) {
                    deferred.resolve(data);
                }).error(function (error) {
                    deferred.reject(error);
                });

                return deferred.promise;
            },
            putFileData = function () {
                var deferred = $q.defer();

                $http({
                    url: '/api/demo/',
                    method: 'PUT',
                    headers: { 'Content-Type': undefined },
                    data: { files: someFileSvc.files },
                    transformRequest: function (data) {
                        var formData = new FormData();

                        for (var i = 0; i < data.files.length; i++) {
                            formData.append("file" + i, data.files[i]);
                        }

                        return formData;
                    }
                }).then(function (data) {
                    deferred.resolve(data);
                }).error(function (error) {
                    deferred.reject(error);
                });

                return deferred.promise;
            };
        return {
            getItems: getItems,
            getItemById: getItemById,
            postObject: postObject,
            postSingleProperty: postSingleProperty,
            postSeveralProperties: postSeveralProperties,
            putFileData: putFileData
        };
    };

    apiSvc.$inject = ['$http', '$q', 'someFileSvc'];
    apiApp.factory('apiSvc', apiSvc);
}());

```

