# TsgcPDFViewer

unit: sgcPDF_Viewer

Add `sgcPDF_Viewer` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPDF_Viewer

A PDF viewer implemented as a native Windows window. It does not depend on the VCL, so it works in VCL applications (embedded in any windowed control through its Handle) and in console or non visual programs (as a top level window). Pages are drawn with the GDI renderer.

### Window

| Method | Description |
| --- | --- |
| CreateWindow(AParent: HWND; X, Y, W, H: Integer) | Creates the viewer as a child window, for example of a TPanel.Handle. |
| CreateWindow(X, Y, W, H: Integer; const ATitle: AnsiString) | Creates a top level window. |
| Show / Hide / Invalidate / DestroyWindow | Window management. |
| RunMessageLoop | Runs a message loop until the window is closed. Use it only in programs without their own message loop, such as console programs. |

### Document and Navigation

| Method | Description |
| --- | --- |
| LoadFromFile(const AFileName: string) | Opens a PDF file. |
| LoadDocument(ADocument: TsgcPDFDocument; AOwns: Boolean = False) | Shows a document already in memory. |
| CloseDocument | Closes the document. |
| FirstPage / LastPage / NextPage / PrevPage / GotoPage(AIndex) | Navigation. |
| ZoomIn / ZoomOut / ZoomFit / ZoomFitPage / ZoomFitHeight / SetZoom(APercent: Double) | Zoom. ZoomFitHeight makes the whole height of the current page fit the client height. |
| RotateLeft / RotateRight | Turn the view 90 degrees counterclockwise or clockwise (ViewRotation). The document is not changed. |
| FindText(const AText: WideString): Boolean / FindNext / ClearSearch | Text search. |
| Print / PrintPage(APageIndex: Integer) | Printing. Both show the print dialog; Print prints the chosen page range and PrintPage one page. The number of copies chosen in the dialog is printed by the viewer, collated when asked, also on printers that cannot make copies themselves. |
| GetPageText(APageIndex: Integer): WideString | Text of a page. |
| ExportPageToBitmap(APageIndex: Integer; const AFileName: string; AWidth, AHeight: Integer) | Renders a page to a BMP file. |

The window also responds to the keyboard: Left and Page Up go to the previous page, Right and Page Down to the next one, Home and End to the first and last page, the plus and minus keys zoom, and Up and Down scroll.

### Example

```pascal
procedure ShowViewer(const AFileName: string);
var
  oViewer: TsgcPDFViewer;
begin
  oViewer := TsgcPDFViewer.Create;
  try
    oViewer.ViewMode := vmContinuous;
    // top level window; use CreateWindow(AParent, X, Y, W, H) to embed it
    oViewer.CreateWindow(100, 100, 800, 900, 'My PDF Viewer');
    oViewer.LoadFromFile(AFileName);
    oViewer.ZoomFit;
    oViewer.Show;
    oViewer.RunMessageLoop;
  finally
    oViewer.Free;
  end;
end;
```

```cpp
void ShowViewer(const String AFileName)
{
  TsgcPDFViewer *oViewer = new TsgcPDFViewer();
  try
  {
    oViewer->ViewMode = vmContinuous;
    // top level window; use CreateWindow(AParent, X, Y, W, H) to embed it
    oViewer->CreateWindow(100, 100, 800, 900, "My PDF Viewer");
    oViewer->LoadFromFile(AFileName);
    oViewer->ZoomFit();
    oViewer->Show();
    oViewer->RunMessageLoop();
  }
  __finally
  {
    delete oViewer;
  }
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Handle: HWND (read-only)` | `HWND` | `__property HWND Handle /* read-only */;` | Window handle. |
| `CurrentPage: Integer (read-only)` | `Integer` | `__property int CurrentPage /* read-only */;` | Zero based index of the current page. |
| `Zoom: Double (read-only)` | `Double` | `__property double Zoom /* read-only */;` | Current zoom. |
| `PageCount: Integer (read-only)` | `Integer` | `__property int PageCount /* read-only */;` | Number of pages. |
| `Document: TsgcPDFDocument (read-only)` | [TsgcPDFDocument](../types/TsgcPDFDocument.md) | `__property TsgcPDFDocument * Document /* read-only */;` | The document being shown. |
| `ViewMode: TsgcPDFViewerMode` | [TsgcPDFViewerMode](../types/TsgcPDFViewerMode.md) | `__property TsgcPDFViewerMode ViewMode;` | vmSinglePage (default) or vmContinuous. |
| `ViewRotation: TsgcPDFViewerViewRotation` | [TsgcPDFViewerViewRotation](../types/TsgcPDFViewerViewRotation.md) | `__property TsgcPDFViewerViewRotation ViewRotation;` | vr0 (default), vr90, vr180 or vr270: turns the view of the page 90 degrees at a time, clockwise. ZoomFit, ZoomFitPage, ZoomFitHeight and the scroll range use the turned page size. The document, printing and ExportPageToBitmap are not changed. |
| `BackColor: COLORREF` | `COLORREF` | `__property COLORREF BackColor;` | Background color around the pages. Default $00C8C8C8. |
| `ShowAnnotations: Boolean` | `Boolean` | `__property bool ShowAnnotations;` | Draws annotations. Default True. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnLoadProgress: TsgcPDFLoadProgressEvent` | [TsgcPDFLoadProgressEvent](../types/TsgcPDFLoadProgressEvent.md) | `__property TsgcPDFLoadProgressEvent OnLoadProgress;` | Passed to the document that LoadFromFile creates, see TsgcPDFDocument.OnLoadProgress. LoadFromFile closes the current document first, so a cancelled load raises EAbort and leaves the viewer with an empty document. |
| `OnRenderProgress: TsgcPDFViewerRenderProgressEvent` | [TsgcPDFViewerRenderProgressEvent](../types/TsgcPDFViewerRenderProgressEvent.md) | `__property TsgcPDFViewerRenderProgressEvent OnRenderProgress;` | Called while a page is drawn in the window or by ExportPageToBitmap: APosition drawing operators of ATotal have been executed, about 100 calls per page at most. Not called for printing. Set ACancel to True to stop drawing the page; what was drawn so far stays and the annotations are skipped. |

## Methods

Delphi

```pascal
procedure CreateWindow(AParent: HWND; X, Y, W, H: Integer);
procedure CreateWindow(X, Y, W, H: Integer; const ATitle: AnsiString = 'sgcPDF Viewer');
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
void __fastcall CreateWindow(int X, int Y, int W, int H, const AnsiString ATitle = 'sgcPDF Viewer');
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

