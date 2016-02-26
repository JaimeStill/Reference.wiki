### Currently Editing

## Hybrid Authentication

In this framework, Windows authentication is used as to identify who is authenticated to the domain through IIS. Once the current authenticated user has been established, authorization can be managed through a custom database schema similar to Forms Authentication. To do this, the following infrastructure needs to be in place:

* Get the UserPrincipal for a based on the IIdentity object retrieved from IOwinContext.Autentication.User.Identity
* Entity Framework schema that represents the custom authorization infrastructure
* A class that is injected into the IOwinContext that manages and tracks details about the current user
* Custom attributes for managing authorization on ASP.NET MVC and ASP.NET Web API controllers

For a deep dive on authentication, see [Introduction to ASP.NET Identity](http://www.asp.net/identity/overview/getting-started/introduction-to-aspnet-identity).

### Getting the User Principal
The web project relies on the [System.DirectoryServices.AccountManagement](https://msdn.microsoft.com/en-us/library/system.directoryservices.accountmanagement%28v=vs.110%29.aspx) namespace.

> The System.DirectoryServices.AccountManagement namespace provides uniform access and manipulation of user, computer, and group security principals across the multiple principal stores: Active Directory Domain Services (AD DS), Active Directory Lightweight Directory Services (AD LDS), and Machine SAM (MSAM). System.DirectoryServices.AccountManagement manages directory objects independent of the System.DirectoryServices namespace. 

```csharp
// Reference.Web.Infrastructure.Extensions.IdentityExtensions
public static Task<UserPrincipal> GetUserPrincipal(this IIdentity identity)
{
    return Task.Run(() =>
    {
        try
        {
            WindowsIdentity windowsIdentity = identity as WindowsIdentity;
            PrincipalContext context = new PrincipalContext(ContextType.Domain);
            UserPrincipal principal = new UserPrincipal(context);

            if (context != null)
            {
                principal = UserPrincipal.FindByIdentity(context, IdentityType.SamAccountName, windowsIdentity.Name);
            }

            return principal;
        }
        catch
        {
            return null;
        }
    });
}
```

### Entity Framework Authorization Schema

The following details should be persisted in the database to enable authorization for the application framework:

* an AppUser table that retains certain details of the UserPrincipal object
* an AppRole table that defines roles that restrict access to the application a group of users
* an AppUserRole table that associates a user to a role

All of the Entity Framework specific code is encapsulated in the [Reference.Data](https://github.com/JaimeStill/Reference/tree/master/Reference.Data) project, and the tables associated with application authorization is defined in the [Reference.Data.Model.Identity](https://github.com/JaimeStill/Reference/tree/master/Reference.Data/Model/Identity) namespace.

```csharp
public class AppUser
{
    [Key]
    public int Id { get; set; }

    [Required]
    public string SamAccountName { get; set; }

    [Required]
    public string UserPrincipalName { get; set; }

    [Required]
    public Guid UserGuid { get; set; }
}
```

```csharp
public class AppRole
{
    [Key]
    public int Id { get; set; }

    [Required]
    public string Role { get; set; }
}
```

```csharp
public class AppUserRole
{
    [Key]
    public int Id { get; set; }
    public int AppUserId { get; set; }
    public int AppRoleId { get; set; }

    [Required]
    public string Role { get; set; }

    [Required]
    public string Role { get; set; }

    [Required]
    public string Username { get; set; }

    public AppUser AppUser { get; set; }
    public AppRole AppRole { get; set; }
}
```

With this database schema in place, a custom authorization framework can be integrated into the application.

### [UserManager](https://github.com/JaimeStill/Reference/blob/master/Reference.Web/Infrastructure/UserManager.cs)

The UserManager class is used to track the UserPrincipal and AppUser objects, as well as a collection of Roles that the user belongs to, on a per-context basis. It provides a static Create method that returns a UserManager object. This is used to initialize the property values each time the UserManager is created in the Owin context. An Authorize method is also provided that compares an array of strings to the values in the UserRoles collection. If any one of the roles provided is contained in UserRoles, and the CurrentUser and CurrentPrincipal objects are not null, the method returns true.

To see how to integrate the UserManager class into the Owin Middleware pipeline, see [ASP.NET MVC Owin Middleware](https://github.com/JaimeStill/Reference/wiki/ASP.NET-MVC-Owin-Middleware).

```csharp
// Reference.Web.Infrastructure
public class UserManager : IDisposable
{
    public AppUser CurrentUser { get; set; }
    public UserPrincipal CurrentPrincipal { get; set; }
    public List<string> UserRoles { get; set; }

    public static UserManager Create(IdentityFactoryOptions<UserManager> options, 
        IOwinContext context)
    {
        var manager = new UserManager();

        var user = context.Authentication.User.Identity;
        manager.CurrentPrincipal = user.GetUserPrincipal().Result;

        if (manager.CurrentPrincipal != null)
        {
            using (AppDbContext Context = new AppDbContext())
            {
                manager.CurrentUser = manager.CurrentPrincipal
                    .GetAppUser(Context).Result;

                if (manager.CurrentUser != null)
                {
                    manager.UserRoles = Context.AppUserRoles
                        .Where(x => x.AppUserId == manager.CurrentUser.Id)
                        .Select(x => x.AppRole.Role).ToList();
                }
            }
        }

        return manager;
    }

    public bool Authorize(params string[] roles)
    {
        try
        {
            if (CurrentPrincipal == null)
            {
                return false;
            }

            if (CurrentUser == null)
            {
                return false;
            }

            if (UserRoles == null)
            {
                return false;
            }

            if (UserRoles.Count < 1)
            {
                return false;
            }

            foreach (string role in roles)
            {
                if (UserRoles.Contains(role.Trim()))
                {
                    return true;
                }
            }
            
            return false;
        }
        catch
        {
            return false;
        }
    }

    public void Dispose()
    {
        CurrentUser = new AppUser();
        CurrentPrincipal.Dispose();
        UserRoles = new List<string>();
    }
}
```

### [Action Filters](http://www.asp.net/mvc/overview/older-versions-1/controllers-and-routing/understanding-action-filters-cs)

#### [ASP.NET MVC ActionFilterAttribute](https://msdn.microsoft.com/en-us/library/system.web.mvc.actionfilterattribute%28v=vs.118%29.aspx)

Rather than overriding the OnActionExecuting method in each MVC controller and defining some really messy code to manage authorization for that controller, an attribute can be defined that inherits from ActionFilterAttribute that will manage the authorization process regardless of which controller or action method it is used on.

```csharp
// Reference.Web.Infrastructure.Attributes
public class AuthorizeActionAttribute : ActionFilterAttribute
{
    public string Roles { get; set; }
    
    public override void OnActionExecuting(ActionExecutingContext filterContext)
    {
        base.OnActionExecuting(filterContext);

        if (!String.IsNullOrEmpty(Roles))
        {
            var Manager = HttpContext.Current.GetOwinContext().Get<UserManager>();
            var roles = Roles.Split(',');

            if (!Manager.Authorize(roles))
            {
                filterContext.Result = new RedirectResult("/Error/UnauthorizedAccess");
            }
        }
    }
}
```

In this class, a Roles string property is defined that will be populated with the roles allowed to access the resource over which the attribute is specified. Whenever the OnActionExecuting event is executed, the Roles property is passed to string.IsNullOrEmpty. If Roles has a value, the UserManager instance is retrieved from the Owin context. Roles is split by a comma, then passed into the UserManager.Authorize method. If the method returns false, the user is redirected to the Error controller's UnauthorizedAccess view.

Here is an example implementation:

```csharp
[AuthorizeAction(Roles="Admin,Management")]
public class SomeController : Controller
{
    public Task<ActionResult> Index()
    {
        return Task.Run(() =>
        {
            return (ActionResult)View();
        });
    }

    [AuthorizeAction(Roles="Admin")]
    public Task<ActionResult> AdminDashboard()
    {
        return Task.Run(() =>
        {
            return (ActionResult)View();
        });
    }
}
```

In the above example, users assigned to both the Admin and Management roles have access to the controller, but only users assigned to the Admin role have access to the AdminDashboard view.

#### [ASP.NET Web API ActionFilterAttribute](https://msdn.microsoft.com/en-us/library/system.web.http.filters.actionfilterattribute%28v=vs.118%29.aspx)

An authorization attribute is defined for Web API as well to mitigate unauthorized access to Web API methods. Although the ActionFilterAttribute that this attribute inherits from has the same name as the MVC attribute, it is defined in a separate namespace (System.Web.Http.Filters).

```csharp
public class AuthorizeApiAttribute : ActionFilterAttribute
{
    public string Roles { get; set; }

    public override void OnActionExecuting(HttpActionContext actionContext)
    {
        base.OnActionExecuting(actionContext);

        if (!String.IsNullOrEmpty(Roles))
        {
            var Manager = HttpContext.Current.GetOwinContext().Get<UserManager>();
            var roles = Roles.Split(',');

            if (!Manager.Authorize(roles))
            {
                HttpResponseMessage message = new HttpResponseMessage(HttpStatusCode.Redirect);
                message.Headers.Location = actionContext.GetRedirectUrl("/Error/UnauthorizedAccess");
                actionContext.Response = message;
            }
        }
    }
}
```

The above attribute works much in the same way as the MVC controller attribute. The key exception is that, rather than being able to perform a redirect directly, the redirect has to be specified in an HttpResponseMessage. Note that you could also use HttpStatusCode.Unauthorized without the redirect to provide the user the opportunity to input credentials that would authorize access to the resource. In this case, a redirect was preferential to me.

The GetRedirectUrl extension method is defined in the UtilityExtensions static class:

```csharp
// Reference.Web.Infrastructure.Extensions.UtilityExtensions
public static Uri GetRedirectUrl(this HttpActionContext actionContext, string redirect, string protocol = "http://")
{
    var authority = actionContext.Request.RequestUri.Authority;
    return new Uri(transport + authority + redirect);
}
```

Here is an example implementation:

```csharp
[AuthorizeApi(Roles="Admin,Management")]
public class SomeApiController : ApiController
{
    [Route("api/home/getObjects")]
    [HttpGet]
    public async Task<IEnumerable<SomeObject>> GetObjects()
    {
        return await Context.GetSomeObjects();
    }

    [AuthorizeApi(Roles="Admin")]
    [Route("api/home/deleteObject/{id}")]
    [HttpGet]
    public async Task<bool> DeleteObject(int id)
    {
        return await Context.DeleteObject(id);
    }
}
```

In the above example, users assigned to either Admin or Management roles have access to the Web API controller. Both can call the GetObjects method. However, only users assigned to the Admin role have access to the DeleteObject method.