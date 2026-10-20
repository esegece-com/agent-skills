# TsgcPDFViewer

unit: sgcPDF_Viewer

Add `sgcPDF_Viewer` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Handle: HWND (read-only)` | `HWND` | `__property HWND Handle /* read-only */;` |
| `CurrentPage: Integer (read-only)` | `Integer` | `__property int CurrentPage /* read-only */;` |
| `Zoom: Double (read-only)` | `Double` | `__property double Zoom /* read-only */;` |
| `PageCount: Integer (read-only)` | `Integer` | `__property int PageCount /* read-only */;` |
| `Document: TsgcPDFDocument (read-only)` | [TsgcPDFDocument](../types/TsgcPDFDocument.md) | `__property TsgcPDFDocument * Document /* read-only */;` |
| `ViewMode: TsgcPDFViewerMode` | [TsgcPDFViewerMode](../types/TsgcPDFViewerMode.md) | `__property TsgcPDFViewerMode ViewMode;` |
| `ViewRotation: TsgcPDFViewerViewRotation` | [TsgcPDFViewerViewRotation](../types/TsgcPDFViewerViewRotation.md) | `__property TsgcPDFViewerViewRotation ViewRotation;` |
| `BackColor: COLORREF` | `COLORREF` | `__property COLORREF BackColor;` |
| `ShowAnnotations: Boolean` | `Boolean` | `__property bool ShowAnnotations;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnLoadProgress: TsgcPDFLoadProgressEvent` | [TsgcPDFLoadProgressEvent](../types/TsgcPDFLoadProgressEvent.md) | `__property TsgcPDFLoadProgressEvent OnLoadProgress;` |
| `OnRenderProgress: TsgcPDFViewerRenderProgressEvent` | [TsgcPDFViewerRenderProgressEvent](../types/TsgcPDFViewerRenderProgressEvent.md) | `__property TsgcPDFViewerRenderProgressEvent OnRenderProgress;` |

## Methods

Delphi

```pascal
procedure CreateWindow(AParent: HWND; X, Y, W, H: Integer);
procedure DestroyWindow;
procedure Show;
procedure Hide;
procedure Invalidate;
procedure LoadFromFile(const AFileName: string);
procedure LoadDocument(ADocument: TsgcPDFDocument; AOwns: Boolean = False);
procedure CloseDocument;
procedure FirstPage;
procedure LastPage;
procedure NextPage;
procedure PrevPage;
procedure GotoPage(AIndex: Integer);
procedure ZoomIn;
procedure ZoomOut;
procedure ZoomFit;
procedure ZoomFitPage;
procedure ZoomFitHeight;
procedure RotateLeft;
procedure RotateRight;
procedure SetZoom(APercent: Double);
procedure ExportPageToBitmap(APageIndex: Integer; const AFileName: string; AWidth, AHeight: Integer);
function FindText(const AText: WideString): Boolean;
function FindNext: Boolean;
procedure ClearSearch;
procedure Print;
procedure PrintPage(APageIndex: Integer);
function GetPageText(APageIndex: Integer): WideString;
procedure RunMessageLoop;
```

C++Builder

```cpp
void __fastcall CreateWindow(HWND AParent, int X, int Y, int W, int H);
void __fastcall DestroyWindow();
void __fastcall Show();
void __fastcall Hide();
void __fastcall Invalidate();
void __fastcall LoadFromFile(const UnicodeString AFileName);
void __fastcall LoadDocument(TsgcPDFDocument * ADocument, bool AOwns = False);
void __fastcall CloseDocument();
void __fastcall FirstPage();
void __fastcall LastPage();
void __fastcall NextPage();
void __fastcall PrevPage();
void __fastcall GotoPage(int AIndex);
void __fastcall ZoomIn();
void __fastcall ZoomOut();
void __fastcall ZoomFit();
void __fastcall ZoomFitPage();
void __fastcall ZoomFitHeight();
void __fastcall RotateLeft();
void __fastcall RotateRight();
void __fastcall SetZoom(double APercent);
void __fastcall ExportPageToBitmap(int APageIndex, const UnicodeString AFileName, int AWidth, int AHeight);
bool __fastcall FindText(const WideString AText);
bool __fastcall FindNext();
void __fastcall ClearSearch();
void __fastcall Print();
void __fastcall PrintPage(int APageIndex);
WideString __fastcall GetPageText(int APageIndex);
void __fastcall RunMessageLoop();
```

