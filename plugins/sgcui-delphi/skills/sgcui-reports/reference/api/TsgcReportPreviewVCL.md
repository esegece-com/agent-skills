# TsgcReportPreviewVCL

unit: sgcReports_Preview_VCL

Add `sgcReports_Preview_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Preview_VCL

VCL preview panel with navigation, zoom, print, PDF export, text search, page thumbnails and an Export menu. Descends from `TCustomPanel` and hosts a `TsgcPDFViewerControl` internally, so a report is always rendered to PDF for preview.

### Find, Thumbnails and Export

The toolbar has three buttons after Save as PDF, with the values rpbFind, rpbThumbnails and rpbExport of TsgcReportPreviewButton. They are disabled while nothing is shown and while Prepare runs. See How To: Find Text, Show Thumbnails and Export from the Preview.

| Button | Description |
| --- | --- |
| Find | Shows the find bar under the toolbar: the text, Previous and Next, Match case, Whole word, the result ("2 of 5" or "No matches") and a close button. Ctrl+F shows it too. Enter and F3 go to the next match, Shift+Enter and Shift+F3 to the previous one, and Esc hides the bar and clears the matches. The keys work while the focus is inside the preview. |
| Thumbnails | Switches ShowThumbnails. The button stays down while the thumbnails are shown. |
| Export | Opens a menu with the formats of ExportFormats. The PDF item is always enabled; the other items need kept prepared pages (PreparedPages). An item shows a save dialog and exports the report (ExportWithDialog). |

ExportToFile and ExportWithDialog raise EsgcReportPreview with "The DOCX export is not available in this edition", "The ODT export is not available in this edition" and "The RTF export is not available in this edition" for rpxDOCX, rpxODT and rpxRTF in the Community edition, "There is no report to save" when nothing is shown, "There are no prepared pages to export: call Prepare or LoadPrepared with aOwnsPages True" for a format other than PDF without kept pages, and "The export has no file name" when OnExport empties aFileName. The errors of the export itself reach the caller with their own class.

### Report parameters

A report can declare typed parameters. With the default ParameterPrompt rppAuto, Prepare first asks for their values when a parameter has no value in Engine.ParameterValues. Cancel returns before anything changes: the pages shown before stay and no error is raised. See How To: Report Parameters.

- **Parameters button**: a toolbar button right after Export, which keeps its place also when Export is hidden, with the hint "Change the report parameters". It is visible when ParameterPrompt is not rppNever and the report of Engine has parameters, and it is disabled while Prepare runs. A click asks for the parameters (PromptParameters) and, when they are accepted, prepares the report again without asking a second time. The button is not a value of TsgcReportPreviewButton.
- **OnPromptParameters** runs first. The application gives the values its own way and sets aHandled to True, so no dialog is shown, or sets aAccept to False to cancel.
- **The dialog** has one row per parameter, in the order of the report, with Caption (or Name when Caption is empty) as the label and " *" after it when the parameter is Required. Twelve rows are visible, then the rows scroll. OK checks every row first: a required parameter without value shows "Customer: a value is required", a value that is not valid for the data type shows "Customer: the value is not valid", in red under the rows, and the dialog stays open. The message names the caption, never the value. The dialog is mirrored when the report is right to left.

| Parameter | Editor |
| --- | --- |
| A value list (Values or ListSourceName), one value | A drop down list. "(none)" comes first when the parameter is not Required. |
| A value list, MultiValue | A list with a check box per value. |
| MultiValue without a value list | A memo, one value per line. |
| rpdtBoolean | A check box. When the parameter is not Required the box has a third, grayed state, which is no value. |
| rpdtDate | A date picker. When the parameter is not Required its check box clears the value. A required date without value shows today. |
| rpdtDateTime | A date picker and a time picker. |
| rpdtString, rpdtInteger, rpdtFloat | An edit box. A float also accepts the decimal separator of the user. |

The dialog is filled from Engine.ParameterValues and, for a parameter without a line there, from its default (Engine.GetParameterDefault). A line `Name=` is no value, and the default is not used then. A value that is not in the value list is dropped. OK writes every row with Engine.SetParameterValue: no value writes `Name=`, several values a variant array.

| Member | Description |
| --- | --- |
| sgcReportPromptParametersVCL(aEngine: TsgcReportEngine; aOwner: TComponent = nil): Boolean | Shows the parameters dialog modally for aEngine. True when the user pressed OK and the values were saved. The preview calls it with its parent form. |
| TsgcVCLReportParametersDialog | The dialog, a form built in code: LoadParameters(aEngine), Check: Boolean, SaveParameters(aEngine), EditorCount, Editors[aIndex], Status, OKButton and CancelButton, for an application that shows or drives the dialog itself. |

The VCL designer previews through this component, so a report with parameters prompts in its Preview tab too.

The handler gives the value of a required parameter, so no dialog is shown:

```pascal
procedure TPromptHandler.DoPromptParameters(Sender: TObject;
  aEngine: TsgcReportEngine; var aHandled, aAccept: Boolean);
