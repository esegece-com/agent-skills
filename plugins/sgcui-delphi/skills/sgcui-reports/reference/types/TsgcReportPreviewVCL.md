# TsgcReportPreviewVCL

kind: class
unit: sgcReports_Preview_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `SearchResults: Integer (read-only)` | `Integer` |
| `SearchIndex: Integer (read-only)` | `Integer` |
| `FindBarVisible: Boolean` | `Boolean` |
| `Thumbnails: TsgcPDFThumbnailView (read-only)` | [TsgcPDFThumbnailView](./TsgcPDFThumbnailView.md) |
| `PreparedPages: TsgcReportPreparedPages (read-only)` | [TsgcReportPreparedPages](./TsgcReportPreparedPages.md) |
| `FontManager: TsgcReportFontManager` | [TsgcReportFontManager](./TsgcReportFontManager.md) |
| `PageCount: Integer (read-only)` | `Integer` |
| `CurrentPage: Integer` | `Integer` |
| `Zoom: Double` | `Double` |
| `Viewer: TsgcPDFViewerControl (read-only)` | [TsgcPDFViewerControl](./TsgcPDFViewerControl.md) |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |
| `Enabled: Boolean` | `Boolean` |
| `ParentShowHint: Boolean` | `Boolean` |
| `ShowHint: Boolean` | `Boolean` |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `TabStop: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `Engine: TsgcReportEngine` | [TsgcReportEngine](./TsgcReportEngine.md) |
| `ShowToolbar: Boolean` | `Boolean` |
| `ShowOutline: Boolean` | `Boolean` |
| `ShowThumbnails: Boolean` | `Boolean` |
| `ExportFormats: TsgcReportPreviewExportFormats` | `TsgcReportPreviewExportFormats` |
| `ParameterPrompt: TsgcReportParameterPrompt` | [TsgcReportParameterPrompt](./TsgcReportParameterPrompt.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |
| `OnPageChange: TNotifyEvent` | `TNotifyEvent` |
| `OnExport: TsgcReportPreviewExportEvent` | [TsgcReportPreviewExportEvent](./TsgcReportPreviewExportEvent.md) |
| `OnPromptParameters: TsgcReportPromptParametersEvent` | [TsgcReportPromptParametersEvent](./TsgcReportPromptParametersEvent.md) |

## Methods

```pascal
procedure Prepare;
procedure LoadPrepared(aPages: TsgcReportPreparedPages; aOwnsPages: Boolean = False);
procedure Clear;
procedure FirstPage;
procedure PriorPage;
procedure NextPage;
procedure LastPage;
procedure ZoomIn;
procedure ZoomOut;
procedure FitWidth;
procedure FitPage;
procedure Print(const aTitle: string = '');
procedure SaveToPDF(const aFileName: string);
function ExportToFile(aFormat: TsgcReportPreviewExportFormat; const aFileName: string): Boolean;
function ExportWithDialog(aFormat: TsgcReportPreviewExportFormat): Boolean;
function PromptParameters: Boolean;
function SearchText(const aText: string; aMatchCase: Boolean = False; aWholeWord: Boolean = False): Boolean;
function SearchNext: Boolean;
function SearchPrevious: Boolean;
procedure ClearSearch;
```

