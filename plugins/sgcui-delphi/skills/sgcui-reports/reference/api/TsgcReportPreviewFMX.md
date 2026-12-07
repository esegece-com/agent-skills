# TsgcReportPreviewFMX

unit: sgcReports_Preview_FMX

Add `sgcReports_Preview_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Preview_FMX

FireMonkey preview for desktop and mobile, mirroring TsgcReportPreviewVCL on `TControl` and a `TsgcPDFViewerFMX`. The preview writes the report to a PDF in memory and shows it with the platform neutral sgcPDF renderer, so the pages look the same on every platform. On a touch screen the viewer pans with a finger and zooms with the pinch gesture.

### Platforms

The component is registered for Win32, Win64, WinARM64EC, macOS (OSX32, OSX64, OSXARM64), iOS (device and simulator) and Android (Android32, Android64), so the IDE offers it on all of them. Linux64 is not included.

| Platform | Print | Save PDF button |
| --- | --- | --- |
| Windows, macOS | Prints every page through FMX.Printer. | A save dialog, then SaveToPDF. |
| iOS, Android (Delphi 10.3 and later) | Calls SharePDF. The share sheet of the system offers its print service (AirPrint, Android printing). | Calls SharePDF. |
| Other platforms, and iOS and Android before Delphi 10.3 | Does nothing. | Hidden, with the Print button. |

The Export button and its menu are desktop only: they exist on Windows and macOS, where an item shows a save dialog and exports the report. On iOS and Android the button is hidden, because the Save PDF button already shares the PDF, and ExportWithDialog returns False without a dialog. ExportToFile, ExportFormats, OnExport and the kept prepared pages work on every platform. The Find and Thumbnails buttons work on every platform; on macOS Cmd+F shows the find bar as Ctrl+F does.

The parameters dialog is desktop only too. On Windows and macOS, Prepare, PromptParameters and the Parameters button show it. On iOS and Android there is no dialog and the Parameters button is hidden, like Export. OnPromptParameters runs on every platform, so handle it there to ask for the values your own way. Without a handler, Prepare goes on with the values that are set, and a required parameter without value raises ESgcReportParameterError. See Report parameters.

### Android: Secure File Sharing

On Android, SharePDF passes the file to the other apps through a FileProvider URI (`TAndroidHelper.JFileToJURI`). Turn on **Secure File Sharing** in Project > Options > Application > Entitlement List for the Android targets, and keep the file under the external storage of the app (the default `TPath.GetPublicPath` is). Without the entitlement the share sheet cannot open the file.

### Report parameters

The prompt works as in TsgcReportPreviewVCL: with the default ParameterPrompt rppAuto, Prepare asks for the parameters when one has no value, OnPromptParameters runs first, and a cancelled prompt keeps the pages shown before. The Parameters button comes right after the place of Export, which it keeps also when Export is hidden, and it is disabled while Prepare runs. A click asks for the parameters and prepares the report again without asking a second time.

The dialog (Windows and macOS) has one row per parameter with Caption or Name as the label, " *" when Required, twelve rows visible, a red message under the rows and OK and Cancel. It is mirrored when the report is right to left (Delphi XE6 and later). The editors:

| Parameter | Editor |
| --- | --- |
| A value list (Values or ListSourceName), one value | A TComboBox. "(none)" comes first when the parameter is not Required. |
| A value list, MultiValue | A TListBox with check boxes. |
| MultiValue without a value list | A TMemo, one value per line. |
| rpdtBoolean | A TCheckBox. When the parameter is not Required, no value is shown as the text "(none)" next to an unchecked box: a click goes from unchecked to checked, to "(none)" and back to unchecked. |
| rpdtDate | A TDateEdit. When the parameter is not Required its check box clears the value (Delphi XE6 and later). A required date without value shows today. |
| rpdtDateTime | A TDateEdit and a TTimeEdit. |
| rpdtString, rpdtInteger, rpdtFloat | A TEdit. A float also accepts the decimal separator of the user. |

The values are filled, checked and saved as in the VCL dialog.

| Member | Description |
| --- | --- |
| sgcReportPromptParametersFMX(aEngine: TsgcReportEngine; aOwner: TComponent = nil): Boolean | Shows the parameters dialog modally for aEngine. True when the user pressed OK. Windows and macOS only: False on iOS and Android. |
| TsgcFMXReportParametersDialog | The dialog, a form built in code: LoadParameters(aEngine), Check: Boolean, SaveParameters(aEngine), EditorCount, Editors[aIndex], Status, OKButton and CancelButton. |

### Example

```pascal
uses
  System.IOUtils, FMX.Graphics;

