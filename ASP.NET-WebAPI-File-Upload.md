## [File Uploads in WebAPI](http://www.asp.net/web-api/overview/advanced/sending-html-form-data-part-2)

File uploads using the HTML5 File API requires a bit of setup to get it to work in a manageable way. First, rather than saving the files on the server as random exploded string names, [MultipartFormDataStreamProvider](https://msdn.microsoft.com/en-us/library/system.net.http.multipartformdatastreamprovider%28v=vs.118%29.aspx) has been overloaded to enable files to be uploaded with their original names intact. The uploadFiles function in the [uploadSvc.js](https://github.com/JaimeStill/Reference/blob/master/Reference.Web/Scripts/app/core/services/uploadSvc.js) Angular service demonstrates how to encapsulate files into a FormData object before sending the HTTP request to the WebAPI controller.

```csharp

// Reference.Web.Infrastructure
public class FileNameMultipartFormDataStreamProvider : MultipartFormDataStreamProvider
{
    public FileNameMultipartFormDataStreamProvider(string path) : base(path) { }

    public override string GetLocalFileName(HttpContentHeaders headers)
    {
        if (string.IsNullOrWhiteSpace(headers.ContentDisposition.FileName))
        {
            return "UnknownFileName";
        }
        else
        {
            return headers.ContentDisposition.FileName.GetCleanFileName().Result;
        }
    }
}

```

The GetCleanFileName extension method was defined to encapsulate the process of extracting the filename from a directory path:

```csharp

// Reference.Web.Infrastructure.Extensions.UtilityExtensions
public static Task<string> GetCleanFileName(this string fileName)
{
    return Task.Run(() =>
    {
        var split = fileName.Replace("\"", string.Empty).Split('\\');
        return split[split.Count() - 1];
    });
}

```

Next, an extension method is created for the HttpContent object that reads the FormData data into the FileNameMultipartFormDataStreamProvider object:

```csharp

// Reference.Web.Infrastructure.Extensions.UtilityExtensions
public static async Task<FileNameMultipartFormDataStreamProvider> GetMultipartFormData(
    this HttpContent content, string path)
{
    if (!content.IsMimeMultipartContent())
    {
        throw new HttpResponseException(HttpStatusCode.UnsupportedMediaType);
    }

    if (!Directory.Exists(path))
    {
        Directory.CreateDirectory(path);
    }

    var provider = new FileNameMultipartFormDataStreamProvider(path);

    try
    {
        await content.ReadAsMultipartAsync(provider);
        return provider;
    }
    catch
    {
        throw new HttpResponseException(HttpStatusCode.InternalServerError);
    }
}

```

The last piece of infrastructure that needs to be put in place is providing access to the [HttpServerUtilityBase](https://msdn.microsoft.com/en-us/library/system.web.httpserverutilitybase%28v=vs.110%29.aspx) object defined in the HTTP context. Remember, WebAPI does not provide direct access to the HTTP context, so it needs to be retrieved from the HttpRequestMessage Properties property.

```csharp

public class DemoApiController : ApiController
{
    private HttpServerUtilityBase server;

    public HttpServerUtilityBase Server
    {
        get
        {
            var context = Request.Properties["MS_HttpContext"] as HttpContextWrapper;
            return context.Server;
        }
        private set
        {
            server = value;
        }
    }
    ...
}

```

With this infrastructure in place, files can be uploaded to the web server and retain their original naming. Also, the data retrieved from the provider can be used for additional functionality, saving details about file uploads to the database for example. Here is an action definition that demonstrates how to handle file uploads:

```csharp

[Route("api/files/uploadRecord")]
[HttpPut]
public async Task UploadRecords()
{
    FileNameMultipartFormDataStreamProvider provider = await Request.Content
        .GetMultipartFormData(Server.MapPath("~/Content/Records/"));
    await Context.CreateRecords(provider.FileData);
}

```

The [Server.MapPath(string)](https://msdn.microsoft.com/en-us/library/system.web.httpserverutilitybase.mappath%28v=vs.110%29.aspx) method used in the GetMultipartFormData method above is used to return the physical file path that corresponds to the provided virtual file path on the web server.