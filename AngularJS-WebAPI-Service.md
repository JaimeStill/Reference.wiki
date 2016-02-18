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
                    url: '/api/demo/getItem/' + id,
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
            postSingleProperty = function (id) {
                var deferred = $q.defer();

                $http({
                    url: '/api/demo/getObjectById',
                    method: 'POST',
                    data: id // primitive string value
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
                    url: '/api/demo/addItem',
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
                    url: '/api/demo/uploadFiles',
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

#### getItems()

This is one of the most simple WebAPI methods. This corresponds to a GET method on the WebAPI controller that retrieves some data, most commonly a collection of items from the database. Here is what the WebAPI controller method would look like:

```csharp

[Route("api/demo/getItems")]
[HttpGet]
public async Task<IEnumerable<ItemModel>> GetItems
{
    return await Context.GetItems();
}

```

Calling the method from an Angular controller and assigning the result to the scope:

```javascript

(function () {
    var someCtrl = function ($scope, apiSvc) {
        apiSvc.getItems().then(function (data) {
            $scope.model = data;
        }).error(function (error) {
            // alert the user that an error occurred
        });
    };

    apiApp.controller('someCtrl', someCtrl);
}());

```

#### getItemById(), postObject(), postSingleProperty(), and postSeveralProperties()

These four examples are provided to demonstrate the different ways of sending data to WebAPI methods.

**getItemById()** would send id as a string to the WebAPI controller using the **GET** method. id would be serialized into an int based on the following method signature:

```csharp

[Route("api/demo/getItemById/{id}")]
[HttpGet]
public async Task<ItemModel> GetItemById(int id)
{
    // As long as the id property provided can be parsed
    // to an integer, the route will match
}

```

**postObject()** would send a complex object in the body of the HTTP request to the WebAPI controller using the **POST** method. Assuming the object passed in has a **id**, **name**, and **description** property, the following code would demonstrate the WebAPI controller method associated with the function:

```csharp

public class ItemModel
{
    public int id { get; set; }
    public string name { get; set; }
    public string description { get; set; }
}

...

[Route("api/demo/updateObject")]
[HttpPost]
public async Task UpdateObject([FromBody]ItemModel item)
{
    // update some object based on the item provided
}

```

**postSingleProperty()** would send a primitive string object in the body of an HTTP request to the WebAPI controller using the **POST** method. The string would then be serialized into an integer when retrieved from the body in the argument of the following WebAPI controller method:

```csharp

[Route("api/demo/getObjectById")]
[HttpPost]
public async Task<ItemModel> GetObjectById([FromBody]int id)
{
    // retrieve and return the ItemModel
}

```

**postSeveralProperties()** works similar to **postObject()**, except a single object may not be available to pass into the function, but rather multiple properties. In this case, an anonymous object is constructed in the data property of the $http object. In the WebAPI controller method, only the properties that can be serialized into the receiving class will be available to the object passed into the method argument:

```csharp

public class ItemModel
{
    public int id { get; set; }
    public string name { get; set; }
    public string description { get; set; }
}

...

[Route("api/demo/addItem")]
[HttpPost]
public async Task AddItem([FromBody]ItemModel item)
{
    // Do something with the item
}

```

In the above WebAPI controller method, only the **name** and **description** properties will have values because the anonymous object passed in the HTTP request only defines a name and description property. Both can serialize into a string, so they will be available on the object.

#### putFileData()

This is the most complex type of request that will be made. The **headers** property specifies the content-type as **undefined** so that whenever the request is received by the server, it will check the contents of the request and determine the content-type it contains. The data property is set to an object with a files property that is assigned a value from some service that tracks the files that are being uploaded from an **\<input type="file" /\>** element. The transformRequest property is a function that receives the data object. It initializes a new HTML5 [FormData](https://developer.mozilla.org/en-US/docs/Web/API/FormData) object, iterates through all of the files stored in the the data object, appends them to the FormData object, then returns the FormData object when complete.

The WebAPI implementation for receiving this request is outlined in [ASP.NET WebAPI File Upload](https://github.com/JaimeStill/Reference/wiki/ASP.NET-WebAPI-File-Upload).