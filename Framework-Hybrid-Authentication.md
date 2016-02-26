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