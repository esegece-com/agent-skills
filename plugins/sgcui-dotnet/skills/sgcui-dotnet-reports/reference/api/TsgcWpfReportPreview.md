# TsgcWpfReportPreview

namespace: esegece.sgcReports
assembly: esegece.sgcReports.Wpf
host: Wpf
delphi: TsgcReportPreviewVCL, TsgcReportPreviewFMX (unit sgcReports_Preview_VCL)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

In .NET the three previews have the same buttons (rpbFind, rpbThumbnails and rpbExport of TsgcReportPreviewButton, TsgcWpfReportPreviewButton and TsgcAvaloniaReportPreviewButton), the same keys and the same SearchText, SearchNext, SearchPrevious, ClearSearch, ExportToFile and ExportWithDialog methods. LoadPrepared(aPages, aOwnsPages) is an overload next to LoadPrepared(aPages). Avalonia has ExportWithDialogAsync(aFormat), which returns `Task<bool>`, instead of ExportWithDialog.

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

In .NET the WinForms preview (TsgcWinFormsReportPreview), the WPF preview (TsgcWpfReportPreview) and the Avalonia preview (TsgcAvaloniaReportPreview) have the same ParameterPrompt property (TsgcReportParameterPrompt, rppAuto by default), the same Parameters button after Export and the same dialog rules. The dialogs are TsgcWinFormsReportParametersDialog, TsgcWpfReportParametersDialog and TsgcAvaloniaReportParametersDialog, with LoadParameters, Check, SaveParameters, EditorCount, Editors(aIndex), Status, OKButton and CancelButton. OnPromptParameters, a TsgcReportPromptParametersEvent `(object Sender, TsgcReportEngine aEngine, ref bool aHandled, ref bool aAccept)`, is a property in WinForms and an event in WPF and Avalonia. WinForms and WPF have PromptParameters() and the static functions `sgcReports_Preview_WinForms.sgcReportPromptParametersWinForms(aEngine, aOwner)`, where aOwner is an IWin32Window, and `sgcReports_Preview_Wpf.sgcReportPromptParametersWpf(aEngine, aOwner)`, where aOwner is a Window. In WPF the time of a date and time parameter is a text box (HH:mm). Avalonia has PromptParametersAsync(), which returns `Task<bool>`, and `sgcReports_Preview_Avalonia.sgcReportPromptParametersAsync(aEngine, aOwner)`. The Avalonia dialog needs a visible window: without one PromptParametersAsync returns False, and Prepare goes on with the values that are set, so a required parameter without value raises ESgcReportParameterError.

The handler gives the value of a required parameter, so no dialog is shown:

Show the built in dialog directly:

```csharp
static void DoPromptParameters(object Sender, TsgcReportEngine aEngine, ref bool aHandled, ref bool aAccept)
{
  aEngine.SetParameterValue("Customer", "ACME");
  aHandled = true;
  aAccept = true;
}

TsgcReportParameter oParameter = oReport.Parameters.Add();
oParameter.Name = "Customer";
oParameter.Caption = "Customer name";
oParameter.Required = true;
oItem.Text.Text = "Customer: [:Customer]";
oEngine.Report = oReport;
oPreview.Engine = oEngine; // the WinForms TsgcWinFormsReportPreview
oPreview.ParameterPrompt = TsgcReportParameterPrompt.rppAlways;
oPreview.OnPromptParameters = DoPromptParameters; // WPF and Avalonia: +=
oPreview.Prepare(); // the prompt runs first; the Parameters button asks again
Console.WriteLine("pages=" + oPreview.PageCount + " values=" + oEngine.ParameterValues.Text.Trim());
// pages=1 values=Customer=ACME
```

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="clr-namespace:esegece.sgcReports;assembly=esegece.sgcReports.Wpf"

