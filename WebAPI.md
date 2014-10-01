**WebAPI**
>
<br>
http://www.asp.net/web-api/overview/formats-and-model-binding/json-and-xml-serialization
<br>
<br>
BY DEFAULT!!!
<br>
Web API provides media-type formatters for both JSON and XML. The framework inserts these formatters into the pipeline by default. Clients can request either JSON or XML in the Accept header of the HTTP request. 
<br>

**WebAPI HTTP Configuration**
>
<br>
http://www.asp.net/web-api/overview/advanced/configuring-aspnet-web-api
<br>
>
```
protected void Application_Start()
        {
            GlobalConfiguration.Configure(config =>
            {
                config.MapHttpAttributeRoutes();
                config.Routes.MapHttpRoute(
                    name: "DefaultApi",
                    routeTemplate: "api/{controller}/{id}",
                    defaults: new { id = RouteParameter.Optional }
                );
                var json = GlobalConfiguration.Configuration.Formatters.JsonFormatter;
                json.UseDataContractJsonSerializer = true;
            });
        }
