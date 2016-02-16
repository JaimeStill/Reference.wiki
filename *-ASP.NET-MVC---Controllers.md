## Controllers

```csharp
public Task<ActionResult> Index()
{
    return Task.Run(() =>
    {
        return (ActionResult)View();
    }
}

public Task<ActionResult> ViewRecord(int id)
{
    return Task.Run(() =>
    {
        return (ActionResult)View(id);
    }
}
```

Each app domain consists of a single controller. Each action result in the controller represents the routing between different segments in the app domain. Minimal action is taken inside of an MVC action. The most it will ever do at a given time is pass primitive data into a view to initialize the state of an app domain segment.