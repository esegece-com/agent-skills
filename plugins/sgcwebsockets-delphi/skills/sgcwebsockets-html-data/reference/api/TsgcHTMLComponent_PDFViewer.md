# TsgcHTMLComponent_PDFViewer

unit: sgcHTML_Component_PDFViewer
Edition: All-Access

Add `sgcHTML_Component_PDFViewer` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `PDFURL: string` | `string` | `__property UnicodeString PDFURL;` |
| `Base64Data: string` | `string` | `__property UnicodeString Base64Data;` |
| `ViewerID: string` | `string` | `__property UnicodeString ViewerID;` |
| `CSSHeight: string` | `string` | `__property UnicodeString CSSHeight;` |
| `CSSWidth: string` | `string` | `__property UnicodeString CSSWidth;` |
| `InitialPage: Integer` | `Integer` | `__property int InitialPage;` |
| `Zoom: string` | `string` | `__property UnicodeString Zoom;` |
| `ShowToolbar: Boolean` | `Boolean` | `__property bool ShowToolbar;` |
| `ShowPageNav: Boolean` | `Boolean` | `__property bool ShowPageNav;` |
| `ShowZoomControls: Boolean` | `Boolean` | `__property bool ShowZoomControls;` |
| `ShowDownload: Boolean` | `Boolean` | `__property bool ShowDownload;` |
| `ShowPrint: Boolean` | `Boolean` | `__property bool ShowPrint;` |
| `ShowSearch: Boolean` | `Boolean` | `__property bool ShowSearch;` |
| `Theme: TsgcHTMLPDFViewerTheme` | [TsgcHTMLPDFViewerTheme](../types/TsgcHTMLPDFViewerTheme.md) | `__property TsgcHTMLPDFViewerTheme * Theme;` |
| `PDFJSLibURL: string` | `string` | `__property UnicodeString PDFJSLibURL;` |
| `PDFJSWorkerURL: string` | `string` | `__property UnicodeString PDFJSWorkerURL;` |
| `DownloadFileName: string` | `string` | `__property UnicodeString DownloadFileName;` |
| `HTML: string (read-only)` | `string` | `__property UnicodeString HTML /* read-only */;` |
| `PageBuilder: TsgcHTMLPageBuilder` | [TsgcHTMLPageBuilder](../types/TsgcHTMLPageBuilder.md) | `__property TsgcHTMLPageBuilder * PageBuilder;` |
| `Section: string` | `string` | `__property UnicodeString Section;` |
| `SectionTitle: string` | `string` | `__property UnicodeString SectionTitle;` |
| `SectionOrder: Integer` | `Integer` | `__property int SectionOrder;` |
| `ColumnWidth: TsgcHTMLColWidth` | [TsgcHTMLColWidth](../types/TsgcHTMLColWidth.md) | `__property TsgcHTMLColWidth * ColumnWidth;` |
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
| `Left` |  | `__property Left;` |
| `Top` |  | `__property Top;` |
| `Width` |  | `__property Width;` |
| `Height` |  | `__property Height;` |
| `Align` |  | `__property Align;` |
| `Anchors` |  | `__property Anchors;` |
| `Constraints` |  | `__property Constraints;` |
| `Hint` |  | `__property Hint;` |
| `ShowHint` |  | `__property ShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: string` | `string` | `__property UnicodeString OnClick;` |
| `OnDblClick` |  | `__property OnDblClick;` |

