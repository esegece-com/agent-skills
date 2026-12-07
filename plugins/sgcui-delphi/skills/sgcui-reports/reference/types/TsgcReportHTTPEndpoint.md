# TsgcReportHTTPEndpoint

kind: class
unit: sgcReports_HTTP

## Properties

| Delphi | Type |
| --- | --- |
| `Server: TsgcHTTPServer_Base` | `TsgcHTTPServer_Base` |
| `BasePath: string` | `string` |
| `CacheSize: Integer` | `Integer` |
| `MaxParamLength: Integer` | `Integer` |
| `DefaultDPI: Integer` | `Integer` |
| `MaxDPI: Integer` | `Integer` |
| `DesignerEnabled: Boolean` | `Boolean` |
| `MaxDefinitionSize: Integer` | `Integer` |
| `MaxPages: Integer` | `Integer` |
| `Timeout: Integer` | `Integer` |
| `BaseFolder: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnBeforePrepare: TsgcReportHTTPBeforePrepareEvent` | [TsgcReportHTTPBeforePrepareEvent](./TsgcReportHTTPBeforePrepareEvent.md) |
| `OnBeforeSaveDefinition: TsgcReportHTTPBeforeSaveDefinitionEvent` | [TsgcReportHTTPBeforeSaveDefinitionEvent](./TsgcReportHTTPBeforeSaveDefinitionEvent.md) |
| `OnReportProgress: TsgcReportHTTPProgressEvent` | [TsgcReportHTTPProgressEvent](./TsgcReportHTTPProgressEvent.md) |
| `OnResolveBase: TsgcReportResolveBaseEvent` | [TsgcReportResolveBaseEvent](./TsgcReportResolveBaseEvent.md) |

## Methods

```pascal
procedure RegisterReport(const aName: string; aEngine: TsgcReportEngine);
procedure UnregisterReport(const aName: string);
function FindEngine(const aName: string): TsgcReportEngine;
function GetReportParameters(const aName: string; aList: TStrings): Boolean;
function GetReportParameterForm(const aName: string; aParameters: TsgcReportParameters; aValues: TStrings): Boolean;
procedure ClearCache(const aName: string = '');
function GetReportPath(const aName: string): string;
function HandleRequest(ARequestInfo: TIdHTTPRequestInfo; AResponseInfo: TIdHTTPResponseInfo): Boolean;
```

