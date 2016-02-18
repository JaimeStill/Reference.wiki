## Setting Upload Limits in Web.config

Two settings determine the maximum upload limit size for file uploads in IIS: **maxAllowedContentLength** and **maxRequestLength**.

### [maxAllowedContentLength](https://msdn.microsoft.com/en-us/library/ms689462%28VS.90%29.aspx)

**uint** property that specifies the maximum length of content in a request, expressed in **bytes**. The default value is 30,000,000, with a maximum size of 4,294,967,295. The maximum size is purely determined by the limit of the **[uint](https://msdn.microsoft.com/en-us/library/x0sksh43.aspx)** primitive data type.

### [maxRequestLength](https://msdn.microsoft.com/en-us/library/system.web.configuration.httpruntimesection.maxrequestlength.aspx)

**int** property that specifies the limit for the buffering threshold of the input stream (file upload size), expressed in **kilobytes**. The default value is 4096 KB, with a maximum size of 2,097,151. The maximum size is determined by the limit of the **[int](https://msdn.microsoft.com/en-us/library/5kzh1b5w.aspx)** data type, which is 2,147,483,647 bytes, or 2,097,151 KB.

### Configuration

```xml

<configuration>
  <system.web>
    <httpRuntime maxRequestLength="2097151" targetFramework="4.5.1" />
  </system.web>
  ...
  <system.webServer>
    <security>
      <requestFiltering>
        <requestLimits maxAllowedContentLength="4294967295" />
      </requestFiltering>
    </security>
  </system.webServer>
</configuration>

```