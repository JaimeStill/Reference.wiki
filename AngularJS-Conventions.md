## AngularJS Conventions

### Naming Conventions

Angular Module:

<pre>app.js</pre>

Angular Directive Templates:

<pre>directive-name.html</pre>

Angular Directive JavaScript Files:

<pre>directiveName.js</pre>

Angular Service JavaScript Files:

<pre>serviceSvc.js</pre>

Angular Controllers:

<pre>
// Standalone Controllers
controllerCtrl.js

// Directive Controllers
{directiveName}Ctrl.js
</pre>

### Folder Structure

Angular Module:

<pre>~/Scripts/app/app.js</pre>

Angular Directive Templates:

<pre>~/Content/templates/{app-domain}/{directive-name}.html</pre>

Angular JavaScript Files:

<pre>
// Directives
~/Scripts/app/{appDomain}/directives/{directiveName}.js

// Services
~/Scripts/app/{appDomain}/services/{serviceName}Svc.js
</pre>

![angularfilestructure](https://cloud.githubusercontent.com/assets/14102723/13115518/1323f452-d566-11e5-82ce-6c3f3f19b26f.png)

### [AngularJS Code Structure](http://weblogs.asp.net/dwahlin/structuring-angularjs-code)

The header link for this section directs to Dan Wahlin's blog post on Structuring AngularJS Code. I highly recommend his blog and Pluralsight courses. A lot of what I have learned about JavaScript and AngularJS has come directly from him.

#### [Module](https://docs.angularjs.org/guide/module)

In this framework, only one module is used, because each segment of the app domain is isolated into its own bundle. Whenever an app domain segment is loaded by calling an MVC view, only the relevant directives, services, and libraries are injected into the angular app.

```javascript

var angularApp = angular.module('angularApp', ['external dependencies...']);

```

The module is the only object to ever be declared as a global. Whenever angular components are created throughout the rest of the solution, their creation functions can be directly executed against this global variable.

#### [Services](https://docs.angularjs.org/guide/services)

Services define all of actual data interaction / state management code for the angular app. This functionality should never be defined inside of angular controllers or directives. Rather, controllers and directives should have these services injected to gain access to their functionality and provide appropriate separation of concerns. For more details about Angular services, follow the Services header link.

```javascript

(function () {
    var someSvc = function ($http, $q, otherServices...) {
        var
            someModel = function () {
                var data = {};

                return {
                    data: data
                };
            },
            getSomeModel = function (data) {
                // perform some task
            };

        return {
            someModel: someModel,
            getSomeModel: getSomeModel
        };
    };

    angularApp.$inject = ['$http', '$q', 'otherServices...'];
    angularApp.factory('someSvc', someSvc);    
}());

```

#### [Directives](https://docs.angularjs.org/guide/directive)

Directives essentially function as web components. They consist of two files: an HTML template, and a JavaScript file. Directives can also define their own controller explicitly, though this is not mandatory. This section is designed to demonstrate conventions for defining angular directives. The directives header link will provide a deep dive on Angular directives.

##### Directive Template
```html

<div>
  <h4 ng-bind={{model.name}}></h4>
  <p ng-bind={{model.description></p>
</div>

```

Here, the directive template lets us know that we need to bind to a **name** and **description** property on a model object in the scope of the directive. Before diving into strategies for managing these variables, here is the convention for defining a directive on its own:

```javascript

(function () {
    var someDirective = function () {
        return {
            restrict: 'EA', // Only element or attribute can be used
            replace: true,  // The directive element is replaced by template HTML
            templateUrl: '/Content/templates/demo/some-directive.html',
            scope: {}       // This directive uses an isolated scope
        };
    };

    angularApp.directive('someDirective', someDirective);
}());

```

If the name and description properties are determined by user input, a controller can be created along with the directive to coordinate the two way binding between the view and the directive.

```javascript

(function () {
    var someDirectiveCtrl = function ($scope) {
        // assign a default value to name
        $scope.model.name = 'John';
        
        // assign a default value to description
        $scope.model.description = 'Enter a description';
    };

    someDirectiveCtrl.$inject = ['$scope'];

    var someDirective = function () {
        return {
            restrict: 'EA',
            replace: true,
            templateUrl: '/Content/templates/demo/some-directive.html',
            scope: {},
            controller: someDirectiveCtrl
        };
    };

    angularApp.directive('someDirective', someDirective);
}());

```

If the name and description are data retrieved from a model inside of a service, a controller can be created with the relevant service injected. The scope can then bind to the model on the service.

```javascript

(function () {
    var someDirectiveCtrl = function ($scope, someSvc) {
        $scope.model = someSvc.someModel;

        someSvc.getSomeModel();
    };

    someDirectiveCtrl.$inject = ['$scope', 'someSvc'];

    var someDirective = function () {
        return {
            restrict: 'EA',
            replace: true,
            templateUrl: '/Content/templates/demo/some-directive.html',
            scope: {},
            controller: someDirectiveCtrl
        };
    };

    angularApp.directive('someDirective', someDirective);
}());

```

If the name and description are dependent on a value that is not known until the directive is rendered, the values can be placed directly on the scope attribute in the directive definition.

```javascript

(function () {
    var someDirective = function () {
        return {
            restrict: 'EA',
            replace: true,
            templateUrl: '/Content/templates/demo/some-directive.html',
            scope: {
                model.name: '=',
                model.description: '='
            }
        };
    };

    angularApp.directive('someDirective', someDirective);
}());

```

The variables declared in the scope specify that the value assigned to an attribute on the directive implementation should be assigned to these values on the scope. For instance:

```javascript

(function () {
    var parentCtrl = function ($scope) {
        $scope.name = "Jaime";
        $scope.description = "Busy writing GitHub Wikis";
    };

    parentCtrl.$inject = ['$scope'];
    angularApp.controller('parentCtrl', parentCtrl);
}());

```

```html

<div ng-controller="parentCtrl">
  <some-directive model.name="name" model.description="description"></some-directive>
</div>

```

In the above example, the value of $scope.model.name will equal "Jaime", and the value of $scope.model.description will be "Busy writing GitHub Wikis".