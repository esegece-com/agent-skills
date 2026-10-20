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

## Events

| Delphi | Type |
| --- | --- |
| `OnPageChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Prepare;
procedure LoadPrepared(aPages: TsgcReportPreparedPages);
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
```

