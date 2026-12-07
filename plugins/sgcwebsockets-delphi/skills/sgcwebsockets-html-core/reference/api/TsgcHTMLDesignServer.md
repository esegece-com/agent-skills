# TsgcHTMLDesignServer

unit: sgcHTMLDesign_Server_Indy
Edition: All-Access

Add `sgcHTMLDesign_Server_Indy` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Server: TsgcHTMLServer` | `TsgcHTMLServer` | `__property TsgcHTMLServer * Server;` |
| `PagePath: string` | `string` | `__property UnicodeString PagePath;` |
| `ChangeCount: Integer (read-only)` | `Integer` | `__property int ChangeCount /* read-only */;` |
| `DesignRoot: TComponent` | `TComponent` | `__property TComponent * DesignRoot;` |
| `Surface: TsgcHTMLDesignSurface` | [TsgcHTMLDesignSurface](../types/TsgcHTMLDesignSurface.md) | `__property TsgcHTMLDesignSurface * Surface;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `BasePath: string` | `string` | `__property UnicodeString BasePath;` |
| `SourceUnitName: string` | `string` | `__property UnicodeString SourceUnitName;` |
| `ExportFolder: string` | `string` | `__property UnicodeString ExportFolder;` |
| `Generator: TsgcHTMLDesignAIGenerator` | [TsgcHTMLDesignAIGenerator](../types/TsgcHTMLDesignAIGenerator.md) | `__property TsgcHTMLDesignAIGenerator * Generator;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` |

## Methods

Delphi

```pascal
function DispatchRequest(ARequestInfo: TIdHTTPRequestInfo; AResponseInfo: TIdHTTPResponseInfo): Boolean;
function HandleRequest(const aPath, aQuery: string; var aContent, aContentType: string): Boolean;
function IsDesignerPath(const aPath: string): Boolean;
function HandleActionRequest(const aPath: string; var aContent, aContentType: string): Boolean;
function HandleActionRequest(const aPath: string; aParams: TStrings; var aContent, aContentType: string): Boolean;
function SaveToFolder(const aFolder: string): Integer;
function PopSelectedNode: string;
function GetTreeJSON: string;
function GetUnitSource: string;
```

C++Builder

```cpp
bool __fastcall DispatchRequest(TIdHTTPRequestInfo * ARequestInfo, TIdHTTPResponseInfo * AResponseInfo);
bool __fastcall HandleRequest(const UnicodeString aPath, const UnicodeString aQuery, UnicodeString &aContent, UnicodeString &aContentType);
bool __fastcall IsDesignerPath(const UnicodeString aPath);
bool __fastcall HandleActionRequest(const UnicodeString aPath, UnicodeString &aContent, UnicodeString &aContentType);
bool __fastcall HandleActionRequest(const UnicodeString aPath, TStrings * aParams, UnicodeString &aContent, UnicodeString &aContentType);
int __fastcall SaveToFolder(const UnicodeString aFolder);
UnicodeString __fastcall PopSelectedNode();
UnicodeString __fastcall GetTreeJSON();
UnicodeString __fastcall GetUnitSource();
```

