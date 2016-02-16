## [BundleConfig.cs](http://www.asp.net/mvc/overview/performance/bundling-and-minification)

Bundling allows you to combine multiple script files into a single script file. The following outlines the convention used for building bundles.

```csharp

public class BundleConfig
{
    public static void RegisterBundles(BundleCollection bundles)
    {
        bundles.Add(new ScriptBundle("~/bundles/core").Include(
            "~/Scripts/jquery-{version}.js",
            "~/Scripts/jquery.validate*",
            "~/Scripts/modernizr-*",
            "~/Scripts/bootstrap.js",
            "~/Scripts/respond.js",
            "~/Scripts/angular.js",
            "~/Scripts/toastr.js",
            "~/Scripts/app/*.js",
            "~/Scripts/app/core/directives/*.js",
            "~/Scripts/app/core/services/*.js"));

        bundles.Add(new StyleBundle("~/Content/css").Include(
            "~/Content/bootstrap.css",
            "~/Content/toastr.css",
            "~/Content/site.css"));

        bundles.Add(new ScriptBundle("~/bundles/charts").Include(
            "~/Scripts/Chart.Core.js",
            "~/Scripts/Chart.Line.js"));

        bundles.Add(new ScriptBundle("~/bundles/demo").Include(
            "~/Scripts/app/demo/directives/*.js",
            "~/Scripts/app/demo/services/*.js"));
    }
}

```

The bundle constructor takes a string that is used to identify the bundle in the rest of the web app.

* ~/bundles/core: Includes all of the libraries, modules, directives, and services that are used throughout the entire web app.
  * the {version} keyword in the jQuery reference string means that the latest version of jQuery located in the specified directory will be used for this bundle.
  * the \* wildcard specifies to pull all files in the specified directory that match the pattern. For instance, jquery.validate* will pull jquery.validate.js, jquery.validate.unobtrusive.js, jquery.validate-vsdoc.js, etc.
  * \*.js will pull every file in the specified directory that ends in .js.

* ~/Content/css: Includes all of the .css files used for the web app.

* ~/bundles/charts: Represents an external JavaScript library that is not used in every app domain segment of the application.

* ~/bundles/demo: Represents the directives and services that make up an app domain.