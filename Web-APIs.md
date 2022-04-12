## Introduction

The _CoreEx_ [WebApis](../tree/main/src/CoreEx/WebApis) namespace provides provides extended capabilities to build Web APIs, for the likes of [ASP.NET](https://dotnet.microsoft.com/en-us/apps/aspnet/apis) or [HTTP-triggered Azure functions](https://docs.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger). The [WebApi](../tree/main/src/CoreEx/WebApis/WebApi.cs) and [WebApiPublisher](../tree/main/src/CoreEx/WebApis/WebApiPublisher.cs) capabilities within encapsulate the consistent handling of the HTTP request and corresponding response, whilst also providing additional capabilities that are not available out-of-the-box within the .NET runtime.

## Motivation

To standardize, and simplify, the development of JSON-based Web APIs. The key integration patterns currently being addressed are as follows:

Pattern | Description | Capability
-|-|-
Request-response | This represents a real-time request-response, whereby the request is immediately fulfilled (synchronous) with the response representing the result of the request. | [WebApi](#webapi)
Fire-and-forget | This is to enable decoupled asynchronous processing, whereby the request is immediately accepted (queued internally), with a separate internal process that fulfils the request independently of the request. | [WebApiPublish](#webapipublish)

## Limitations

Only JSON-based Web APIs are supported. Where additional or other content types are needed then this library in its current state will not be able to enable, and these Web APIs will need to be implemented in a traditional custom manner.

## WebApi

The [`WebApi`](../tree/main/src/CoreEx/WebApis/WebApi.cs) class should be leveraged as the primary means to enable Web API functionality, it provides methods for HTTP `GET`, `POST`, `PUT` and `DELETE` operations that encapsulates the execution in a standardized manner, providing alternate overloads and options to enable the desired behaviours.

The `WebApi` extends (inherits) [`WebApiBase`](../tree/main/src/CoreEx/WebApis/WebApiBase.cs) that provides the base `RunAsync` method that all other methods invoke to wrap the underlying logic. This handles the following consistently for each request:

- Infers the standard [`WebApiRequestOptions`](../tree/main/src/CoreEx/WebApis/WebApiRequestOptions.cs) from the HTTP request headers and query string (names are configurable).
- Infers the correlation identifier from the HTTP request header (names are configurable).
- Begins a logging scope to include the correlation identifier.
- Invokes the request logic and returns the corresponding [`IActionResult`](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.mvc.iactionresult).
- Handle all exceptions:
    - Where the exception implements [`IExtendedException`](../tree/main/src/CoreEx/Abstractions/IExtendedException.cs) then return `IExtendedException.ToResult()`. Also, where `IExtendedException.ShouldBeLogged` is `true` then a `ILogger.LogError` will occur; some errors, such as `400-BadRequest`, need not be logged as they are not a run-time error per se.
    - Where the exception implements [`IExceptionResult`](../tree/main/src/CoreEx/Abstractions/IExceptionResult.cs) then return `IExceptionResult.ToResult()`. Additionally, a `ILogger.LogCritical` will occur.
    - Invoke the protected `OnUnhandledExceptionAsync` then return resulting `IActionResult` where not `null`.
    - Finally, invoke [`ExceptionResultExtensions.ToUnexpectedResult`](../tree/main/src/CoreEx/Abstractions/ExceptionResultExtensions.cs) to return the unhandled exception as an `IActionResult`. Additionally, a `ILogger.LogCritical` will occur.

### Supported HTTP methods

`WebApi` provides the following per HTTP method; each with varying overloads depending on need. Where a generic `Type` is specified, either `TValue` being the request content body and/or `TResult` being the response body, this signifies that `WebApi` will manage the underlying JSON serialization:

HTTP | Method | Description
-|-|-
`GET` | `GetAsync<TResult>()` | Performs a `GET` operation. 
`POST` | `PostAsync()` <br/> `PostAsync<TValue>()` <br/> `PostAsync<TResult>()` <br/> `Post<TValue, TResult>()` | Performs a `POST` operation.
`PUT` | `PutAsync<TValue>()` <br/> `PutAsync<TValue, TResult>()` | Performs a `PUT` operation.
`DELETE` | `DeleteAsync()` | Performs a `DELETE` operation.
`*` | `RunAsync()` <br/> `RunAsync<TValue>()` | Performs _any_ operation returning an `IActionResult`.

### Request

Where a request contains a content body that contains JSON (content-type of `application/json`) then these methods _can_ (where the `TValue` is defined) perform the deserialization using the appropriate [`IJsonSerailizer`](../tree/main/src/CoreEx/Json/IJsonSerializer.cs). The corresponding [`WebApiRequestOptions`](../tree/main/src/CoreEx/WebApis/WebApiRequestOptions.cs) are also automatically inferred as described above.

### Response
 
Where a `TResult` value is returned then these methods will perform the JSON serialization, using the appropriate `IJsonSerailizer`. This is managed by the underlying [`ValueContentResult.CreateResult`](../tree/main/src/CoreEx/WebApis/ValueContentResult.cs) which additionally performs the following:

Step | Description
-|-
[`PagingResult`](../tree/main/src/CoreEx/Entities/PagingResult.cs) headers | Where response value is [`ICollectionResult`](../tree/main/src/CoreEx/Entities/ICollectionResult.cs) then sets `PagingResult` headers and returns underlying collection (`ICollectionResult.Collection`).
JSON serialization | Serializes the `TResult` value using the `IJsonSerailizer`. Where include or exclude fields were specified within the request query string then these will be applied (`IJsonSerializer.TryApplyFilter`) to the JSON response to limit the requested content.
`ETag` generation | Checks if value implements [`IETag`](../tree/main/src/CoreEx/Entities/IETag.cs), where non-null leave as-is; otherwise, automatically [generate](../tree/main/src/CoreEx/Utility/ETagGenerator.cs) `ETag` hash.
`GET` [`If-Match`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/If-Match) | Where the value/generated `ETag` equals the `GET` request `If-Match` value then return an HTTP status code of `304-NotModified` with no content.
[`ETag`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/ETag) header | Sets the HTTP `ETag` header using either [`IETag.ETag`] or generated hash.
[Status code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) | Sets the response HTTP status code as configured.
[`Location`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Location) | Sets the HTTP `Location` header where specified.

### ASP.NET example

The following demonstrates usage when creating an ASP.NET `Controller`:

``` csharp
[Route("api/employees")]
public class EmployeeController : ControllerBase
{
    private readonly WebApi _webApi;
    private readonly EmployeeService _service;

    public EmployeeController(WebApi webApi, EmployeeService service)
    {
        _webApi = webApi;
        _service = service;
    }

    [HttpGet("{id}", Name = "Get")]
    public Task<IActionResult> GetAsync(Guid id)
        => _webApi.GetAsync(Request, _ => _service.GetEmployeeAsync(id));

    [HttpGet("", Name = "GetAll")]
    public Task<IActionResult> GetAllAsync()
        => _webApi.GetAsync(Request, p => _service.GetAllAsync(p.RequestOptions.Paging));

    [HttpPost("", Name = "Create")]
    public Task<IActionResult> CreateAsync()
        => _webApi.PostAsync<Employee, Employee>(Request, p => _service.AddEmployeeAsync(p.Validate<Employee, EmployeeValidator>()),
           statusCode: HttpStatusCode.Created, locationUri: e => new Uri($"api/employees/{e.Id}", UriKind.RelativeOrAbsolute));
```

### Azure HTTP-triggered Function example

The following demonstrates usage when creating an Azure HTTP-triggered Function:

``` csharp
public class EmployeeFunction
{
    private readonly WebApi _webApi;
    private readonly EmployeeService _service;

    public EmployeeFunction(WebApi webApi, EmployeeService service)
    {
        _webApi = webApi;
        _service = service;
    }

    [FunctionName("Get")]
    public Task<IActionResult> GetAsync([HttpTrigger(AuthorizationLevel.Function, "get", Route = "api/employees/{id}")] HttpRequest request, Guid id)
        => _webApi.GetAsync(request, _ => _service.GetEmployeeAsync(id));

    [FunctionName("GetAll")]
    public Task<IActionResult> GetAllAsync([HttpTrigger(AuthorizationLevel.Function, "get", Route = "api/employees")] HttpRequest request)
    => _webApi.GetAsync(request, p => _service.GetAllAsync(p.RequestOptions.Paging));

    [FunctionName("Create")]
    public Task<IActionResult> CreateAsync([HttpTrigger(AuthorizationLevel.Function, "post", Route = "api/employees")] HttpRequest request)
        => _webApi.PostAsync<Employee, Employee>(request, p => _service.AddEmployeeAsync(p.Validate<Employee, EmployeeValidator>()),
           statusCode: HttpStatusCode.Created, locationUri: e => new Uri($"api/employees/{e.Id}", UriKind.RelativeOrAbsolute));
```

## WebApiPublish

The [`WebApiPublish`](../tree/main/src/CoreEx/WebApis/WebApiPublish.cs) class should be leveraged for fire-and-forget style APIs, where the message is received, validated and then published as an event for out-of-process decoupled processing.

The `WebApiPublish` extends (inherits) [`WebApiBase`](../tree/main/src/CoreEx/WebApis/WebApiBase.cs) that provides the base `RunAsync` method described [above](#WebApi). 

### Supported HTTP methods

A publish should be performed using an HTTP `POST` and as such this is the only HTTP method supported. The `WebApiPublish` provides the following overloads depending on need. Where a generic `Type` is specified, either `TValue` being the request content body and/or `TResult` being the response body, this signifies that `WebApi` will manage the underlying JSON serialization:

HTTP | Method | Description
-|-|-
`POST` | `PublishAsync<TValue>()` | Publish a single message/event with `TValue` being the request content body.
`POST` | `publishAsync<TColl, TItem>()` | Publish zero or more message/event(s) from the `TColl` collection with an item type of `TItem`.

### Request

A request body is mandatory and must be serialized JSON as per the specified generic types.

### Response

The response HTTP status code is `204-Accepted` (default) with no content.

### Azure HTTP-triggered Function example

The following demonstrates usage when creating an Azure HTTP-triggered Function:

``` csharp
public class HttpTriggerQueueVerificationFunction
{
    private readonly WebApiPublisher _webApiPublisher;
    private readonly HrSettings _settings;

    public HttpTriggerQueueVerificationFunction(WebApiPublisher webApiPublisher, HrSettings settings)
    {
        _webApiPublisher = webApiPublisher;
        _settings = settings;
    }

    [FunctionName(nameof(HttpTriggerQueueVerificationFunction))]
    public Task<IActionResult> RunAsync([HttpTrigger(AuthorizationLevel.Function, "post", Route = "employee/verify")] HttpRequest request)
        => _webApiPublisher.PublishAsync<EmployeeVerificationRequest>(request, _settings.VerificationQueueName, p => p.ValidateAsync<EmployeeVerificationRequest, EmployeeVerificationValidator>());
```
