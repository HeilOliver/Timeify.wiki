The controllers used for the individual rest APIs are all derived from the Mvc controller class. 
They are also provided with the attributes "[ApiController]" which generates default responses for errors and other api related responses.

Furthermore the controllers are provided with the attributes for the respective API route. 

```C#
[ApiController]
[Route("api/[controller]")]
public class JobController : Controller
```

The routers are divided into functional groups and thus reflect a domain-specific grouping.

Any API methode uses an atribute to distinct between different HTTP request types. This HTTP types are related to what this methode is doing.
* `[HttpPut]` For creating new resources on the API
* `[HttpPost]` For updateing data and sending data to the API
* `[HttpGet]` For getting data from the API
* `[HttpDelete]` For deleting resources from the API

If possible, the JSON Body variant was selected for parameter transfer. 
This means that the parameter is not sent via HTTP parameters ("example?par1=20,par2=30") instead it is sent as a JSON object in the HTTP body.

As a response, an `IActionResult` can be found for all API methods. In addition to the HTTP status code, the Action Result contains a JSON body which contains further information such as errors. 

In order for Swagger to display the response types, there is an attribute required which specifies the respective return type. 
`[ProducesResponseType(typeof(ReturnType), StatusCodes.Status200OK)]`

