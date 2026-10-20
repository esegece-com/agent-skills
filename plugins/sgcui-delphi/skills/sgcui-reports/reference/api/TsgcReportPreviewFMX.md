# TsgcReportPreviewFMX

unit: sgcReports_Preview_FMX

Add `sgcReports_Preview_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `FontManager: TsgcReportFontManager` | [TsgcReportFontManager](../types/TsgcReportFontManager.md) | `__property TsgcReportFontManager * FontManager;` |
| `PageCount: Integer (read-only)` | `Integer` | `__property int PageCount /* read-only */;` |
| `CurrentPage: Integer` | `Integer` | `__property int CurrentPage;` |
| `Zoom: Double` | `Double` | `__property double Zoom;` |
| `Viewer: TsgcPDFViewerFMX (read-only)` | [TsgcPDFViewerFMX](../types/TsgcPDFViewerFMX.md) | `__property TsgcPDFViewerFMX * Viewer /* read-only */;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Height` |  | `__property Height;` |
| `Margins` |  | `__property Margins;` |
| `Padding` |  | `__property Padding;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
| `Engine: TsgcReportEngine` | [TsgcReportEngine](../types/TsgcReportEngine.md) | `__property TsgcReportEngine * Engine;` |
| `ShowToolbar: Boolean` | `Boolean` | `__property bool ShowToolbar;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnPageChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnPageChange;` |

## Methods

Delphi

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

C++Builder

```cpp
void __fastcall Prepare();
void __fastcall LoadPrepared(TsgcReportPreparedPages * aPages);
void __fastcall Clear();
void __fastcall FirstPage();
void __fastcall PriorPage();
void __fastcall NextPage();
void __fastcall LastPage();
void __fastcall ZoomIn();
void __fastcall ZoomOut();
void __fastcall FitWidth();
void __fastcall FitPage();
void __fastcall Print(const UnicodeString aTitle = '');
void __fastcall SaveToPDF(const UnicodeString aFileName);
```

