## [Attribute Routing](http://www.asp.net/web-api/overview/web-api-routing-and-actions/attribute-routing-in-web-api-2)

Attribute routing in WebAPI allows very specific routes to be specified for action methods in WebAPI controllers. This way, you aren't limited to the routing conventions established in WebApiConfig.cs. All of the routes that are associated with a specific app domain can be written and logically ordered in a single WebAPI controller.

The header link details the specifics of attribute routing, such as route constraints, optional parameters, and default values.

Without attribute routing, the default route template is:

```csharp
config.Routes.MappHttpRoute(
    name: "DefaultApi",
    routeTemplate: "api/{controller}/{id}",
    defaults: new { id = RouteParameter.Optional }
);
```

The convention I use for WebAPI routes is as follows:

```csharp
[Route("api/{domain}/{segment}/{method}")]
[HttpMethodAttribute]
```

The above convention is substantially easier to define and manage using attribute routing because it is defined directly at the controller method. Collisions are avoided because there is a strict, clearly defined naming convention in place.

Here is an example illustrating an app domain that provides methods for multiple segments:

```csharp

#region Cars

[Route("api/demo/cars/getCars")]
[HttpGet]
public async Task<IEnumerable<CarModel>> GetCars()
{
    return await Context.GetCars();
}

[Route("api/demo/cars/addCar")]
[HttpPost]
public async Task AddCar([FromBody]CarModel car)
{
    await Context.AddCar(car);
}

[Route("api/demo/cars/updateCar")]
[HttpPost]
public async Task UpdateCar([FromBody]CarModel car)
{
    await Context.UpdateCar(car);
}

#endregion

#region Homes

[Route("api/demo/homes/getHomes")]
[HttpGet]
public async Task<IEnumerable<HomeModel>> GetHomes()
{
    return await Context.GetHomes();
}

[Route("api/demo/homes/addHome")]
[HttpPost]
public async Task AddHome([FromBody]HomeModel home)
{
    await Context.AddHome(home);
}

[Route("api/demo/homes/updateHome")]
[HttpPost]
public async Task UpdateHome([FromBody]HomeModel home)
{
    await Context.UpdateHome(home);
}

#endregion

```