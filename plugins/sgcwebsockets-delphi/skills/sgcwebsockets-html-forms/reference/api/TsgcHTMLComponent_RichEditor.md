# TsgcHTMLComponent_RichEditor

unit: sgcHTML_Component_RichEditor
Edition: All-Access

Add `sgcHTML_Component_RichEditor` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Content: string` | `string` | `__property UnicodeString Content;` |
| `Placeholder: string` | `string` | `__property UnicodeString Placeholder;` |
| `CSSHeight: string` | `string` | `__property UnicodeString CSSHeight;` |
| `Toolbar: TsgcHTMLRichEditorToolbar` | [TsgcHTMLRichEditorToolbar](../types/TsgcHTMLRichEditorToolbar.md) | `__property TsgcHTMLRichEditorToolbar Toolbar;` |
| `Theme: TsgcHTMLRichEditorTheme` | [TsgcHTMLRichEditorTheme](../types/TsgcHTMLRichEditorTheme.md) | `__property TsgcHTMLRichEditorTheme Theme;` |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` |
| `EditorID: string` | `string` | `__property UnicodeString EditorID;` |
| `ElementName: string` | `string` | `__property UnicodeString ElementName;` |
| `ExportPDF: Boolean` | `Boolean` | `__property bool ExportPDF;` |
| `ExportPDFURL: string` | `string` | `__property UnicodeString ExportPDFURL;` |
| `CustomToolbar: string` | `string` | `__property UnicodeString CustomToolbar;` |
| `ImageUpload: TsgcHTMLComponent_FileUpload` | [TsgcHTMLComponent_FileUpload](../types/TsgcHTMLComponent_FileUpload.md) | `__property TsgcHTMLComponent_FileUpload * ImageUpload;` |
| `AllowInlineImages: Boolean` | `Boolean` | `__property bool AllowInlineImages;` |
| `SanitizeOnLoad: Boolean` | `Boolean` | `__property bool SanitizeOnLoad;` |
| `Mentions: TStringList` | `TStringList` | `__property TStringList * Mentions;` |
| `MaxLength: Integer` | `Integer` | `__property int MaxLength;` |
| `ActionURL: string` | `string` | `__property UnicodeString ActionURL;` |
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
| `CSSClass: string` | `string` | `__property UnicodeString CSSClass;` |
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
| `OnMentionSearch: TsgcHTMLRichEditorMentionSearchEvent` | [TsgcHTMLRichEditorMentionSearchEvent](../types/TsgcHTMLRichEditorMentionSearchEvent.md) | `__property TsgcHTMLRichEditorMentionSearchEvent OnMentionSearch;` |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |

## Methods

Delphi

```pascal
procedure SaveToPDFStream(aStream: TStream);
function GetSanitizedValue(const aHTML: string): string;
function GetPlainTextLength(const aHTML: string): Integer;
function IsWithinMaxLength(const aHTML: string): Boolean;
function GetMaxLengthError: string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
void __fastcall SaveToPDFStream(TStream * aStream);
UnicodeString __fastcall GetSanitizedValue(const UnicodeString aHTML);
int __fastcall GetPlainTextLength(const UnicodeString aHTML);
bool __fastcall IsWithinMaxLength(const UnicodeString aHTML);
UnicodeString __fastcall GetMaxLengthError();
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

