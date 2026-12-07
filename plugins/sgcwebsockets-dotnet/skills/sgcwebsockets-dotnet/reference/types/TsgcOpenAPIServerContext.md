# TsgcOpenAPIServerContext

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `List<string> PathParams { get; }` | `List<string>` |
| `List<string> QueryParams { get; }` | `List<string>` |
| `TsgcHTTPRequest Request { get; }` | `TsgcHTTPRequest` |
| `TsgcHTTPResponse Response { get; }` | `TsgcHTTPResponse` |
| `int ValidationStatusCode { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `JsonDocument BodyAsJSON()` | `JsonDocument` |
| `string BodyAsString()` | `string` |
| `string CookieValue(string aName)` | `string` |
| `bool HasCookie(string aName)` | `bool` |
| `bool HasHeader(string aName)` | `bool` |
| `string HeaderValue(string aName)` | `string` |
| `long PathParamAsInteger(string aName)` | `long` |
| `string PathParamAsString(string aName)` | `string` |
| `bool QueryParamAsBoolean(string aName, bool aDefault)` | `bool` |
| `long QueryParamAsInteger(string aName, long aDefault)` | `long` |
| `string QueryParamAsString(string aName, string aDefault)` | `string` |
| `void QueryParamDeepValues(string aName, List<string> aValues)` | `void` |
| `void QueryParamValues(string aName, List<string> aValues)` | `void` |
| `void RespondError(int aCode, string aMessage)` | `void` |
| `void RespondError(int aCode, string aTitle, string aDetail)` | `void` |
| `void RespondJSON(int aCode, string aContent)` | `void` |