| Methods | Description |
| --- | --- |
| `CreateWindow` | Creates the viewer as a child window, for example of a TPanel.Handle. |
| `DestroyWindow` | Window management. |
| `Show` | Window management. |
| `Hide` | Window management. |
| `Invalidate` | Window management. |
| `LoadFromFile` | Opens a PDF file. |
| `LoadDocument` | Shows a document already in memory. |
| `CloseDocument` | Closes the document. |
| `FirstPage` | Navigation. |
| `LastPage` | Navigation. |
| `NextPage` | Navigation. |
| `PrevPage` | Navigation. |
| `GotoPage` | Navigation. |
| `ZoomIn` | Zoom. ZoomFitHeight makes the whole height of the current page fit the client height. |
| `ZoomOut` | Zoom. ZoomFitHeight makes the whole height of the current page fit the client height. |
| `ZoomFit` | Zoom. ZoomFitHeight makes the whole height of the current page fit the client height. |
| `ZoomFitPage` | Zoom. ZoomFitHeight makes the whole height of the current page fit the client height. |
| `ZoomFitHeight` | Zoom. ZoomFitHeight makes the whole height of the current page fit the client height. |
| `RotateLeft` | Turn the view 90 degrees counterclockwise or clockwise (ViewRotation). The document is not changed. |
| `RotateRight` | Turn the view 90 degrees counterclockwise or clockwise (ViewRotation). The document is not changed. |
| `SetZoom` | Zoom. ZoomFitHeight makes the whole height of the current page fit the client height. |
| `ExportPageToBitmap` | Renders a page to a BMP file. |
| `FindText` | Text search. |
| `FindNext` | Text search. |
| `ClearSearch` | Text search. |
| `Print` | Printing. Both show the print dialog; Print prints the chosen page range and PrintPage one page. The number of copies chosen in the dialog is printed by the viewer, collated when asked, also on printers that cannot make copies themselves. |
| `PrintPage` | Printing. Both show the print dialog; Print prints the chosen page range and PrintPage one page. The number of copies chosen in the dialog is printed by the viewer, collated when asked, also on printers that cannot make copies themselves. |
| `GetPageText` | Text of a page. |
| `RunMessageLoop` | Runs a message loop until the window is closed. Use it only in programs without their own message loop, such as console programs. |

## Method details

### CreateWindow

Creates the viewer as a child window, for example of a TPanel.Handle.

```pascal
procedure CreateWindow(AParent: HWND; X, Y, W, H: Integer);
procedure CreateWindow(X, Y, W, H: Integer; const ATitle: AnsiString = 'sgcPDF Viewer');
```

```cpp
void __fastcall CreateWindow(HWND AParent, int X, int Y, int W, int H);
void __fastcall CreateWindow(int X, int Y, int W, int H, const AnsiString ATitle = 'sgcPDF Viewer');
```

### DestroyWindow

Window management.

```pascal
procedure DestroyWindow;
```

```cpp
void __fastcall DestroyWindow();
```

### Show

Window management.

```pascal
procedure Show;
```

```cpp
void __fastcall Show();
```

### Hide

Window management.

```pascal
procedure Hide;
```

