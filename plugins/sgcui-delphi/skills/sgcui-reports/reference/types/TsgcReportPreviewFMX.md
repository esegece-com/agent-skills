# TsgcReportPreviewFMX

kind: class
unit: sgcReports_Preview_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `FontManager: TsgcReportFontManager` | [TsgcReportFontManager](./TsgcReportFontManager.md) |
| `PageCount: Integer (read-only)` | `Integer` |
| `CurrentPage: Integer` | `Integer` |
| `Zoom: Double` | `Double` |
| `Viewer: TsgcPDFViewerFMX (read-only)` | [TsgcPDFViewerFMX](./TsgcPDFViewerFMX.md) |
| `SearchResults: Integer (read-only)` | `Integer` |
| `SearchIndex: Integer (read-only)` | `Integer` |
| `FindBarVisible: Boolean` | `Boolean` |
| `Thumbnails: TsgcPDFThumbnailViewFMX (read-only)` | [TsgcPDFThumbnailViewFMX](./TsgcPDFThumbnailViewFMX.md) |
| `PreparedPages: TsgcReportPreparedPages (read-only)` | [TsgcReportPreparedPages](./TsgcReportPreparedPages.md) |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Enabled: Boolean` | `Boolean` |
| `Height` |  |
| `Margins` |  |
| `Padding` |  |
| `Position` |  |
| `Size` |  |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `Visible: Boolean` | `Boolean` |
| `Width` |  |
| `Engine: TsgcReportEngine` | [TsgcReportEngine](./TsgcReportEngine.md) |
| `ShowToolbar: Boolean` | `Boolean` |
| `ShowOutline: Boolean` | `Boolean` |
| `ShowThumbnails: Boolean` | `Boolean` |
| `ExportFormats: TsgcReportPreviewFMXExportFormats` | `TsgcReportPreviewFMXExportFormats` |
| `ParameterPrompt: TsgcReportParameterPrompt` | [TsgcReportParameterPrompt](./TsgcReportParameterPrompt.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnExport: TsgcReportPreviewFMXExportEvent` | [TsgcReportPreviewFMXExportEvent](./TsgcReportPreviewFMXExportEvent.md) |
| `OnPageChange: TNotifyEvent` | `TNotifyEvent` |
| `OnPromptParameters: TsgcReportPromptParametersEvent` | [TsgcReportPromptParametersEvent](./TsgcReportPromptParametersEvent.md) |

## Methods

```pascal
procedure Prepare;
function PromptParameters: Boolean;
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
function ExportToFile(aFormat: TsgcReportPreviewFMXExportFormat; const aFileName: string): Boolean;
function ExportWithDialog(aFormat: TsgcReportPreviewFMXExportFormat): Boolean;
function SharePDF(const aFileName: string = ''): Boolean;
procedure RenderPage(aPageIndex, aWidth, aHeight: Integer; aBitmap: TBitmap);
function SearchText(const aText: string; aMatchCase: Boolean = False; aWholeWord: Boolean = False): Boolean;
function SearchNext: Boolean;
function SearchPrevious: Boolean;
procedure ClearSearch;
```

