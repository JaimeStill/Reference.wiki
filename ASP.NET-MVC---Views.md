## Views

_Layout: Base HTML markup for views that implement the _Layout.cshtml template. Provides common site functionality, a common point of entry for an Angular app, and the CSS / JavaScript bundles that are used throughout the web app.

```html

<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Some Title</title>
  <!-- Bundles expanded into the head of the layout page -->
  @Styles.Render("~/Content/css")
  @Scripts.Render("~/bundles/modernizr")
</head>
<body>
  <!-- global layout strategy -->
  <div class="navbar navbar-invers navbar-fixed-top">
  ...
  </div>
  <!-- point where subsequent view markup is rendered into the layout template -->
  <div class="container body-content" ng-app="referenceApp">
    @RenderBody()
  </div>

  <!-- point where bundles should be loaded on document ready -->
  @Scripts.Render("~/bundles/jquery")
  @Scripts.Render("~/bundles/bootstrap")
  ...
  // any file references made in views in @section scripts { } will be parsed into here
  @RenderSection("scripts", required: false)
</body>
</html>

```

Views: Each HTML view provides the foundation for an Angular app domain segment. Navigation occurs through the app domain MVC controller and is used to setup the angular directives / services that makeup that segment of the app domain.

```csharp

<some-directive></some-directive>

@section scripts {

  // All of the JavaScript bundles that compose the current app domain segment
  // Also includes any external libraries that are not consumed by the entire
  // web app, but rather a specific segment

  @Scripts.Render("~/bundles/charts")
  @Scripts.Render("~/bundles/segment")
}

```

Additionally, ViewModels can be used to initialize scope properties for Angular directives.

```csharp

@model int
<some-directive object-id="@Model"></some-directive>

```