```cpp
void __fastcall Hide();
```

### Invalidate

Window management.

```pascal
procedure Invalidate;
```

```cpp
void __fastcall Invalidate();
```

### LoadFromFile

Opens a PDF file.

```pascal
procedure LoadFromFile(const AFileName: string);
```

```cpp
void __fastcall LoadFromFile(const UnicodeString AFileName);
```

### LoadDocument

Shows a document already in memory.

```pascal
procedure LoadDocument(ADocument: TsgcPDFDocument; AOwns: Boolean = False);
```

```cpp
void __fastcall LoadDocument(TsgcPDFDocument * ADocument, bool AOwns = False);
```

### CloseDocument

Closes the document.

```pascal
procedure CloseDocument;
```

```cpp
void __fastcall CloseDocument();
```

### FirstPage

Navigation.

```pascal
procedure FirstPage;
```

```cpp
void __fastcall FirstPage();
```

### LastPage

Navigation.

```pascal
procedure LastPage;
```

```cpp
void __fastcall LastPage();
```

### NextPage

Navigation.

```pascal
procedure NextPage;
```

```cpp
void __fastcall NextPage();
```

### PrevPage

Navigation.

```pascal
procedure PrevPage;
```

```cpp
void __fastcall PrevPage();
```

### GotoPage

Navigation.

```pascal
procedure GotoPage(AIndex: Integer);
```

```cpp
void __fastcall GotoPage(int AIndex);
```

### ZoomIn

Zoom. ZoomFitHeight makes the whole height of the current page fit the client height.

```pascal
procedure ZoomIn;
```

```cpp
void __fastcall ZoomIn();
```

### ZoomOut

Zoom. ZoomFitHeight makes the whole height of the current page fit the client height.

```pascal
procedure ZoomOut;
```

```cpp
void __fastcall ZoomOut();
```

### ZoomFit

Zoom. ZoomFitHeight makes the whole height of the current page fit the client height.

```pascal
procedure ZoomFit;
```

```cpp
void __fastcall ZoomFit();
```

### ZoomFitPage

Zoom. ZoomFitHeight makes the whole height of the current page fit the client height.

```pascal
procedure ZoomFitPage;
```

```cpp
void __fastcall ZoomFitPage();
```

### ZoomFitHeight

Zoom. ZoomFitHeight makes the whole height of the current page fit the client height.

```pascal
procedure ZoomFitHeight;
```

```cpp
void __fastcall ZoomFitHeight();
```

### RotateLeft

Turn the view 90 degrees counterclockwise or clockwise (ViewRotation). The document is not changed.

```pascal
procedure RotateLeft;
```

```cpp
void __fastcall RotateLeft();
```

### RotateRight

Turn the view 90 degrees counterclockwise or clockwise (ViewRotation). The document is not changed.

```pascal
procedure RotateRight;
```

```cpp
void __fastcall RotateRight();
```

### SetZoom

Zoom. ZoomFitHeight makes the whole height of the current page fit the client height.

```pascal
procedure SetZoom(APercent: Double);
```

```cpp
void __fastcall SetZoom(double APercent);
```

### ExportPageToBitmap

Renders a page to a BMP file.

```pascal
procedure ExportPageToBitmap(APageIndex: Integer; const AFileName: string; AWidth, AHeight: Integer);
```

```cpp
void __fastcall ExportPageToBitmap(int APageIndex, const UnicodeString AFileName, int AWidth, int AHeight);
```

### FindText

Text search.

```pascal
function FindText(const AText: WideString): Boolean;
```

```cpp
bool __fastcall FindText(const WideString AText);
```

### FindNext

Text search.

```pascal
function FindNext: Boolean;
```

```cpp
bool __fastcall FindNext();
```

### ClearSearch

Text search.

```pascal
procedure ClearSearch;
```

```cpp
void __fastcall ClearSearch();
```

### Print

Printing. Both show the print dialog; Print prints the chosen page range and PrintPage one page. The number of copies chosen in the dialog is printed by the viewer, collated when asked, also on printers that cannot make copies themselves.

```pascal
procedure Print;
```

```cpp
void __fastcall Print();
```

### PrintPage

Printing. Both show the print dialog; Print prints the chosen page range and PrintPage one page. The number of copies chosen in the dialog is printed by the viewer, collated when asked, also on printers that cannot make copies themselves.

```pascal
procedure PrintPage(APageIndex: Integer);
```

```cpp
void __fastcall PrintPage(int APageIndex);
```

### GetPageText

Text of a page.

```pascal
function GetPageText(APageIndex: Integer): WideString;
```

```cpp
WideString __fastcall GetPageText(int APageIndex);
```

### RunMessageLoop

Runs a message loop until the window is closed. Use it only in programs without their own message loop, such as console programs.

```pascal
procedure RunMessageLoop;
```

```cpp
void __fastcall RunMessageLoop();
```