<sgc:TsgcWpfReportPreview x:Name="WpfReportPreview1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `int CurrentPage { get; set; }` | `int` | Not published (public). 1-based, 0 when nothing is shown. |
| `TsgcReportEngine Engine { get; set; }` | `TsgcReportEngine` | The engine Prepare runs. |
| `HashSet<TsgcWpfReportPreviewExportFormat> ExportFormats { get; set; }` | `HashSet<TsgcWpfReportPreviewExportFormat>` | The formats of the Export menu, always in this order. An empty set hides the Export button. The DOCX, ODT and RTF items exist only in the Registered edition. While the set holds a format other than PDF, Prepare keeps the prepared pages for the export (PreparedPages). The set filters the menu only: ExportToFile accepts every format. |
| `bool FindBarVisible { get; set; }` | `bool` | Not published (public). Shows or hides the find bar under the toolbar. Hiding it keeps the matches; Esc in the preview hides it and clears them. |
| `TsgcReportFontManager FontManager { get; set; }` | [TsgcReportFontManager](../types/TsgcReportFontManager.md) | Not published (public). See LoadPrepared. |
| `int PageCount { get; }` | `int` | Not published (public), read-only. |
| `TsgcReportParameterPrompt ParameterPrompt { get; set; }` | [TsgcReportParameterPrompt](../types/TsgcReportParameterPrompt.md) | When Prepare asks for the report parameters before it prepares the report: rppAuto when a parameter has no value (Engine.NeedsParameterPrompt), rppAlways on every Prepare of a report that has parameters, rppNever never. rppNever also hides the Parameters button. The prompt never runs at design time. See Report parameters. |
| `TsgcReportPreparedPages PreparedPages { get; }` | [TsgcReportPreparedPages](../types/TsgcReportPreparedPages.md) | Not published (public), read-only. The pages the preview keeps for the Export menu, owned by the preview: kept by Prepare while ExportFormats holds a format other than PDF, or handed over with LoadPrepared(aPages, True). nil when no pages are kept. Do not free them. |
| `int SearchIndex { get; }` | `int` | Not published (public), read-only. The current match, 0 based, -1 without matches. |
| `int SearchResults { get; }` | `int` | Not published (public), read-only. The number of matches of the last search, 0 without a search. |
| `bool ShowOutline { get; set; }` | `bool` | Shows an outline pane (a TsgcPDFOutlineView) with the bookmarks of the report next to the pages, with a splitter between them. The pane is hidden when the report has no bookmarks, and it is on the right when BiDiMode is bdRightToLeft. See Bookmarks and outline. |
| `bool ShowThumbnails { get; set; }` | `bool` | Shows the page thumbnails (a TsgcPDFThumbnailView bound to Viewer) in the side pane instead of the outline, on the same side and with the same splitter. The pane is shown only while a document is shown. False shows the outline again. The Thumbnails button of the toolbar switches it. See How To: Find Text, Show Thumbnails and Export from the Preview. |
| `bool ShowToolbar { get; set; }` | `bool` | Shows the built-in navigation and zoom toolbar. |
| `TsgcWpfPDFThumbnailView Thumbnails { get; }` | [TsgcWpfPDFThumbnailView](../types/TsgcWpfPDFThumbnailView.md) | Not published (public), read-only. The thumbnails view of the side pane, for its options such as ThumbnailWidth. It is bound to Viewer once the preview has a window. |
| `TsgcWpfPDFViewer Viewer { get; }` | [TsgcWpfPDFViewer](../types/TsgcWpfPDFViewer.md) | Not published (public), read-only. The underlying sgcPDF viewer. |
| `double Zoom { get; set; }` | `double` | Not published (public). Percent, 100 is actual size. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnExport` | [TsgcWpfReportPreviewExportEvent](../types/TsgcWpfReportPreviewExportEvent.md) | Fires before every export (Export menu, ExportWithDialog and ExportToFile) with the export component of the format. Change its options or aFileName, or set aCancel to True to write nothing. |
| `OnPageChange` | [TNotifyEvent](../types/TNotifyEvent.md) | Fires when the shown page changes. |
| `OnPromptParameters` | [TsgcReportPromptParametersEvent](../types/TsgcReportPromptParametersEvent.md) | `procedure(Sender: TObject; aEngine: TsgcReportEngine; var aHandled, aAccept: Boolean)`. Fires every time the preview asks for the parameters, before the dialog. aHandled starts False and aAccept True. Set the values with aEngine.SetParameterValue and aHandled to True to skip the dialog, or set aAccept to False to cancel. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Clear()` | `void` | Clears the preview. |
| `void ClearSearch()` | `void` | Removes the matches and empties the result of the find bar. Prepare, LoadPrepared and Clear clear the search too. |
| `void Dispose()` | `void` | |
| `bool ExportToFile(TsgcWpfReportPreviewExportFormat aFormat, string aFileName)` | `bool` | Creates the export component of aFormat with its defaults, fires OnExport and writes aFileName only after the export succeeded, so a failed export leaves no partial file. PNG and SVG write the current page. Returns False when OnExport cancelled and while Prepare runs. |
| `bool ExportWithDialog(TsgcWpfReportPreviewExportFormat aFormat)` | `bool` | Shows a save dialog for the format, then calls ExportToFile. Returns False when the dialog or OnExport cancelled. The items of the Export menu call it. |
| `void FirstPage()` | `void` | Navigation. |
| `void FitPage()` | `void` | Zoom control. |
| `void FitWidth()` | `void` | Zoom control. |
| `void LastPage()` | `void` | Navigation. |
| `void LoadPrepared(TsgcReportPreparedPages aPages)` | `void` | Shows pages prepared elsewhere, rendered with FontManager, else Engine.FontManager, else an internal manager with the system fonts; pass the manager the pages were prepared with. With aOwnsPages False (the default) the caller keeps aPages and the Export menu offers PDF only. With True the preview owns aPages from then on, keeps them for the Export menu (PreparedPages) and frees them, also when the render raises. |
| `void LoadPrepared(TsgcReportPreparedPages aPages, bool aOwnsPages)` | `void` | Shows pages prepared elsewhere, rendered with FontManager, else Engine.FontManager, else an internal manager with the system fonts; pass the manager the pages were prepared with. With aOwnsPages False (the default) the caller keeps aPages and the Export menu offers PDF only. With True the preview owns aPages from then on, keeps them for the Export menu (PreparedPages) and frees them, also when the render raises. |
| `void NextPage()` | `void` | Navigation. |
| `byte[] PDFBytes()` | `byte[]` | |
| `void Prepare()` | `void` | Runs Engine.Prepare and shows the result. While it runs, the toolbar shows the page and record counts and a Cancel button (Esc does the same), which calls Engine.Cancel. A cancelled Prepare returns without an error and keeps the pages shown before, and Engine.Cancelled is True. A Prepare called while one runs is ignored. When ParameterPrompt asks for the report parameters, they are asked first, and a cancelled prompt returns before anything changes. See How To: Show Progress and Cancel a Long Report. |
| `void Print(string aTitle)` | `void` | Prints the shown document. |
| `bool PrintWithDialog(string aTitle)` | `bool` | |
| `void PriorPage()` | `void` | Navigation. |
| `bool PromptParameters()` | `bool` | Asks for the report parameters now: OnPromptParameters first, else the parameters dialog. True when the values were accepted, which are then in Engine.ParameterValues; it does not call Prepare. True at once when the report has no parameters. False when the user cancelled and while Prepare runs. It asks also with ParameterPrompt rppNever. Raises EsgcReportPreview when Engine is not assigned, like Prepare. |
| `void SaveToPDF(string aFileName)` | `void` | Writes the PDF shown by the preview. |
| `bool SearchNext()` | `bool` | Show the next or the previous match and wrap around, as F3 and Shift+F3. With no search yet they search the text of the find bar, SearchPrevious backwards from the current page. |
| `bool SearchPrevious()` | `bool` | Show the next or the previous match and wrap around, as F3 and Shift+F3. With no search yet they search the text of the find bar, SearchPrevious backwards from the current page. |
| `bool SearchText(string aText, bool aMatchCase, bool aWholeWord)` | `bool` | Searches the shown report, highlights every match and shows the first match at or after the current page. The text and the options are put into the find bar, which stays hidden. True when the text was found. An empty aText clears the search. Returns False while Prepare runs. |
| `void ZoomIn()` | `void` | Zoom control. |
| `void ZoomOut()` | `void` | Zoom control. |