begin
  // the application gives the values its own way; leave aHandled False to
  // show the built in dialog, set aAccept False to cancel the Prepare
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
oPreview.Engine := oEngine;
// rppAuto (default) asks when a parameter has no value, rppAlways on
// every Prepare, rppNever never
oPreview.ParameterPrompt := rppAlways;
oPreview.OnPromptParameters := oHandler.DoPromptParameters;
// the prompt runs before Prepare; the Parameters button asks again
oPreview.Prepare;
Write(oEngine.ParameterValues.Text); // Customer=ACME
```

Show the built in dialog directly:

```pascal
procedure AskAndPrepare(aEngine: TsgcReportEngine;
  aPreview: TsgcReportPreviewVCL; aOwner: TComponent);
begin
  // the built in dialog, shown directly
  if sgcReportPromptParametersVCL(aEngine, aOwner) then
    aPreview.Prepare;
end;
```

### Example

```pascal
sgcPreview.Engine := sgcEngine;
sgcPreview.Prepare;
lblStatus.Caption := Format('%d pages prepared', [sgcPreview.PageCount]);
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `SearchResults: Integer (read-only)` | `Integer` | `__property int SearchResults /* read-only */;` | Not published (public), read-only. The number of matches of the last search, 0 without a search. |
| `SearchIndex: Integer (read-only)` | `Integer` | `__property int SearchIndex /* read-only */;` | Not published (public), read-only. The current match, 0 based, -1 without matches. |
| `FindBarVisible: Boolean` | `Boolean` | `__property bool FindBarVisible;` | Not published (public). Shows or hides the find bar under the toolbar. Hiding it keeps the matches; Esc in the preview hides it and clears them. |
| `Thumbnails: TsgcPDFThumbnailView (read-only)` | [TsgcPDFThumbnailView](../types/TsgcPDFThumbnailView.md) | `__property TsgcPDFThumbnailView * Thumbnails /* read-only */;` | Not published (public), read-only. The thumbnails view of the side pane, for its options such as ThumbnailWidth. It is bound to Viewer once the preview has a window. |
| `PreparedPages: TsgcReportPreparedPages (read-only)` | [TsgcReportPreparedPages](../types/TsgcReportPreparedPages.md) | `__property TsgcReportPreparedPages * PreparedPages /* read-only */;` | Not published (public), read-only. The pages the preview keeps for the Export menu, owned by the preview: kept by Prepare while ExportFormats holds a format other than PDF, or handed over with LoadPrepared(aPages, True). nil when no pages are kept. Do not free them. |
| `FontManager: TsgcReportFontManager` | [TsgcReportFontManager](../types/TsgcReportFontManager.md) | `__property TsgcReportFontManager * FontManager;` | Not published (public). See LoadPrepared. |
| `PageCount: Integer (read-only)` | `Integer` | `__property int PageCount /* read-only */;` | Not published (public), read-only. |
| `CurrentPage: Integer` | `Integer` | `__property int CurrentPage;` | Not published (public). 1-based, 0 when nothing is shown. |
| `Zoom: Double` | `Double` | `__property double Zoom;` | Not published (public). Percent, 100 is actual size. |
| `Viewer: TsgcPDFViewerControl (read-only)` | [TsgcPDFViewerControl](../types/TsgcPDFViewerControl.md) | `__property TsgcPDFViewerControl * Viewer /* read-only */;` | Not published (public), read-only. The underlying sgcPDF viewer. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Engine: TsgcReportEngine` | [TsgcReportEngine](../types/TsgcReportEngine.md) | `__property TsgcReportEngine * Engine;` | The engine Prepare runs. |
| `ShowToolbar: Boolean` | `Boolean` | `__property bool ShowToolbar;` | Shows the built-in navigation and zoom toolbar. |
| `ShowOutline: Boolean` | `Boolean` | `__property bool ShowOutline;` | Shows an outline pane (a TsgcPDFOutlineView) with the bookmarks of the report next to the pages, with a splitter between them. The pane is hidden when the report has no bookmarks, and it is on the right when BiDiMode is bdRightToLeft. See Bookmarks and outline. |
| `ShowThumbnails: Boolean` | `Boolean` | `__property bool ShowThumbnails;` | Shows the page thumbnails (a TsgcPDFThumbnailView bound to Viewer) in the side pane instead of the outline, on the same side and with the same splitter. The pane is shown only while a document is shown. False shows the outline again. The Thumbnails button of the toolbar switches it. See How To: Find Text, Show Thumbnails and Export from the Preview. |
| `ExportFormats: TsgcReportPreviewExportFormats` | `TsgcReportPreviewExportFormats` | `__property TsgcReportPreviewExportFormats ExportFormats;` | The formats of the Export menu, always in this order. An empty set hides the Export button. The DOCX, ODT and RTF items exist only in the Registered edition. While the set holds a format other than PDF, Prepare keeps the prepared pages for the export (PreparedPages). The set filters the menu only: ExportToFile accepts every format. |
| `ParameterPrompt: TsgcReportParameterPrompt` | [TsgcReportParameterPrompt](../types/TsgcReportParameterPrompt.md) | `__property TsgcReportParameterPrompt ParameterPrompt;` | When Prepare asks for the report parameters before it prepares the report: rppAuto when a parameter has no value (Engine.NeedsParameterPrompt), rppAlways on every Prepare of a report that has parameters, rppNever never. rppNever also hides the Parameters button. The prompt never runs at design time. See Report parameters. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |
| `OnPageChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnPageChange;` | Fires when the shown page changes. |
| `OnExport: TsgcReportPreviewExportEvent` | [TsgcReportPreviewExportEvent](../types/TsgcReportPreviewExportEvent.md) | `__property TsgcReportPreviewExportEvent OnExport;` | Fires before every export (Export menu, ExportWithDialog and ExportToFile) with the export component of the format. Change its options or aFileName, or set aCancel to True to write nothing. |
| `OnPromptParameters: TsgcReportPromptParametersEvent` | [TsgcReportPromptParametersEvent](../types/TsgcReportPromptParametersEvent.md) | `__property TsgcReportPromptParametersEvent OnPromptParameters;` | `procedure(Sender: TObject; aEngine: TsgcReportEngine; var aHandled, aAccept: Boolean)`. Fires every time the preview asks for the parameters, before the dialog. aHandled starts False and aAccept True. Set the values with aEngine.SetParameterValue and aHandled to True to skip the dialog, or set aAccept to False to cancel. |

## Methods

Delphi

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

C++Builder

```cpp
void __fastcall Prepare();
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
bool __fastcall ExportToFile(TsgcReportPreviewExportFormat aFormat, const UnicodeString aFileName);
bool __fastcall ExportWithDialog(TsgcReportPreviewExportFormat aFormat);
bool __fastcall PromptParameters();
bool __fastcall SearchText(const UnicodeString aText, bool aMatchCase = False, bool aWholeWord = False);
bool __fastcall SearchNext();
bool __fastcall SearchPrevious();
void __fastcall ClearSearch();
```

| Methods | Description |
| --- | --- |
| `Prepare` | Runs Engine.Prepare and shows the result. While it runs, the toolbar shows the page and record counts and a Cancel button (Esc does the same), which calls Engine.Cancel. A cancelled Prepare returns without an error and keeps the pages shown before, and Engine.Cancelled is True. A Prepare called while one runs is ignored. When ParameterPrompt asks for the report parameters, they are asked first, and a cancelled prompt returns before anything changes. See How To: Show Progress and Cancel a Long Report. |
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
| `Print` | Prints the shown document. |
| `SaveToPDF` | Writes the PDF shown by the preview. |
| `ExportToFile` | Creates the export component of aFormat with its defaults, fires OnExport and writes aFileName only after the export succeeded, so a failed export leaves no partial file. PNG and SVG write the current page. Returns False when OnExport cancelled and while Prepare runs. |
| `ExportWithDialog` | Shows a save dialog for the format, then calls ExportToFile. Returns False when the dialog or OnExport cancelled. The items of the Export menu call it. |
| `PromptParameters` | Asks for the report parameters now: OnPromptParameters first, else the parameters dialog. True when the values were accepted, which are then in Engine.ParameterValues; it does not call Prepare. True at once when the report has no parameters. False when the user cancelled and while Prepare runs. It asks also with ParameterPrompt rppNever. Raises EsgcReportPreview when Engine is not assigned, like Prepare. |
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

Prints the shown document.

```pascal
procedure Print(const aTitle: string = '');
```

```cpp
void __fastcall Print(const UnicodeString aTitle = '');
```

### SaveToPDF

Writes the PDF shown by the preview.

```pascal
procedure SaveToPDF(const aFileName: string);
```

```cpp
void __fastcall SaveToPDF(const UnicodeString aFileName);
```

### ExportToFile

Creates the export component of aFormat with its defaults, fires OnExport and writes aFileName only after the export succeeded, so a failed export leaves no partial file. PNG and SVG write the current page. Returns False when OnExport cancelled and while Prepare runs.

```pascal
function ExportToFile(aFormat: TsgcReportPreviewExportFormat; const aFileName: string): Boolean;
```

```cpp
bool __fastcall ExportToFile(TsgcReportPreviewExportFormat aFormat, const UnicodeString aFileName);
```

### ExportWithDialog

Shows a save dialog for the format, then calls ExportToFile. Returns False when the dialog or OnExport cancelled. The items of the Export menu call it.

```pascal
function ExportWithDialog(aFormat: TsgcReportPreviewExportFormat): Boolean;
```

```cpp
bool __fastcall ExportWithDialog(TsgcReportPreviewExportFormat aFormat);
```

### PromptParameters

Asks for the report parameters now: OnPromptParameters first, else the parameters dialog. True when the values were accepted, which are then in Engine.ParameterValues; it does not call Prepare. True at once when the report has no parameters. False when the user cancelled and while Prepare runs. It asks also with ParameterPrompt rppNever. Raises EsgcReportPreview when Engine is not assigned, like Prepare.

```pascal
function PromptParameters: Boolean;
```

```cpp
bool __fastcall PromptParameters();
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

