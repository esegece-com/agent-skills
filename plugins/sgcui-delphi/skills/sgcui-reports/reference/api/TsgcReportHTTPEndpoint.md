# TsgcReportHTTPEndpoint

unit: sgcReports_HTTP

Add `sgcReports_HTTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Server: TsgcHTTPServer_Base` | `TsgcHTTPServer_Base` | `__property TsgcHTTPServer_Base * Server;` |
| `BasePath: string` | `string` | `__property UnicodeString BasePath;` |
| `CacheSize: Integer` | `Integer` | `__property int CacheSize;` |
| `MaxParamLength: Integer` | `Integer` | `__property int MaxParamLength;` |
| `DefaultDPI: Integer` | `Integer` | `__property int DefaultDPI;` |
| `MaxDPI: Integer` | `Integer` | `__property int MaxDPI;` |
| `DesignerEnabled: Boolean` | `Boolean` | `__property bool DesignerEnabled;` |
| `MaxDefinitionSize: Integer` | `Integer` | `__property int MaxDefinitionSize;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnBeforePrepare: TsgcReportHTTPBeforePrepareEvent` | [TsgcReportHTTPBeforePrepareEvent](../types/TsgcReportHTTPBeforePrepareEvent.md) | `__property TsgcReportHTTPBeforePrepareEvent OnBeforePrepare;` |
| `OnBeforeSaveDefinition: TsgcReportHTTPBeforeSaveDefinitionEvent` | [TsgcReportHTTPBeforeSaveDefinitionEvent](../types/TsgcReportHTTPBeforeSaveDefinitionEvent.md) | `__property TsgcReportHTTPBeforeSaveDefinitionEvent OnBeforeSaveDefinition;` |

## Methods

Delphi

```pascal
procedure RegisterReport(const aName: string; aEngine: TsgcReportEngine);
procedure UnregisterReport(const aName: string);
function FindEngine(const aName: string): TsgcReportEngine;
function GetReportParameters(const aName: string; aList: TStrings): Boolean;
procedure ClearCache(const aName: string = '');
function GetReportPath(const aName: string): string;
function HandleRequest(ARequestInfo: TIdHTTPRequestInfo; AResponseInfo: TIdHTTPResponseInfo): Boolean;
```

C++Builder

```cpp
void __fastcall RegisterReport(const UnicodeString aName, TsgcReportEngine * aEngine);
void __fastcall UnregisterReport(const UnicodeString aName);
TsgcReportEngine * __fastcall FindEngine(const UnicodeString aName);
bool __fastcall GetReportParameters(const UnicodeString aName, TStrings * aList);
void __fastcall ClearCache(const UnicodeString aName = '');
UnicodeString __fastcall GetReportPath(const UnicodeString aName);
bool __fastcall HandleRequest(TIdHTTPRequestInfo * ARequestInfo, TIdHTTPResponseInfo * AResponseInfo);
```

