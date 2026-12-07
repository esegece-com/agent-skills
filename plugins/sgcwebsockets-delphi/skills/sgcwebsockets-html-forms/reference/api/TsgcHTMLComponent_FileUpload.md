# TsgcHTMLComponent_FileUpload

unit: sgcHTML_Component_FileUpload
Edition: All-Access

Add `sgcHTML_Component_FileUpload` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `UploadID: string` | `string` | `__property UnicodeString UploadID;` |
| `Action: string` | `string` | `__property UnicodeString Action;` |
| `Accept: string` | `string` | `__property UnicodeString Accept;` |
| `Multiple: Boolean` | `Boolean` | `__property bool Multiple;` |
| `MaxSize: string` | `string` | `__property UnicodeString MaxSize;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `Subtitle: string` | `string` | `__property UnicodeString Subtitle;` |
| `ButtonText: string` | `string` | `__property UnicodeString ButtonText;` |
| `DragDropEnabled: Boolean` | `Boolean` | `__property bool DragDropEnabled;` |
| `InputName: string` | `string` | `__property UnicodeString InputName;` |
| `CSSClass: string` | `string` | `__property UnicodeString CSSClass;` |
| `IconHTML: string` | `string` | `__property UnicodeString IconHTML;` |
| `IconSize: string` | `string` | `__property UnicodeString IconSize;` |
| `IconColor: string` | `string` | `__property UnicodeString IconColor;` |
| `IconColorEnum: TsgcHTMLColor` | [TsgcHTMLColor](../types/TsgcHTMLColor.md) | `__property TsgcHTMLColor IconColorEnum;` |
| `BorderStyle: string` | `string` | `__property UnicodeString BorderStyle;` |
| `ButtonStyle: TsgcHTMLButtonStyle` | [TsgcHTMLButtonStyle](../types/TsgcHTMLButtonStyle.md) | `__property TsgcHTMLButtonStyle ButtonStyle;` |
| `ChunkedUpload: Boolean` | `Boolean` | `__property bool ChunkedUpload;` |
| `ChunkSize: Integer` | `Integer` | `__property int ChunkSize;` |
| `MaxFileSize: Int64` | `Int64` | `__property long long MaxFileSize;` |
| `MaxFiles: Integer` | `Integer` | `__property int MaxFiles;` |
| `AllowedExtensions: string` | `string` | `__property UnicodeString AllowedExtensions;` |
| `ShowThumbnails: Boolean` | `Boolean` | `__property bool ShowThumbnails;` |
| `AllowPaste: Boolean` | `Boolean` | `__property bool AllowPaste;` |
| `AutoUpload: Boolean` | `Boolean` | `__property bool AutoUpload;` |
| `UploadFolder: string` | `string` | `__property UnicodeString UploadFolder;` |
| `PartialTimeoutMinutes: Integer` | `Integer` | `__property int PartialTimeoutMinutes;` |
| `UploadURL: string` | `string` | `__property UnicodeString UploadURL;` |
| `HTML: string (read-only)` | `string` | `__property UnicodeString HTML /* read-only */;` |
| `ColumnWidthSet: Boolean (read-only)` | `Boolean` | `__property bool ColumnWidthSet /* read-only */;` |
| `PageBuilder: TsgcHTMLPageBuilder` | [TsgcHTMLPageBuilder](../types/TsgcHTMLPageBuilder.md) | `__property TsgcHTMLPageBuilder * PageBuilder;` |
| `Section: string` | `string` | `__property UnicodeString Section;` |
| `SectionTitle: string` | `string` | `__property UnicodeString SectionTitle;` |
| `SectionOrder: Integer` | `Integer` | `__property int SectionOrder;` |
| `ColumnWidth: TsgcHTMLColWidth` | [TsgcHTMLColWidth](../types/TsgcHTMLColWidth.md) | `__property TsgcHTMLColWidth ColumnWidth;` |
| `RowGroup: Integer` | `Integer` | `__property int RowGroup;` |
| `ComponentVisible: Boolean` | `Boolean` | `__property bool ComponentVisible;` |
| `DataSource: TDataSource` | `TDataSource` | `__property TDataSource * DataSource;` |
| `DataAutoRefresh: Boolean` | `Boolean` | `__property bool DataAutoRefresh;` |
| `HTMXEngine: TComponent` | `TComponent` | `__property TComponent * HTMXEngine;` |
| `ElementID: string` | `string` | `__property UnicodeString ElementID;` |
| `Style: string` | `string` | `__property UnicodeString Style;` |
| `Attributes: string` | `string` | `__property UnicodeString Attributes;` |
| `Slot: string` | `string` | `__property UnicodeString Slot;` |
| `AriaLabel: string` | `string` | `__property UnicodeString AriaLabel;` |
| `AriaRole: string` | `string` | `__property UnicodeString AriaRole;` |
| `AriaDescribedBy: string` | `string` | `__property UnicodeString AriaDescribedBy;` |
| `Left` |  | `__property Left;` |
| `Top` |  | `__property Top;` |
| `Width` |  | `__property Width;` |
| `Height` |  | `__property Height;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnUploadStart: TsgcHTMLFileUploadStartEvent` | [TsgcHTMLFileUploadStartEvent](../types/TsgcHTMLFileUploadStartEvent.md) | `__property TsgcHTMLFileUploadStartEvent OnUploadStart;` |
| `OnUploadComplete: TsgcHTMLFileUploadCompleteEvent` | [TsgcHTMLFileUploadCompleteEvent](../types/TsgcHTMLFileUploadCompleteEvent.md) | `__property TsgcHTMLFileUploadCompleteEvent OnUploadComplete;` |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |

## Methods

Delphi

```pascal
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