procedure ShareReport(aPreview: TsgcReportPreviewFMX);
begin
  aPreview.Prepare;
  // iOS and Android: share sheet (print, mail, files); False elsewhere
  if not aPreview.SharePDF then
    aPreview.SaveToPDF(TPath.Combine(TPath.GetDocumentsPath, 'report.pdf'));
end;

procedure SaveThumbnail(aPreview: TsgcReportPreviewFMX);
var
  oBitmap: TBitmap;
begin
  oBitmap := TBitmap.Create;
  try
    // first page (0 based) at 300 x 424 pixels
    aPreview.RenderPage(0, 300, 424, oBitmap);
    oBitmap.SaveToFile(TPath.Combine(TPath.GetDocumentsPath, 'page1.png'));
  finally
    oBitmap.Free;
  end;
end;
```

See How to: a mobile FMX report for a full example, including the deployment of a font on iOS and Android.

### Example: Export and Find

The handler names the Excel sheet. See How To: Find Text, Show Thumbnails and Export from the Preview.

```pascal
procedure TMainForm.sgcPreviewExport(Sender: TObject;
  aFormat: TsgcReportPreviewFMXExportFormat; aExport: TComponent;
  var aFileName: string; var aCancel: Boolean);
begin
  // set the options of the export before it writes
  if aFormat = rfxXLSX then
    TsgcReportXLSXExport(aExport).SheetName := 'Orders';
end;

procedure TMainForm.ExportReport;
begin
  // the Export button offers PDF and Excel only (Windows and macOS)
  sgcPreview.ExportFormats := [rfxPDF, rfxXLSX];
  sgcPreview.OnExport := sgcPreviewExport;
  sgcPreview.ShowThumbnails := True;
  sgcPreview.Prepare;
  // ExportToFile works on every platform
  sgcPreview.ExportToFile(rfxXLSX, TPath.Combine(TPath.GetDocumentsPath,
    'report.xlsx'));
  // find a word in the shown report, as the find bar does
  if sgcPreview.SearchText('Total') then
    sgcPreview.SearchNext;
end;
```

### Example: Report parameters

The handler gives the value of a required parameter on every platform, so no dialog is shown. See How To: Report Parameters.

```pascal
procedure TPromptHandler.DoPromptParameters(Sender: TObject;
  aEngine: TsgcReportEngine; var aHandled, aAccept: Boolean);
begin
  // the application gives the values its own way (on iOS and Android too);
  // leave aHandled False to show the built in dialog (Windows and macOS),
  // set aAccept False to cancel the Prepare
  aEngine.SetParameterValue('Customer', 'ACME');
  aHandled := True;
  aAccept := True;
end;

// a report with a required :Customer parameter
oParameter := oReport.Parameters.Add;
oParameter.Name := 'Customer';
oParameter.Caption := 'Customer name';
oParameter.Required := True;
oItem.Text.Text := 'Customer: [:Customer]';
oEngine.Report := oReport;
oPreview := TsgcReportPreviewFMX.Create(oForm);
oPreview.Parent := oForm;
oPreview.Align := TAlignLayout.Client;
oPreview.Engine := oEngine;
// rppAuto (default) asks when a parameter has no value, rppAlways on
// every Prepare, rppNever never
oPreview.ParameterPrompt := rppAlways;
oPreview.OnPromptParameters := oHandler.DoPromptParameters;
// the prompt runs before Prepare; the Parameters button asks again
oPreview.Prepare;
Write(oEngine.ParameterValues.Text); // Customer=ACME
```

```pascal
procedure AskAndPrepare(aEngine: TsgcReportEngine;
  aPreview: TsgcReportPreviewFMX; aOwner: TComponent);
