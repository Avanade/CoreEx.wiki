## Introduction

_CoreEx_ provides the base capabilities for building business services by _extending_ the core capabilities of .NET.

The _CoreEx_ solution is divided into a number of projects, with `CoreEx` providing the core/shared capabilities, with additional projects enabling other related capabilities that can optionally be included within the final consuming solution.

## Motivation

The motivation for _CoreEx_ is to primarily identify key back-end business services patterns and provide additional capabilities to standardize and simplify the development of these. The intent is that _CoreEx_ is less opinionated about usage and enables opt-in where benefits can be derived. As well as being able to co-exist within a solution that leverages other frameworks, etc.

## Capabilities

The **key** capabilities that _CoreEx_ is looking to address is:

Capability | Description
-|-
Configuration | Extend `IConfiguration` within [`SettingsBase`](../tree/main/src/CoreEx/Configuration/SettingsBase.cs) to enable a more flexible means to get and override configuration values, especially within a microservices environment, where some settings may be shared.
Entities | Provides optional interfaces and classes to aid with the implementation of entities, collections, identifiers, primary and composite keys, ETags, paging, partitioning, tenancy, etc.
Events | Provides a standardized means to define an [event](../tree/main/src/CoreEx/Events/EventData.cs) with properties to support multiple messaging systems and protocols. Plus capabilities to manage the [publishing](../tree/main/src/CoreEx/Events/IEventPublisher.cs) orhcestration, including [formatting](./src/CoreEx/Events/EventDataFormatter.cs), [serialization](./src/CoreEx/Events/IEventSerializer.cs) (including to [CloudEvents](../tree/main/src/CoreEx/Events/CloudEventSerializerBase.cs)), and [sending](../tree/main/src/CoreEx/Events/IEventSender.cs) to the destination messaging system (e.g. [Azure Service Bus](../tree/main/src/CoreEx.Messaging.Azure/ServiceBus/ServiceBusSender.cs)).
HTTP | Provides capabilities to enable extended [typed](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/http-requests?view=aspnetcore-6.0#typed-clients) [`HttpClient`](../tree/main/src/CoreEx/Http/TypedHttpClientBaseT.cs) functionality providing a fluent-style method-chaining to enable the likes of `WithRetry`, `EnsureSuccess` and `ThrowTransientException`, etc. to improve the per invocation experience. Additionally, [`HttpRequestOptions`](../tree/main/src/CoreEx/Http/HttpRequestOptions.cs) enable additional standardized options to be specified per request.
JSON | Whilst .NET recently added [`System.Text.Json`](https://docs.microsoft.com/en-us/dotnet/api/system.text.json) there is still extensive usage of [`Newtonsoft.Json`](https://www.newtonsoft.com/json), and there can be [challenges migrating](https://docs.microsoft.com/en-us/dotnet/standard/serialization/system-text-json-migrate-from-newtonsoft-how-to) from the latter to the former. To aid the transition, and to support each, _CoreEX_ introduces [`IJsonSerializer`](../tree/main/src/CoreEx/Json/IJsonSerializer.cs) which is used almost exclusively within _CoreEx_ to encapsulate usage -  [`CoreEx.Text.Json.JsonSerializer`](../tree/main/src/CoreEx/Text/Json/JsonSerializer.cs) and [`CoreEx.Newtonsoft.Json.JsonSerializer`](../tree/main/src/CoreEx.Newtonsoft/Json/JsonSerializer.cs) implementations are provided.
Localization | To enable a simple and consistent [localization](https://docs.microsoft.com/en-us/dotnet/core/extensions/globalization-and-localization) experience, the [`LText`](../tree/main/src/CoreEx/Localization/LText.cs) struct provides a light-weight wrapper over a [`ITextProvider`](../tree/main/src/CoreEx/Localization/ITextProvider.cs) that implements the string localization replacement. 
Reference data | Provides the base capabilities to implement a standardized and consistent approach to the implementation of reference data via the likes of [`IReferenceData`](../tree/main/src/CoreEx/RefData/IReferenceData.cs) and [`IReferenceDataExtended`](../tree/main/src/CoreEx/RefData/IReferenceDataExtended.cs).
[Web APIs](../Web-APIs) | Provides extended capabilities to build Web APIs, for the likes of [ASP.NET](https://dotnet.microsoft.com/en-us/apps/aspnet/apis) or [HTTP-triggered Azure functions](https://docs.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger). The [WebApi](../tree/main/src/CoreEx/WebApis/WebApi.cs) and [WebApiPublisher](../tree/main/src/CoreEx/WebApis/WebApiPublisher.cs) capabilities within encapsulate the consistent handling of the HTTP request and corresponding response, whilst also providing additional capabilities that are not available out-of-the-box within the .NET runtime.
