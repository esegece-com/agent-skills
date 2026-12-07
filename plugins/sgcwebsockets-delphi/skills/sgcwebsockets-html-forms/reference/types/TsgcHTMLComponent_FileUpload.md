# TsgcHTMLComponent_FileUpload

kind: class
unit: sgcHTML_Component_FileUpload

## Properties

| Delphi | Type |
| --- | --- |
| `UploadID: string` | `string` |
| `Action: string` | `string` |
| `Accept: string` | `string` |
| `Multiple: Boolean` | `Boolean` |
| `MaxSize: string` | `string` |
| `Title: string` | `string` |
| `Subtitle: string` | `string` |
| `ButtonText: string` | `string` |
| `DragDropEnabled: Boolean` | `Boolean` |
| `InputName: string` | `string` |
| `CSSClass: string` | `string` |
| `IconHTML: string` | `string` |
| `IconSize: string` | `string` |
| `IconColor: string` | `string` |
| `IconColorEnum: TsgcHTMLColor` | [TsgcHTMLColor](./TsgcHTMLColor.md) |
| `BorderStyle: string` | `string` |
| `ButtonStyle: TsgcHTMLButtonStyle` | [TsgcHTMLButtonStyle](./TsgcHTMLButtonStyle.md) |
| `ChunkedUpload: Boolean` | `Boolean` |
| `ChunkSize: Integer` | `Integer` |
| `MaxFileSize: Int64` | `Int64` |
| `MaxFiles: Integer` | `Integer` |
| `AllowedExtensions: string` | `string` |
| `ShowThumbnails: Boolean` | `Boolean` |
| `AllowPaste: Boolean` | `Boolean` |
| `AutoUpload: Boolean` | `Boolean` |
| `UploadFolder: string` | `string` |
| `PartialTimeoutMinutes: Integer` | `Integer` |
| `UploadURL: string` | `string` |
| `HTML: string (read-only)` | `string` |
| `ColumnWidthSet: Boolean (read-only)` | `Boolean` |
| `PageBuilder: TsgcHTMLPageBuilder` | [TsgcHTMLPageBuilder](./TsgcHTMLPageBuilder.md) |
| `Section: string` | `string` |
| `SectionTitle: string` | `string` |
| `SectionOrder: Integer` | `Integer` |
| `ColumnWidth: TsgcHTMLColWidth` | [TsgcHTMLColWidth](./TsgcHTMLColWidth.md) |
| `RowGroup: Integer` | `Integer` |
| `ComponentVisible: Boolean` | `Boolean` |
| `DataSource: TDataSource` | `TDataSource` |
| `DataAutoRefresh: Boolean` | `Boolean` |
| `HTMXEngine: TComponent` | `TComponent` |
| `ElementID: string` | `string` |
| `Style: string` | `string` |
| `Attributes: string` | `string` |
| `Slot: string` | `string` |
| `AriaLabel: string` | `string` |
| `AriaRole: string` | `string` |
| `AriaDescribedBy: string` | `string` |
| `Left` |  |
| `Top` |  |
| `Width` |  |
| `Height` |  |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |
| `Hint: string` | `string` |
| `ShowHint: Boolean` | `Boolean` |
| `PopupMenu` |  |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnUploadStart: TsgcHTMLFileUploadStartEvent` | [TsgcHTMLFileUploadStartEvent](./TsgcHTMLFileUploadStartEvent.md) |
| `OnUploadComplete: TsgcHTMLFileUploadCompleteEvent` | [TsgcHTMLFileUploadCompleteEvent](./TsgcHTMLFileUploadCompleteEvent.md) |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

