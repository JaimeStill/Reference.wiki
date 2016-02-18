## [Scope Events](https://docs.angularjs.org/guide/scope#scope-events-propagation)

Events can be declared on a scope using the **[$emit](https://docs.angularjs.org/api/ng/type/$rootScope.Scope#$emit)** or **[$broadcast](https://docs.angularjs.org/api/ng/type/$rootScope.Scope#$broadcast)** functions. Events called from the $emit function propagate upward in the DOM, whereas events called from the $broadcast function propagate downward.

In this framework, the **[tabNav](https://github.com/JaimeStill/Reference/blob/master/Reference.Web/Scripts/app/core/directives/tabNav.js)** and **[tabAnchor](https://github.com/JaimeStill/Reference/blob/master/Reference.Web/Scripts/app/core/directives/tabAnchor.js)** directives have been created to simplify the implementation of bootstrap tab navigation.

The **tabAnchor** directive defines a **tabNavigation** and a **tabShown** event in its link function:

```javascript
link: function (scope, element) {
    $(element).click(function (e) {
        e.preventDefault();
        $(this).tab('show');
        scope.$emit('tabNavigation', scope.anchorId);
    });

    $(element).on('shown.bs.tab', function (e) {
        scope.$emit('tabShown', scope.anchorId);
    });
}
```

* When the **click** event executes for the anchor, the tabNavigation event is executed and the anchorId for the anchor is passed along with it.

* When the **shown.bs.tab** bootstrap event executes, the tabShown event is executed and the anchorId for the anchor is passed along with it.

* The anchorId is passed with the events so that the scope that is subscribed can take action conditionally based on the value of the anchorId.

The **tabNav** directive uses the link function to initialize the initial state of the tabs:

```javascript
link: function (scope, element) {
    var initializeTabs = function () {
        $(element).find('a:first').tab('show');
        scope.$emit('tabNavigation', Number($(element).find('a:first')[0].hash[1]));
    };

    $timeout(function () {
        if ($(element).find('a:first').length > 0 {
            initializeTabs();
        } else {
            $timeout(function () {
                if ($(element).find('a:first').length > 0 {
                    initializeTabs();
                } else {
                    $timeout(function () {
                        if ($(element).find('a:first').length > 0) {
                            initializeTabs();
                        }
                    }, 200);
            }, 300);
        }
    });
}
```

* The **initializeTabs** function finds the first anchor that is a child of the root element in the tab-nav.html template as a jQuery object, and executes the bootstrap **.tab('show')** function.
* tabNav then emits the **tabNavigation** event and also passes along the anchorId of the first anchor.
* The $timeout cascade below the initializeTabs definition is meant to ensure that the DOM is loaded before calling initializeTabs.
  * The first $timeout instance executes without a set delay.
  * If the anchor isn't found in the first $timeout execution, another $timeout executes, but also imposes an additional 300ms pause before attempting to find the anchor element.
  * If the anchor isn't found in the second $timeout execution, another $timeout executes, but imposes an additional 200ms delay on top of the already waited 300ms delay before attempting to find the anchor element.
  * If initializeTabs is never called, the page will still run like normal, the user will just have to click the initial tab manually when the page loads.
    * This has never occurred in testing.

The **[demoLayout](https://github.com/JaimeStill/Reference/blob/master/Reference.Web/Scripts/app/demo/directives/demoLayout.js)** directive subscribes to the **tabShown** event so that when the chart tab is clicked, it can render the chart.

```javascript
$scope.$on('tabShown', function (e, anchorId) {
    $timeout(function () {
        if (anchorId == 1) {
            chartSvc.sharedScope.renderChart();
        }
    });
});
```