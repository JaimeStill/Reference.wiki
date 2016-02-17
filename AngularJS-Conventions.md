## AngularJS Conventions

### Naming Conventions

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

##### Services

```javascript



```