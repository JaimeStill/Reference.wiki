## [Code First Setup](https://msdn.microsoft.com/en-us/data/jj193542)

Because the Data Access layer does not inherently have anything to do with the web application, I prefer to keep it separated into it's own project in my solution. In this framework, **[Reference.Data](https://github.com/JaimeStill/Reference/tree/master/Reference.Data)** refers to the Entity Framework project.

Before beginning, you need to make sure that Entity Framework is installed to the project. This is done from the Package Manager Console (or through the GUI using **Manage NuGet Packages...** by right-clicking the project).

```powershell
// Install to both Reference.Data and Reference.Web
Install-Package Entity-Framework
```

With this in place, the database schema can start to be built using C# classes. This will just be a simple demonstration to capture conventions used, but you can refer to the header link for a deep dive on Code First.

All of the schema tables are stored in a Models folder, then separated further by app domain / function. In this solution, there is a Demo folder and an Identity folder. The classes in the identity folder provide a great example of setting up two tables linked by a join table.

```csharp
public class AppRole
{
    [Key]
    public int Id { get; set; }

    [Required]
    public string Role { get; set; }
}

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

public class AppUserRole
{
    [Key]
    public int Id { get; set; }
    public int AppUserId { get; set; }
    public int AppRoleId { get; set; }

    public AppUser AppUser { get; set; }
    public AppRole AppRole { get; set; }
}
```

Note that the **[Key]** annotation is not really needed because, by convention, code first will automatically set an int named Id as the primary key for an entity. Also, the **AppUserId** and **AppRoleId** properties of **AppUserRole** are automatically setup as foreign keys for their associated entities. The **AppUser** and **AppRole** objects are navigation properties.

A class that inherits from **DbContext** is needed to provide an interface between SQL Server and the .NET Framework.

```csharp
public class AppDbContext : DbContext
{
    public AppDbContext() : base("DefaultConnection") { }

    public DbSet<AppUser> AppUsers { get; set; }
    public DbSet<AppRole> AppRoles { get; set; }
    public DbSet<AppUserRole> AppUserRoles { get; set; }

    public DbSet<Record> Records { get; set; }
}
```

The constructor passes in a string specifying that a connectionString named DefaultConnection provides the SQL Server connection data associated with this context.

```xml
<configuration>
  <connectionStrings>
    <add name="DefaultConnection" 
        connectionString="Data Source=(localdb)\ProjectsV12;Initial Catalog=ReferenceDB;
        MultipleActiveResultSets=True" providerName="System.Data.SqlClient" />
  </connectionStrings>
</configuration>
```

Once this infrastructure is in place, Migrations can be enabled for this project, an initial migration can be added, and the database can be updated. See **[Code First Migrations](https://msdn.microsoft.com/en-us/data/jj591621)** for a deep dive.

```powershell
// Reference.Data
Enable-Migrations
Add-Migration initial
Update-Database
```

**Enable-Migrations** will create a Migrations folder that contains a Configuration class.

```csharp
internal sealed class Configuration : DbMigrationsConfiguration<Reference.Data.AppDbContext>
{
    public Configuration()
    {
        AutomaticMigrationsEnabled = false;
    }

    protected override void Seed(Reference.Data.AppDbContext context)
    {
        // This method will be called after migrating to the latest version

        // You can use the DbSet<T>.AddOrUpdate() helper extension method
        // to avoid creating duplicate seed data. E.g.
        //
        // context.People.AddOrUpdate(
        //  p => p.FullName,
        //  new Person { FullName = "Andrew Peters" },
        //  new Person { FullName = "Brice Lambson" },
        //  new Person { FullName = "Rowan Miller" }
        // );
    }
}
```

When the **Add-Migration initial** command is executed, a migrations class is created in the format of {datetime}_{name}.cs. It contains two methods that are used to track the state of the entity model at the time the migration was generated. The **Up** method provides **[Fluent API](https://msdn.microsoft.com/en-us/data/jj591617)** code for updating the database from the state it was in before the migration to the state of the entity model after the migration. The **Down** method provides Fluent API code for reverting the database to the state it was in before the migration was applied. This is done when the **Remove-Migration** command is executed, which will undo the last migration that was applied.

```csharp
// 201602091729237_Identity.cs
public partial class Identity : DbMigration
{
    public override void Up()
    {
        CreateTable(
            "dbo.AppRoles",
            c => new
                {
                    Id = c.Int(nullable: false, identity: true),
                    Role = c.String(nullable: false),
                })
            .PrimaryKey(t => t.Id);

        CreateTable(
            "dbo.AppUserRoles",
            c => new
                {
                    Id = c.Int(nullable: false, identity: true),
                    AppUserId = c.Int(nullable: false),
                    AppRoleId = c.Int(nullable: false),
                })
            .PrimaryKey(t => t.Id)
            .ForeignKey("dbo.AppRoles", t => t.AppRoleId)
            .ForeignKey("dbo.AppUsers", t => t.AppUserId)
            .Index(t => t.AppUserId)
            .Index(t => t.AppRoleId);

        CreateTable(
            "dbo.AppUsers",
            c => new
                {
                    Id = c.Int(nullable: false, identity: true),
                    SamAccountName = c.String(nullable: false),
                    UserPrincipalName = c.String(nullable: false),
                    UserGuid = c.Guid(nullable: false),
                })
            .PrimaryKey(t => t.Id);
    }

    public override Down()
    {
        DropForeignKey("dbo.AppUserRoles", "AppUserId", "dbo.AppUsers");
        DropForeignKey("dbo.AppUserRoles", "AppRoleId", "dbo.AppRoles");
        DropIndex("dbo.AppUserRoles", new[] { "AppRoleId" });
        DropIndex("dbo.AppUserRoles", new[] { "AppUserId" });
        DropTable("dbo.AppUsers");
        DropTable("dbo.AppUserRoles");
        DropTable("dbo.AppRoles");
    }
}
```

When the **Update-Database** command is executed and the database does not yet exist, Entity Framework will start at the first migration, execute the **Up()** method, then move to the next migration until complete. As each migration updates the database, a **dbo._MigrationHistory** table gets updated with the MigrationId (name of the migration file), ContextKey (fully qualified namespacing of the Configuration file, Reference.Data.Migrations.Configuration in this case), Model, and ProductVersion (version of EntityFramework being used at the time the migration is applied).

When the **Update-Database** command is executed and the database already exists, Entity Framework will check to see the last migration that was applied, and execute any subsequent migrations that remain.