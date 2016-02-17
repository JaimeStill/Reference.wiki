## [Controllers](http://www.asp.net/web-api/overview/getting-started-with-aspnet-web-api/tutorial-your-first-web-api)

This section will focus on the conventions used for defining WebAPI controller methods. For a deep dive on the inner workings of WebAPI, refer to the header link above.

As with [ASP.NET MVC controllers](https://github.com/JaimeStill/Reference/wiki/ASP.NET-MVC-Owin-Middleware), objects stored in the Owin Context can be retrieved as public properties on the WebAPI controller. This requires a little more work though, because WebAPI controllers do not directly expose access to the HTTP Context. To do so, a utility extension needs to be created.

```csharp
using Microsoft.Owin;
using System.Web;
using System.Web.Http;
...

// Reference.Web.Infrastructure.Extensions.UtilityExtensions
public static IOwinContext GetOwinContext(this HttpRequestMessage request)
{
    var context = request.Properties["MS_HttpContext"] as HttpContextWrapper;

    if (context != null)
    {
        // Relies on Microsoft.Owin.Host.SystemWeb NuGet Package
        return HttpContextBaseExtensions.GetOwinContext(context.Request);
    }

    return null;
}

```

As indicated above, the HttpcontextBaseExtensions static class that defines the GetOwinContext method is defined in the Microsoft.Owin.Host.SystemWeb assembly.

```csharp

// Assembly Microsoft.Owin.Host.SystemWeb
namespace System.Web
{
    public static class HttpContextBaseExtensions
    {
        public static IOwinContext GetOwinContext(this HttpContextBase context);
        public static IOwinContext GetOwinContext(this HttpRequestBase request);
    }
}

```

With this extension in place, objects can be retrieved via the WebAPI Controller's HttpRequestMessage Request property.

```csharp

public class DemoApiController : ApiController
{
    private AppDbContext context;

    public AppDbContext Context
    {
        get
        {
            return context ?? Request.GetOwinContext().Get<AppDbContext>();
        }
        private set
        {
            context = value;
        }
    }
}

```

Methods defined in WebAPI controllers allow you to receive HTTP requests via AJAX requests from a web client. Data passed through the HTTP request is serialized into CLR objects and can be transformed by the controller method, and optionally return data to the web client, serialized in a format the web client can understand (most often JSON).

Consider a WebAPI controller that allows interactions with a simple entity data type.

```csharp

public class SomeEntity
{
    public int id { get; set; }
    public string name { get; set; }
}

public class DemoApiController : ApiController
{
    private AppDbContext context;

    public AppDbContext Context
    {
        get
        {
            return context ?? Request.GetOwinContext().Get<AppDbContext>();
        }
        private set
        {
            context = value;
        }
    }

    [Route("api/demo/entity/getEntities")]
    [HttpGet]
    public Task<IEnumerable<SomeEntity>> GetEntities()
    {
        return Task.Run(() =>
        {
            return Context.SomeEntities.OrderBy(x => x.name).AsEnumerable();
        });
    }

    [Route("api/demo/entity/updateEntity")]
    [HttpPost]
    public async Task UpdateEntity([FromBody]SomeEntity entity)
    {
        Context.Entry(entity).State = EntityState.Modified;
        await Context.SaveChangesAsync();
    }
}

```

Reference the [demoSvc.js](https://github.com/JaimeStill/Reference/blob/master/Reference.Web/Scripts/app/demo/services/demoSvc.js) file to see how to make WebAPI calls using [Angular's $http service](https://docs.angularjs.org/api/ng/service/$http). Here is an example of the JSON data that might be returned by a call to the GetEntities method:

```javascript

// JSON expanded for better readability
[
{
    id: 1,
    name: "EntityOne"
},
{
    id: 2,
    name: "EntityTwo"
}
]

```

See [DemoApiController](https://github.com/JaimeStill/Reference/blob/master/Reference.Web/Controllers/DemoApiController.cs) for a more advanced demonstration.