begin
  // the built in dialog, shown directly (Windows and macOS; False on
  // iOS and Android)
  if sgcReportPromptParametersFMX(aEngine, aOwner) then
    aPreview.Prepare;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `FontManager: TsgcReportFontManager` | [TsgcReportFontManager](../types/TsgcReportFontManager.md) | `__property TsgcReportFontManager * FontManager;` | Not published (public). See LoadPrepared. |
| `PageCount: Integer (read-only)` | `Integer` | `__property int PageCount /* read-only */;` | Not published (public), read-only. |
| `CurrentPage: Integer` | `Integer` | `__property int CurrentPage;` | Not published (public). 1-based. |
| `Zoom: Double` | `Double` | `__property double Zoom;` | Not published (public). Percent, 100 is actual size. |
| `Viewer: TsgcPDFViewerFMX (read-only)` | [TsgcPDFViewerFMX](../types/TsgcPDFViewerFMX.md) | `__property TsgcPDFViewerFMX * Viewer /* read-only */;` | Not published (public), read-only. |
| `SearchResults: Integer (read-only)` | `Integer` | `__property int SearchResults /* read-only */;` | Not published (public), read-only. The number of matches of the last search. |
| `SearchIndex: Integer (read-only)` | `Integer` | `__property int SearchIndex /* read-only */;` | Not published (public), read-only. The current match, 0 based, -1 without matches. |
| `FindBarVisible: Boolean` | `Boolean` | `__property bool FindBarVisible;` | Not published (public). Shows or hides the find bar under the toolbar. |
| `Thumbnails: TsgcPDFThumbnailViewFMX (read-only)` | [TsgcPDFThumbnailViewFMX](../types/TsgcPDFThumbnailViewFMX.md) | `__property TsgcPDFThumbnailViewFMX * Thumbnails /* read-only */;` | Not published (public), read-only. The thumbnails view of the side pane. |
| `PreparedPages: TsgcReportPreparedPages (read-only)` | [TsgcReportPreparedPages](../types/TsgcReportPreparedPages.md) | `__property TsgcReportPreparedPages * PreparedPages /* read-only */;` | Not published (public), read-only. The pages kept for the Export menu, owned by the preview, nil when none are kept. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Height` |  | `__property Height;` |  |
| `Margins` |  | `__property Margins;` |  |
| `Padding` |  | `__property Padding;` |  |
| `Position` |  | `__property Position;` |  |
| `Size` |  | `__property Size;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `Engine: TsgcReportEngine` | [TsgcReportEngine](../types/TsgcReportEngine.md) | `__property TsgcReportEngine * Engine;` | The engine Prepare runs. |
| `ShowToolbar: Boolean` | `Boolean` | `__property bool ShowToolbar;` | Shows the built-in navigation and zoom toolbar. |
| `ShowOutline: Boolean` | `Boolean` | `__property bool ShowOutline;` | Shows an outline pane with the bookmarks of the report next to the pages, with a splitter between them. The pane is hidden when the report has no bookmarks, and it is on the right when the form is right to left (Delphi XE6 and later). See Bookmarks and outline. |
| `ShowThumbnails: Boolean` | `Boolean` | `__property bool ShowThumbnails;` | Shows the page thumbnails (a TsgcPDFThumbnailViewFMX bound to Viewer, see TsgcPDFThumbnailView) in the side pane instead of the outline. The pane is shown only while a document is shown. The Thumbnails button of the toolbar switches it. |
| `ExportFormats: TsgcReportPreviewFMXExportFormats` | `TsgcReportPreviewFMXExportFormats` | `__property TsgcReportPreviewFMXExportFormats ExportFormats;` | The formats of the Export menu, always in this order. An empty set hides the Export button. The DOCX, ODT and RTF items exist only in the Registered edition. While the set holds a format other than PDF, Prepare keeps the prepared pages for the export (PreparedPages). ExportToFile accepts every format. |
| `ParameterPrompt: TsgcReportParameterPrompt` | [TsgcReportParameterPrompt](../types/TsgcReportParameterPrompt.md) | `__property TsgcReportParameterPrompt ParameterPrompt;` | When Prepare asks for the report parameters: rppAuto when a parameter has no value, rppAlways on every Prepare of a report that has parameters, rppNever never (the Parameters button is hidden then). Never at design time. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnExport: TsgcReportPreviewFMXExportEvent` | [TsgcReportPreviewFMXExportEvent](../types/TsgcReportPreviewFMXExportEvent.md) | `__property TsgcReportPreviewFMXExportEvent OnExport;` | Fires before every export with the export component of the format. Change its options or aFileName, or set aCancel to True to write nothing. |
| `OnPageChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnPageChange;` | Fires when the shown page changes. |
| `OnPromptParameters: TsgcReportPromptParametersEvent` | [TsgcReportPromptParametersEvent](../types/TsgcReportPromptParametersEvent.md) | `__property TsgcReportPromptParametersEvent OnPromptParameters;` | `procedure(Sender: TObject; aEngine: TsgcReportEngine; var aHandled, aAccept: Boolean)`. Fires every time the preview asks for the parameters, on every platform. Set the values with aEngine.SetParameterValue and aHandled to True to skip the dialog, or set aAccept to False to cancel. |

## Methods

Delphi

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

C++Builder

```cpp
void __fastcall Prepare();
bool __fastcall PromptParameters();
void __fastcall LoadPrepared(TsgcReportPreparedPages * aPages, bool aOwnsPages = False);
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
bool __fastcall ExportToFile(TsgcReportPreviewFMXExportFormat aFormat, const UnicodeString aFileName);
bool __fastcall ExportWithDialog(TsgcReportPreviewFMXExportFormat aFormat);
bool __fastcall SharePDF(const UnicodeString aFileName = '');
void __fastcall RenderPage(int aPageIndex, int aWidth, int aHeight, TBitmap * aBitmap);
bool __fastcall SearchText(const UnicodeString aText, bool aMatchCase = False, bool aWholeWord = False);
bool __fastcall SearchNext();
bool __fastcall SearchPrevious();
void __fastcall ClearSearch();
```

| Methods | Description |
| --- | --- |
| `Prepare` | Runs Engine.Prepare and shows the result. While it runs, the toolbar shows the page and record counts and a Cancel button (Esc does the same), which calls Engine.Cancel. A cancelled Prepare returns without an error and keeps the pages shown before, and Engine.Cancelled is True. A Prepare called while one runs is ignored. When ParameterPrompt asks for the report parameters, they are asked first, and a cancelled prompt returns before anything changes. See How To: Show Progress and Cancel a Long Report. |
| `PromptParameters` | Windows and macOS: OnPromptParameters first, else the parameters dialog, as in TsgcReportPreviewVCL; it does not call Prepare. iOS and Android: OnPromptParameters only, False when the handler does not handle the prompt. On every platform True at once without parameters, False while Prepare runs, and it asks also with ParameterPrompt rppNever. |
| `LoadPrepared` | Shows pages prepared elsewhere, rendered with FontManager, else Engine.FontManager, else an internal manager with the system fonts; pass the manager the pages were prepared with. With aOwnsPages False (the default) the caller keeps aPages and the Export menu offers PDF only. With True the preview owns aPages from then on, keeps them for the Export menu (PreparedPages) and frees them, also when the render raises. |
| `Clear` | Clears the preview. |
| `FirstPage` | Navigation. |
| `PriorPage` | Navigation. |
| `NextPage` | Navigation. |
| `LastPage` | Navigation. |
| `ZoomIn` | Zoom control. |
| `ZoomOut` | Zoom control. |
| `FitWidth` | Zoom control. |
| `FitPage` | Zoom control. |
| `Print` | Windows and macOS: prints every page through FMX.Printer. iOS and Android: calls SharePDF. Elsewhere it does nothing. |
| `SaveToPDF` | Writes the PDF shown by the preview, on every platform. |
| `ExportToFile` | Exports the shown report in aFormat after OnExport, on every platform. False when OnExport cancelled and while Prepare runs. |
| `ExportWithDialog` | Windows and macOS: shows a save dialog for the format, then calls ExportToFile; False when the dialog or OnExport cancelled. iOS and Android: runs the checks of ExportToFile and returns False without a dialog. |
| `SharePDF` | iOS and Android: writes the PDF to aFileName and opens the share sheet of the system (print, mail, files and the other apps that accept a PDF). An empty aFileName writes `report.pdf` to `TPath.GetTempPath` on iOS and to `TPath.GetPublicPath` on Android. On an iPad the popover is anchored to the root view. Returns False on the other platforms, where nothing is written. |
| `RenderPage` | Renders the page aPageIndex (0 based) of the shown PDF at aWidth x aHeight pixels on white into aBitmap, with the renderer of the viewer. It works on every platform and is the path Print uses. Raises EsgcReportPreviewFMX when the index is out of range. |
| `SearchText` | Searches the shown report, highlights every match and shows the first match at or after the current page. The text and the options are put into the find bar, which stays hidden. True when the text was found. An empty aText clears the search. Returns False while Prepare runs. |
| `SearchNext` | Show the next or the previous match and wrap around, as F3 and Shift+F3. With no search yet they search the text of the find bar, SearchPrevious backwards from the current page. |
| `SearchPrevious` | Show the next or the previous match and wrap around, as F3 and Shift+F3. With no search yet they search the text of the find bar, SearchPrevious backwards from the current page. |
| `ClearSearch` | Removes the matches and empties the result of the find bar. Prepare, LoadPrepared and Clear clear the search too. |

## Method details

### Prepare

Runs Engine.Prepare and shows the result. While it runs, the toolbar shows the page and record counts and a Cancel button (Esc does the same), which calls Engine.Cancel. A cancelled Prepare returns without an error and keeps the pages shown before, and Engine.Cancelled is True. A Prepare called while one runs is ignored. When ParameterPrompt asks for the report parameters, they are asked first, and a cancelled prompt returns before anything changes. See How To: Show Progress and Cancel a Long Report.

```pascal
procedure Prepare;
```

```cpp
void __fastcall Prepare();
```

### PromptParameters

Windows and macOS: OnPromptParameters first, else the parameters dialog, as in TsgcReportPreviewVCL; it does not call Prepare. iOS and Android: OnPromptParameters only, False when the handler does not handle the prompt. On every platform True at once without parameters, False while Prepare runs, and it asks also with ParameterPrompt rppNever.

```pascal
function PromptParameters: Boolean;
```

```cpp
bool __fastcall PromptParameters();
```

**Returns:** Boolean

### LoadPrepared

Shows pages prepared elsewhere, rendered with FontManager, else Engine.FontManager, else an internal manager with the system fonts; pass the manager the pages were prepared with. With aOwnsPages False (the default) the caller keeps aPages and the Export menu offers PDF only. With True the preview owns aPages from then on, keeps them for the Export menu (PreparedPages) and frees them, also when the render raises.

```pascal
procedure LoadPrepared(aPages: TsgcReportPreparedPages; aOwnsPages: Boolean = False);
```

```cpp
void __fastcall LoadPrepared(TsgcReportPreparedPages * aPages, bool aOwnsPages = False);
```

### Clear

Clears the preview.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### FirstPage

Navigation.

```pascal
procedure FirstPage;
```

```cpp
void __fastcall FirstPage();
```

### PriorPage

Navigation.

```pascal
procedure PriorPage;
```

```cpp
void __fastcall PriorPage();
```

### NextPage

Navigation.

```pascal
procedure NextPage;
```

```cpp
void __fastcall NextPage();
```

### LastPage

Navigation.

```pascal
procedure LastPage;
```

```cpp
void __fastcall LastPage();
```

### ZoomIn

Zoom control.

```pascal
procedure ZoomIn;
```

```cpp
void __fastcall ZoomIn();
```

### ZoomOut

Zoom control.

```pascal
procedure ZoomOut;
```

```cpp
void __fastcall ZoomOut();
```

### FitWidth

Zoom control.

```pascal
procedure FitWidth;
```

```cpp
void __fastcall FitWidth();
```

### FitPage

Zoom control.

```pascal
procedure FitPage;
```

```cpp
void __fastcall FitPage();
```

### Print

Windows and macOS: prints every page through FMX.Printer. iOS and Android: calls SharePDF. Elsewhere it does nothing.

```pascal
procedure Print(const aTitle: string = '');
```

```cpp
void __fastcall Print(const UnicodeString aTitle = '');
```

### SaveToPDF

Writes the PDF shown by the preview, on every platform.

```pascal
procedure SaveToPDF(const aFileName: string);
```

```cpp
void __fastcall SaveToPDF(const UnicodeString aFileName);
```

### ExportToFile

Exports the shown report in aFormat after OnExport, on every platform. False when OnExport cancelled and while Prepare runs.

```pascal
function ExportToFile(aFormat: TsgcReportPreviewFMXExportFormat; const aFileName: string): Boolean;
```

```cpp
bool __fastcall ExportToFile(TsgcReportPreviewFMXExportFormat aFormat, const UnicodeString aFileName);
```

**Returns:** Boolean

### ExportWithDialog

Windows and macOS: shows a save dialog for the format, then calls ExportToFile; False when the dialog or OnExport cancelled. iOS and Android: runs the checks of ExportToFile and returns False without a dialog.

```pascal
function ExportWithDialog(aFormat: TsgcReportPreviewFMXExportFormat): Boolean;
```

```cpp
bool __fastcall ExportWithDialog(TsgcReportPreviewFMXExportFormat aFormat);
```

**Returns:** Boolean

### SharePDF

iOS and Android: writes the PDF to aFileName and opens the share sheet of the system (print, mail, files and the other apps that accept a PDF). An empty aFileName writes `report.pdf` to `TPath.GetTempPath` on iOS and to `TPath.GetPublicPath` on Android. On an iPad the popover is anchored to the root view. Returns False on the other platforms, where nothing is written.

```pascal
function SharePDF(const aFileName: string = ''): Boolean;
```

```cpp
bool __fastcall SharePDF(const UnicodeString aFileName = '');
```

**Returns:** Boolean

### RenderPage

Renders the page aPageIndex (0 based) of the shown PDF at aWidth x aHeight pixels on white into aBitmap, with the renderer of the viewer. It works on every platform and is the path Print uses. Raises EsgcReportPreviewFMX when the index is out of range.

```pascal
procedure RenderPage(aPageIndex, aWidth, aHeight: Integer; aBitmap: TBitmap);
```

```cpp
void __fastcall RenderPage(int aPageIndex, int aWidth, int aHeight, TBitmap * aBitmap);
```

### SearchText

Searches the shown report, highlights every match and shows the first match at or after the current page. The text and the options are put into the find bar, which stays hidden. True when the text was found. An empty aText clears the search. Returns False while Prepare runs.

```pascal
function SearchText(const aText: string; aMatchCase: Boolean = False; aWholeWord: Boolean = False): Boolean;
```

```cpp
bool __fastcall SearchText(const UnicodeString aText, bool aMatchCase = False, bool aWholeWord = False);
```

### SearchNext

Show the next or the previous match and wrap around, as F3 and Shift+F3. With no search yet they search the text of the find bar, SearchPrevious backwards from the current page.

```pascal
function SearchNext: Boolean;
```

```cpp
bool __fastcall SearchNext();
```

### SearchPrevious

Show the next or the previous match and wrap around, as F3 and Shift+F3. With no search yet they search the text of the find bar, SearchPrevious backwards from the current page.

```pascal
function SearchPrevious: Boolean;
```

```cpp
bool __fastcall SearchPrevious();
```

### ClearSearch

Removes the matches and empties the result of the find bar. Prepare, LoadPrepared and Clear clear the search too.

```pascal
procedure ClearSearch;
```

```cpp
void __fastcall ClearSearch();
```

