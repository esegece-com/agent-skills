# TsgcReportHTTPEndpoint

namespace: esegece.sgcReports
assembly: esegece.sgcReports.HTML
host: none (model, shared by every host)
delphi: TsgcReportHTTPEndpoint (unit sgcReports_HTTP)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool AutoHook { get; set; }` | `bool` |
| `string BasePath { get; set; }` | `string` |
| `int CacheSize { get; set; }` | `int` |
| `int DefaultDPI { get; set; }` | `int` |
| `bool DesignerEnabled { get; set; }` | `bool` |
| `int MaxDPI { get; set; }` | `int` |
| `int MaxDefinitionSize { get; set; }` | `int` |
| `int MaxParamLength { get; set; }` | `int` |
| `TsgcReportHTTPBeforePrepareEvent OnBeforePrepare { get; set; }` | [TsgcReportHTTPBeforePrepareEvent](../types/TsgcReportHTTPBeforePrepareEvent.md) |
| `TsgcReportHTTPBeforeSaveDefinitionEvent OnBeforeSaveDefinition { get; set; }` | [TsgcReportHTTPBeforeSaveDefinitionEvent](../types/TsgcReportHTTPBeforeSaveDefinitionEvent.md) |
| `TsgcHTTPServer_Base Server { get; set; }` | `TsgcHTTPServer_Base` |

## Methods

| Method | Returns |
| --- | --- |
| `void ClearCache(string aName)` | `void` |
| `TsgcReportEngine FindEngine(string aName)` | `TsgcReportEngine` |
| `bool GetReportParameters(string aName, TsgcStringList aList)` | `bool` |
| `string GetReportPath(string aName)` | `string` |
| `bool HandleRequest(TsgcWSHTTPRequestInfo ARequestInfo, TsgcWSHTTPResponseInfo AResponseInfo)` | `bool` |
| `TsgcReportHTTPResponse HandleRequest(string aMethod, string aPath, string aQuery, byte[] aBody, string aContentType, long aContentLength)` | [TsgcReportHTTPResponse](../types/TsgcReportHTTPResponse.md) |
| `bool HandleRequest(TsgcReportHTTPRequest ARequestInfo, TsgcReportHTTPResponse AResponseInfo)` | `bool` |
| `void RegisterReport(string aName, TsgcReportEngine aEngine)` | `void` |
| `bool TryHandle(TsgcWSHTTPRequestInfo ARequestInfo, TsgcWSHTTPResponseInfo AResponseInfo)` | `bool` |
| `void UnregisterReport(string aName)` | `void` |

