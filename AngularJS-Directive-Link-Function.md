## [Directive Link Function](https://docs.angularjs.org/api/ng/service/$compile#-link)

> The link function is responsible for registering DOM listeners as well as updating the DOM. It is executed after the template has been cloned. This is where most of the directive logic will be put.

This page will demonstrate using the link function in two of the core directives defined in this solution: the fileUpload directive, and the lineChart directive. For a deep dive on using the link function, refer to the [Creating a Directive that Manipulates the DOM](https://docs.angularjs.org/guide/directive) in the AngularJS Directives guide.

### [fileUpload](https://github.com/JaimeStill/Reference/blob/master/Reference.Web/Scripts/app/core/directives/fileUpload.js)

**HTML Template for fileUpload Directive**

```html

<div>
  <div ng-hide="loadstate.loading">
    <input type="file" multiple accept="{{upload.accept}}" />
    <div class="btn-group" role="group">
      <input type="button" class="btn btn-primary" value="{{upload.fileSelectText}}" />
      <input type="submit" class="btn btn-success" ng-click="upload.upload()" value="{{upload.uploadText}}" />
    </div>
  </div>
  <div ng-show="loadstate.loading">
    <active-progress-bar></active-progress-bar>
  </div>
</div>

```

The fileUpload directive was created to enable a modular file upload capability across the web application. This directive depends on the **[uploadSvc](https://github.com/JaimeStill/Reference/blob/master/Reference.Web/Scripts/app/core/services/uploadSvc.js)** and a parent controller / directive to provide an uploadOptions object:

```javascript

$scope.uploadOptions = {
    accept: "*/*",
    fileSelectText: "Browse...",
    uploadText: "Upload",
    upload: function () {
        uploadSvc.uploadFiles("/api/files/uploadRecords").finally(function () {
            demoSvc.getRecords();
        });
    }
};

```

**uploadOptions Properties**
* accept: the value bound to the accept attribute of **\<input type="file" /\>
* fileSelectText: the value bound to the text value for the file select button
* uploadText: the value bound to the text value for the upload button
* upload: the function to execute when the upload button is clicked

Due to the fact that the **\<input type="file" /\> HTML element cannot be styled, it is hidden and a proxy button is used in its place. Because of this, the following DOM manipulations need to be made:
* Cause the click event of the proxy button to raise the click event of the file input button
* Update the file collection tracked by the uploadSvc when the file input element changes

This is done using the link function:

```javascript

link: function (scope, element) {
    var fileInput = element.find('input')[0];
    var fileSelect = element.find('input')[1];

    fileSelect.addEventListener('click', function (e) {
        if (fileInput) {
            fileInput.click();
        }
        e.preventDefault();
    }, false);

    fileInput.addEventListener('change', function (e) {
        scope.$apply(scope.updateFiles(e.target.files));
    });
}

```

The element passed into the link function is the root div element from the HTML template for the fileInput directive. The find function returns a collection of the type of element that is being searched. Note that the find function is very rudimentary and does not work with complex selector statements; only element tag types can be searched (a, p, h1, input, etc). The first variable represents the file input element, and the second variable represents the proxy button to be wired to the file input element.

A click event listener is added to the proxy button via the fileSelect variable. When clicked, the file input click is executed via the fileInput variable.

Finally, a change event listener is added to the file input via the fileInput variable. When the state of the file input changes, the pendingFilesModel in the uploadSvc should be updated to reflect the current state of the files pending upload. If you were to purely call 

```javascript
scope.updateFiles(e.target.files));
```

the service model state would not be updated because the event listener executes outside of the AngularJS runtime context. In order for AngularJS to recognize this change, the function call needs to be wrapped in a call to **[scope.$apply](https://docs.angularjs.org/api/ng/type/$rootScope.Scope#$apply)**. For a deep dive, see [Scope Life Cycle](https://docs.angularjs.org/guide/scope#scope-life-cycle), [$digest](https://docs.angularjs.org/api/ng/type/$rootScope.Scope#$digest), and [$watch](https://docs.angularjs.org/api/ng/type/$rootScope.Scope#$watch).