# TsgcReportPreviewVCL

kind: class
unit: sgcReports_Preview_VCL

## Properties

| Delphi | Type |
| --- | --- |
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

## Events

| Delphi | Type |
| --- | --- |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |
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

