## Encapsulating Business Logic

Common functionality and server-side business logic are encapsulated into extension classes. For instance, Entity Framework transactions are defined in a static extension class per object. This way, the DbContext retrieved from the [Owin Context](https://github.com/JaimeStill/Reference/wiki/ASP.NET-MVC-Owin-Middleware) can be extended to call the interaction methods directly.

```csharp

public static class DemoExtensions
{
    public static Task<IEnumerable<SomeEntityModel>> GetSomeEntities(
        this AppDbContext context)
    {
        return Task.Run(() =>
        {
            return context.SomeEntities.Select(x => new SomeEntityModel
            {
                id = x.Id,
                name = x.Name,
                ...
            }).AsEnumerable();
        });
    }
}

```

Now, whenever this data needs to be retrieved, it is neatly defined in one place that only requires the current AppDbContext instance (which has been made available thanks to Owin Middleware):

```csharp

[Route("api/someDomain/getSomeEntities")]
[HttpGet]
public async Task<IEnumerable<SomeEntityModel>> GetSomeEntities()
{
    return await Context.GetSomeEntities();
}

```

View Model classes, such as SomeEntityModel above, can be created so that you can provide features such as computed properties, view models that aggregate data from multiple tables, or just lighter weight versions of the entity model data being retrieved. Here is a more complex example:

```csharp

public static Task<List<EmployeeModel>> GetEmployeeReviewByDepartment(
    this AppDbContext context, int departmentId)
{
    return Task.Run(() =>
    {
        return context.Employees.Include("Reviews").Include("Position")
            .Where(x => x.DepartmentId == departmentId && x.Reviews.Count > 0)
            .Select(x => new EmployeeReviewModel
            {
                id = x.Id,
                name = x.Name,
                position = x.Position.Name,
                averageRating = x.Reviews.Average(y => y.Rating),
                maxRating = x.Reviews.Max(y => y.Rating),
                minRating = x.Reviews.Min(y => y.Rating)
            }).OrderByDescending(x => x.averageRating).AsEnumerable();
    });
}

```

Also, core framework utility logic can be defined in a single location. For instance, the GetOwinContext extension method for a WebAPI HttpRequestMessage.

```csharp

// Reference.Web.Infrastructure.Extensions.UtilityExtensions
public static IOwinContext GetOwinContext(this HttpRequestMessage request)
{
    var context = request.Properties["MS_HttpContext"] as HttpContextWrapper;

    if (context != null)
    {
        return HttpContextBaseExtensions.GetOwinContext(context.Request);
    }

    return null;
}

```