## [Directive Link Function](https://docs.angularjs.org/api/ng/service/$compile#-link)

> The link function is responsible for registering DOM listeners as well as updating the DOM. It is executed after the template has been cloned. This is where most of the directive logic will be put.

This page will demonstrate using the link function in two of the core directives defined in this solution: the fileUpload directive, and the lineChart directive. For a deep dive on using the link function, refer to the [Creating a Directive that Manipulates the DOM](https://docs.angularjs.org/guide/directive) in the AngularJS Directives guide.

### [fileUpload](https://github.com/JaimeStill/Reference/blob/master/Reference.Web/Scripts/app/core/directives/fileUpload.js)

#### HTML Template for fileUpload Directive**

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

#### uploadOptions Properties
* accept: the value bound to the accept attribute of **\<input type="file" /\>**
* fileSelectText: the value bound to the text value for the file select button
* uploadText: the value bound to the text value for the upload button
* upload: the function to execute when the upload button is clicked

Due to the fact that the **\<input type="file" /\>** HTML element cannot be styled, it is hidden and a proxy button is used in its place. Because of this, the following DOM manipulations need to be made:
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

### [lineChart.js](https://github.com/JaimeStill/Reference/blob/master/Reference.Web/Scripts/app/core/directives/lineChart.js)

#### HTML Template for lineChart Directive

```html
<canvas class="line-canvas"></canvas>
```

The lineChart directive was created to reduce the amount of effort required to build **[Chart.js](http://www.chartjs.org/)** line charts. This directive depends on the **[chartSvc](https://github.com/JaimeStill/Reference/blob/master/Reference.Web/Scripts/app/core/services/chartSvc.js)** and a controller, directive, or service that passes data into the chartSvc via the **updateChart(labels, datasets)** function:

```javascript
updateChart = function (labels, datasets) {
    chartData.data.labels = labels;
    chartData.data.datasets = datasets;
    sharedScope.renderChart();
};

...

randomizeChart = function () {
    var
        labels = [
            'sampleOne', 
            'sampleTwo', 
            'sampleThree', 
            'sampleFour', 
            'sampleFive'
        ],
        datasets = [],
        setLabels = [
            "setOne",
            "setTwo",
            "setThree"
        ],
        fillColors = [
            "rgba(140, 0, 0, 0.2)",
            "rgba(0, 140, 0, 0.2)",
            "rgba(0, 0, 140, 0.2)",
        ],
        strokeColors = [
            "rgba(140, 0, 0, 0.4)",
            "rgba(0, 140, 0, 0.4)",
            "rgba(0, 0, 140, 0.4)"
        ],
        pointColors = [
            "rgba(140, 0, 0, 0.6)",
            "rgba(0, 140, 0, 0.6)",
            "rgba(0, 0, 140, 0.6)"
        ],
        pointStrokeColorsAndHighlightFills = [
            "#800",
            "#080",
            "#008"
        ],
        pointHighlightStrokes = [
            "rgba(100, 0, 0, 1)",
            "rgba(0, 100, 0, 1)",
            "rgba(0, 0, 100, 1)"
        ];

    for (var i = 0; i < 3; i++) {
        var data = [
            Math.floor((Math.random() * 10) + 1),
            Math.floor((Math.random() * 10) + 1),
            Math.floor((Math.random() * 10) + 1),
            Math.floor((Math.random() * 10) + 1),
            Math.floor((Math.random() * 10) + 1)
        ];

        var dataset = {
            label: labels[i],
            fillColor: fillColors[i],
            strokeColor: strokeColors[i],
            pointColor: pointColors[i],
            pointStrokeColor: pointStrokeColorsAndHighlightFills[i],
            pointHighlightFill: pointStrokeColorsAndHighlightFills[i],
            pointHighlightStroke: pointHighlightStrokes[i],
            data: data
        };

        datasets.push(dataset);
    }

    sampleData.samples = [];

    for (var i = 0; i < 5; i++) {
        var sample = {
            name: labels[i],
            setOne: datasets[0].data[i],
            setTwo: datasets[1].data[i],
            setThree: datasets[2].data[i]
        };

        sampleData.samples.push(sample);
    }

    updateChart(labels, datasets);
};
```

The **updateChart** function takes an array of labels and an array of datasets, sets the values of the chartData service model accordingly. Then, the renderChart() function is called from the shared scope (this will be defined in the link function of the lineChart).

The **randomizeChart** function initializes a sample label array, an empty datasets array, and several arrays with values for standard line chart properties. See **[Line Chart](http://www.chartjs.org/docs/#line-chart)** for Chart.js line chart documentation. A for loop is then constructed that iterates 3 times, generates a data array of 5 random whole number values between 1 and 10, initializes a dataset object, then pushes the dataset to the datasets array. The data is then extracted into the sampleData service model so that each label and the data that corresponds to it can be captured and displayed in a table. Finally, the updateChart function is called, passing in the labels and datasets arrays.

The HTML template for the lineChart directive is nothing more than a canvas element. The link function needs to be able to keep track of the canvas 2d context and lineChart objects, and define a mechanism for rendering the chart when when the DOM has been rendered.

```javascript
link: function (scope, element) {
    var canvas = $(element)[0],
        ctx = canvas.getContext('2d'),
        lineChart = null,
        lineChartOptions = {
            scaleGridLineColor: 'rgba(0, 0, 0, .05)',
            responsive: true,
            animation: true
        };

    if (scope.chartHeight) {
        canvas.height = scope.chartHeight;
    }

    scope.shared.renderChart = function () {
        if (lineChart !== undefined && lineChart !== null) {
            lineChart.destroy();
        }

        lineChart = new Chart(ctx).Line(chartSvc.chartData.data, lineChartOptions);
    };
}
```

* The canvas is retrieved from the element object passed into the link function. 
* The 2d context is then extracted from the canvas object and stored in the ctx object. 
* lineChart is initially set to null because the chart has not been rendered yet. 
* lineChartOptions defines some basic properties for the lineChart. 
* If the directive was initialized with a chartHeight attribute, the canvas height is set to the value of the chartHeight property.
* The directive then defines a renderChart function in the sharedScope object defined on the chartSvc.
  * If the lineChart is not undefined or null, destroy the previous chart rendered to the canvas context.
  * Set lineChart to a new line chart by providing the canvas context, the data from the chartData service model defined in chartSvc, and the lineChartOptions defined in the link function.

#### Rendering Chart on Page Load

In order for the chart to load appropriately whenever the page is loaded, the renderChart() function needs to be called from inside of a **[$timeout](https://docs.angularjs.org/api/ng/service/$timeout)** function to ensure the **$digest** cycle completes before you attempt to render the chart.

```javascript
var someCtrl = function ($scope, $timeout, chartSvc) {
    $timeout(function () {
        chartSvc.sharedScope.renderChart();
    });
};

demoApp.controller('someCtrl', someCtrl);
```