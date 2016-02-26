## [Owin Middleware](http://www.asp.net/aspnet/overview/owin-and-katana/an-overview-of-project-katana)

In this web app framework, I'm using Windows authentication, but I would also like to be able to correlate Windows Identity information with information in my database, such as extended user information, roles that the user belongs to, etc. Rather than stringing all of these interactions throughout the web application, I wrote middleware to allow the following tasks to be completed in a single location, once per Owin Context:

* Keep track of the Database User record
* Keep track of the Active Directory UserPrinicpal object
* Keep track of the Roles the user is associated with
* Provide a means for Authentication in Controllers

Also, to mitigate the amount of connections made to the database via the EntityFramework DbContext object, a single instance of the AppDbContext object has been provided per Owin Context.

To add middleware to the Owin Context, a startup file is needed. For more information on Owin Middleware, click the header link above.

### Startup.cs

```csharp

using Microsoft.Owin;
using Owin;
using Reference.Data;
using Reference.Web.Infrastructure;
[assembly: OwinStartup(typeof(Reference.Web.Startup))]
...
public class Startup
{
    public void Configuration(IAppBuilder app)
    {
        app.CreatePerOwinContext(AppDbContext.Create);
        app.CreatePerOwinContext<UserManager>(UserManager.Create);
    }
}

```

### AppDbContext.cs

```csharp

public class AppDbContext : DbContext
{
    // Func<AppDbContext> delegate
    // executed by app.CreatePerOwinContext(AppDbContext.Create)
    public static AppDbContext Create()
    {
        return new AppDbContext();
    }
}

```

### UserManager.cs

```csharp

using Microsoft.AspNet.Identity.Owin;
using Microsoft.Owin;
using Reference.Data;
using Reference.Data.Model.Identity;
using Reference.Web.Infrastructure.Extensions;
using System;
using System.Collections.Generic;
using System.DirectoryServices.AccountManagement;
using System.Linq;
...
public class UserManager : IDisposable // Owin Middleware must implement IDisposable
{
    public AppUser CurrentUser { get; set; }
    public UserPrincipal CurrentPrincipal { get; set; }
    public List<string> UserRoles { get; set; }

    // Func<IdentityFactoryOptions<UserManager>, IOwinContext, UserManager> delegate 
    // called by app.CreatePerOwinContext<UserManager>(UserManager.Create);
    public static UserManager Create(IdentityFactoryOptions<UserManager> options, 
        IOwinContext context)
    {
        var manager = new UserManager();

        var user = context.Authentication.User.Identity;

        // see Reference.Web.Infrastructure.Extensions.IdentityExtensions
        // .GetUserPrincipal(this IIdentity identity)
        manager.CurrentPrincipal = user.GetUserPrincipal().Result;
        
        if (manager.CurrentPrincipal != null)
        {
            using (AppDbContext Context = new AppDbContext())
            {
                // see IdentityExtensions
                // .GetAppUser(this UserPrincipal user, AppDbContext context)
                manager.CurrentUser = 
                    manager.CurrentPrincipal.GetAppUser(Context).Result;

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

    public bool Authenticate(params string[] roles)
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

### Example
The following shows how to retrieve and use objects stored per Owin Context

```csharp

using Microsoft.AspNet.Identity.Owin;
...
public class HomeController : Controller
{
    private AppDbContext context;
    private UserManager manager;

    public AppDbContext Context
    {
        get
        {
            return context ?? HttpContext.GetOwinContext().Get<AppDbContext>();
        }
        private set
        {
            context = value;
        }
    }

    public UserManager Manager
    {
        get
        {
            return manager ?? HttpContext.GetOwinContext().Get<UserManager>();
        }
        private set
        {
            context = value;
        }
    }

    public async Task<ActionResult> Index()
    {
        // AppDbContext from Owin Context
        return View(await Context.GetIndexViewModel());
    }

    // Controller level Role Based Access using UserManager from Owin Context
    protected override void OnAuthorization(AuthorizationContext filterContext)
    {
        base.OnAuthorization(filterContext);

        if (!Manager.Authenticate("Administrator"))
        {
            filterContext.Result = new RedirectResult("/Error/UnauthorizedAccess");
        }
    }
}

```