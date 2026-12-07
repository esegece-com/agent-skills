# TsgcVCLReportDesigner

unit: sgcReports_Designer_VCL

Add `sgcReports_Designer_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Designer_VCL. **Package:** sgcReportsDesignerVCL. **Edition:** Registered only (`SGC_REPORTS_ADVANCED`), see Editions.

The native end-user report designer for VCL applications. It is a composite panel (descends from `TCustomPanel`) with a toolbar, the Toolbox, Outline and Data tabs, a design surface with rulers and scroll bars, a property inspector, and Design and Preview tabs. Drop it on a form, assign `Engine`, add the data sources, and your users can edit the report, save it as a JSON definition and preview the result without leaving the application.

The panel is a host over the platform neutral designer units (`sgcReportDesign_*`, package sgcReportsDesigner): the document with its selection and undo history, the renderer, the rulers, the controller, the inspector, the outline and the palette. TsgcFMXReportDesigner is the FireMonkey twin over the same units.

### What the user can do

- Toolbar: New, New from base report..., Open, Import..., Save, Undo, Redo, align left, center, right, top, middle and bottom, distribute horizontally and vertically, zoom out, zoom in and zoom 100%.
- Drag an item kind from the Toolbox, or a field from the Data tree, onto a band. Every drop is one undo step. The Toolbox lists the built-in kinds (text, rich text, image, line, shape, barcode, subreport, page break, crosstab, table) and every custom item type registered in the application, such as the Chart and PivotTable items of the bridges.
- Select, move and resize items on the surface, and edit their properties in the inspector. Texts and rich text markup open a multi-line editor, colours and fonts open the standard VCL dialogs, pictures open a file dialog. Enumerations, data fields, data sources and styles show their choices in a drop down list (the arrow button, or Alt+Down in the editor); Up and Down step through the values of an enumeration.
- Edit the report script: the **Script** row of the report (nothing selected) opens the script editor with its **...** button. The editor uses a fixed width font, Tab inserts two spaces, **Check** compiles the script and moves the caret to the first error, and a label shows the caret position as `Line L, column C`. **OK** checks the script first: on an error the editor stays open with the message, and a second **OK** on the same text keeps the script with its error.
- Pick the procedures of the script events: the rows StartScript and FinishScript of the report, BeforePrintScript, AfterPrintScript and AfterDataScript of a band, and BeforePrintScript and AfterPrintScript of an item list an empty entry, the procedures of the script and **(new procedure)**. The last one appends an empty procedure named after the object and the event (for example `Detail1BeforePrint`) to the script and assigns it, in one undo step.
- Edit the report parameters: the **Parameters** row of the report (nothing selected) shows how many there are and opens the Parameters editor with its **...** button. The editor has a list (Name, Data type, Caption) with Add, Delete, Move up and Move down, and below it Name, Caption, Data type, Required, Multiple values, Default value (one value per line), Default expression, Values (value=caption lines), List data source, Value field and Display field. Add names the new parameter Parameter1, Parameter2 and so on. **OK** checks the parameters first (names, duplicates, defaults and Values lines for the data type, a list data source needs a value field): on an error the editor stays open, shows the message and selects the parameter. The change is one undo step. The Data tree lists the parameters in a Parameters folder; type `[:Name]` in an expression to use one.
- Edit tables: the **Table** row of a table item shows a summary such as `Rows: 2, columns: 3`, and its **...** button, or a double click on the item, opens the table editor with the grid of cells, buttons to insert rows above or below and columns left or right, delete them, merge and split cells, and the fields of the selected cell, row and column. See Tables in the designer.
- Switch to the Preview tab to prepare the report with the data of the engine. A report with parameters asks for their values there like TsgcReportPreviewVCL does (ParameterPrompt rppAuto). Set `Engine.ParameterValues`, or `OnPromptParameters` or `ParameterPrompt` of `Preview`, to give the values without the dialog.

### Inherited reports

The designer edits reports that inherit from a base report and saves only their differences, see Report inheritance.

- The toolbar button **New from base report...** (command `CS_RDV_CMD_NEW_INHERITED`) comes after New. It opens a JSON file and calls `NewInheritedReport`.
- Inherited pages, bands, items and styles are marked in the Outline tree and on the design surface. Inspector rows whose value differs from the base are shown in bold.
- Editing a property of an inherited object overrides it. The Name of an inherited object is read only.
- Inherited objects keep the order of the base: moving items to another band, changing the z order and moving a band skip them. New objects move freely.
- `SaveToFile` writes the base name relative to the report file. A folder that is not the folder of the base or a folder above it raises `ESgcReportDesignError` ("Save the report in the folder of its base report or above it") and nothing is written.
- A refused delete, or a refused save from the toolbar, is shown by `DoShowError(const aMessage: string)`, a protected virtual method that shows a warning message box. Override it to show the message another way.
- Cancel in `sgcShowReportDesigner` restores the report with its base.

### Import

The toolbar button **Import...** (command `CS_RDV_CMD_IMPORT`) comes after Open. It opens a file dialog for FastReport (.fr3), QuickReport (.dfm) and ReportBuilder (.rtm) files and calls the protected `DoImport(const aFileName: string)`:

- `ImportFromFile` converts the file with TsgcReportImporter and makes it the designer document, untitled and modified, with the first page shown and the undo history cleared. Like Open and New, the import is not an undo step.
- A file that can not be imported (unknown format, damaged file, missing file) is shown by `DoShowError`, and the report stays as it was.
- Otherwise `GetImportLines` builds the summary and the issue lines, and `DoShowImportIssues(aLines: TStrings)`, a protected virtual method, shows them in a modal window with a list and an OK button. Override it to show the issues another way. Nothing is shown at design time.
- The `Importer` property is the importer of the designer. Set `Importer.DataSourceMap`, `Importer.ReportName` or `Importer.Format` before the import, and read `Importer.ImportResult` after it.

The texts are the S_SGC_RDV_IMPORT, S_SGC_RDV_FILTER_IMPORT, S_SGC_RDV_IMPORT_CAPTION and S_SGC_RDV_IMPORT_SUMMARY strings of the ReportDesign language pack, translated into every language of the designer. See How to: import FastReport, QuickReport and ReportBuilder reports for an example.

### Keyboard

The design surface handles these keys. The surface is exposed to screen readers through UI Automation, with the bands and items as its children, and announces the selection, moves, resizes, band height changes, undo and redo.

| Keys | Action |
| --- | --- |
| Arrows | Move the selected items by 1 unit. |
| Shift+Arrows | Move the selected items by one grid step. |
| Ctrl+Arrows | Resize the selected items from the right or bottom edge by 1 unit: Right and Down grow, Left and Up shrink. |
| Ctrl+Shift+Arrows | The same resize by one grid step. |
| Alt+Shift+Arrows | Resize the selected items from the left or top edge by 1 unit, the right and bottom edges stay: Left and Up grow, Right and Down shrink. Add Ctrl for one grid step. |
| Ctrl+Up / Ctrl+Down | When a band is selected (no item): change the band height by 1 unit, the keyboard equivalent of the band splitter. Add Shift for one grid step. |
| Alt+Up / Alt+Down | Move the selected items to the previous or next band of the page in one undo step. An item taller than the free space is kept inside the band. |
| Tab / Shift+Tab | Select the next or previous item of the page. |
| Delete | Delete the selection. |
| Escape | Cancel the current drag, or clear the selection. |
| Ctrl+A, Ctrl+C, Ctrl+X, Ctrl+V | Select all, copy, cut and paste. |
| Ctrl+Z, Ctrl+Y, Ctrl+Shift+Z | Undo and redo. |

### TsgcVCLReportDesignerForm and helper functions

| Member | Description |
| --- | --- |
| TsgcVCLReportDesignerForm | A form built in code that hosts a TsgcVCLReportDesigner (property `Designer`) with OK and Cancel buttons. |
| sgcShowReportDesigner(aEngine: TsgcReportEngine): Boolean | Shows the designer modally for `aEngine.Report`. The data sources owned by the owner of the engine are registered. Returns True when the user accepted the changes; False restores the report. |
| sgcReportDesignerEditText(const aCaption: string; var aText: string): Boolean | A modal multi-line text editor. True when the user accepted. |
| sgcReportDesignerEditScript(var aText: string): Boolean | The modal script editor (TsgcVCLReportScriptEditor) for aText. True when the user accepted. |
| sgcReportDesignCheckScript(const aText: string; out aMessage: string; out aLine, aColumn, aPosition: Integer): Boolean | Unit sgcReportDesign_Inspector. Compiles a script without running it. False with the message and the 1 based line, column and character position of the first error. |
| TsgcVCLReportParametersEditor | The Parameters editor, a form built in code: CreateEditor(aOwner), LoadParameters(aParameters, aSources), SaveParameters(aParameters), Apply: Boolean, the properties Designer, Parameters (the copy it edits), ItemIndex, and its controls (List, NameEdit, PromptEdit, DataTypeCombo, DefaultMemo, DefaultExpressionEdit, RequiredCheck, MultiValueCheck, ValuesMemo, ListSourceCombo, ValueFieldCombo, DisplayFieldCombo, Status, AddButton, DeleteButton, UpButton, DownButton). With Designer assigned, OK applies through the inspector of the designer and keeps the editor open on an error. |
| sgcReportDesignerEditParameters(aParameters: TsgcReportParameters; aSources: TStrings): Boolean | The modal Parameters editor for aParameters, without a designer. aSources offers the list data sources: a name per line with the TsgcReportDataSource as its object. True when the user pressed OK. |
| TsgcVCLReportTableEditor | The table editor, a form built in code: CreateEditor(aOwner), LoadTable(aTable, aStyles, aSources) (set Designer first), SaveTable(aTable), SelectCells(aRow, aColumn, aRowSpan = 1, aColSpan = 1), Apply: Boolean, the properties Designer, ItemStyleName, Table (the copy it edits), SelectedRow, SelectedColumn, SelectedRowSpan and SelectedColSpan (read only, the range; the spans are 0 when nothing is selected), and its controls (Grid, DataSourceCombo, RepeatHeaderCheck, RowCountEdit, ColumnCountEdit, CellGroup, TextEdit, TextButton, FormatEdit, StyleCombo, HAlignCombo, VAlignCombo, HyperlinkEdit, RowHeaderCheck, HighlightsButton, RowKindCombo, RowHeightEdit, CanGrowCheck, RowStyleCombo, WidthModeCombo, WidthEdit, ColumnStyleCombo, Status, InsertRowAboveButton, InsertRowBelowButton, DeleteRowButton, InsertColumnLeftButton, InsertColumnRightButton, DeleteColumnButton, MergeButton, SplitButton). With Designer assigned, OK applies through the inspector of the designer and keeps the editor open on an error. |
| sgcReportDesignerEditTable(aTable: TsgcReportTableOptions; aStyles, aSources: TStrings): Boolean | The modal table editor for aTable, without a designer. aStyles are the style names offered by the style lists and aSources the data source names. The alignment lists are disabled, because an automatic style needs the report styles. True when the user pressed OK. |

At design time, the component editor of TsgcReportEngine adds the verb **Design report...**, which opens the same modal designer inside the IDE.

### Localization

The texts of the neutral designer (palette categories, inspector captions, undo step names) are registered with the sgcUI localization as the product `ReportDesign` (unit sgcReportDesign_Strings), so `sgcUISetLanguage` translates them like the other products. See Localization.

### Example

```pascal
// a designer docked on a form
sgcDesigner := TsgcVCLReportDesigner.Create(Self);
sgcDesigner.Parent := Self;
sgcDesigner.Align := alClient;
sgcDesigner.Engine := sgcEngine;
sgcDesigner.LoadFromFile('invoice.json');

// or a modal designer
if sgcShowReportDesigner(sgcEngine) then
  sgcReportSaveToJSONFile(sgcEngine.Report, 'invoice.json');
```

Open the script editor from code, or check a script before it is saved:

```pascal
procedure EditReportScript(aDesigner: TsgcVCLReportDesigner);
begin
  // opens the script editor for aDesigner.Report.Script, one undo step
  if aDesigner.EditScript then
    aDesigner.SaveToFile('invoice.json');
end;

procedure EditScriptOutsideDesigner(aReport: TsgcReport);
var
  vText: string;
begin
  vText := aReport.Script.Text;
  if sgcReportDesignerEditScript(vText) then
    aReport.Script.Text := vText;
end;

function ScriptIsValid(const aText: string): Boolean;
var
  vMessage: string;
  vLine, vColumn, vPosition: Integer;
begin
  result := sgcReportDesignCheckScript(aText, vMessage, vLine, vColumn,
    vPosition);
  if not result then
    WriteLn(Format('Line %d, column %d: %s', [vLine, vColumn, vMessage]));
end;
```

Open the Parameters editor from code, or edit a copy of the parameters without a designer:

```pascal
procedure EditReportParameters(aDesigner: TsgcVCLReportDesigner);
begin
  // the ... button of the Parameters row (nothing selected) does the same
  if aDesigner.EditParameters then
    aDesigner.SaveToFile('invoice.json');
end;

procedure EditParametersOutsideDesigner(aReport: TsgcReport;
  aCustomers: TsgcReportDataSource);
var
  oParameters: TsgcReportParameters;
  oSources: TStringList;
begin
  oParameters := TsgcReportParameters.Create(nil);
  oSources := TStringList.Create;
  try
    oParameters.Assign(aReport.Parameters);
    // the data sources offered as list data sources: name and source
    oSources.AddObject('Customers', aCustomers);
    if sgcReportDesignerEditParameters(oParameters, oSources) then
      aReport.Parameters.Assign(oParameters);
  finally
    oSources.Free;
    oParameters.Free;
  end;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Document: TsgcReportDesignDocument (read-only)` | [TsgcReportDesignDocument](../types/TsgcReportDesignDocument.md) | `__property TsgcReportDesignDocument * Document /* read-only */;` | Read-only. The designed report with its selection and undo history. |
| `Controller: TsgcReportDesignController (read-only)` | [TsgcReportDesignController](../types/TsgcReportDesignController.md) | `__property TsgcReportDesignController * Controller /* read-only */;` | Read-only. Mouse and keyboard handling, painting and rulers of the design surface. |
| `Renderer: TsgcReportDesignRenderer (read-only)` | [TsgcReportDesignRenderer](../types/TsgcReportDesignRenderer.md) | `__property TsgcReportDesignRenderer * Renderer /* read-only */;` | Read-only. Mouse and keyboard handling, painting and rulers of the design surface. |
| `Ruler: TsgcReportDesignRulerModel (read-only)` | [TsgcReportDesignRulerModel](../types/TsgcReportDesignRulerModel.md) | `__property TsgcReportDesignRulerModel * Ruler /* read-only */;` | Read-only. Mouse and keyboard handling, painting and rulers of the design surface. |
| `Inspector: TsgcReportDesignInspector (read-only)` | [TsgcReportDesignInspector](../types/TsgcReportDesignInspector.md) | `__property TsgcReportDesignInspector * Inspector /* read-only */;` | Read-only. The neutral models behind the inspector, the Outline tree and the Toolbox tree. |
| `Outline: TsgcReportDesignOutline (read-only)` | [TsgcReportDesignOutline](../types/TsgcReportDesignOutline.md) | `__property TsgcReportDesignOutline * Outline /* read-only */;` | Read-only. The neutral models behind the inspector, the Outline tree and the Toolbox tree. |
| `Palette: TsgcReportDesignPalette (read-only)` | [TsgcReportDesignPalette](../types/TsgcReportDesignPalette.md) | `__property TsgcReportDesignPalette * Palette /* read-only */;` | Read-only. The neutral models behind the inspector, the Outline tree and the Toolbox tree. |
| `Surface: TsgcVCLReportDesignSurface (read-only)` | [TsgcVCLReportDesignSurface](../types/TsgcVCLReportDesignSurface.md) | `__property TsgcVCLReportDesignSurface * Surface /* read-only */;` | Read-only. The design surface control. |
| `Preview: TsgcReportPreviewVCL (read-only)` | [TsgcReportPreviewVCL](../types/TsgcReportPreviewVCL.md) | `__property TsgcReportPreviewVCL * Preview /* read-only */;` | Read-only. The preview of the Preview tab. |
| `ToolboxTree: TTreeView (read-only)` | `TTreeView` | `__property TTreeView * ToolboxTree /* read-only */;` | Read-only. The trees of the Toolbox, Outline and Data tabs. |
| `OutlineTree: TTreeView (read-only)` | `TTreeView` | `__property TTreeView * OutlineTree /* read-only */;` | Read-only. The trees of the Toolbox, Outline and Data tabs. |
| `DataTree: TTreeView (read-only)` | `TTreeView` | `__property TTreeView * DataTree /* read-only */;` | Read-only. The trees of the Toolbox, Outline and Data tabs. |
| `TreeImages: TImageList (read-only)` | `TImageList` | `__property TImageList * TreeImages /* read-only */;` | Read-only. The icons of the Toolbox, Outline and Data trees: the built-in design icons followed by the DesignIcon of each custom item kind, drawn in the text colour of the trees. They are rebuilt when the theme or the monitor DPI changes. |
| `PreviewActive: Boolean (read-only)` | `Boolean` | `__property bool PreviewActive /* read-only */;` | Read-only. True while the Preview tab is shown. |
| `FileName: string` | `string` | `__property UnicodeString FileName;` | The JSON file last loaded or saved. |
| `Modified: Boolean` | `Boolean` | `__property bool Modified;` | The report changed since it was loaded, created or saved. |
| `Saved: Boolean` | `Boolean` | `__property bool Saved;` | The report was saved at least once. |
| `Importer: TsgcReportImporter (read-only)` | [TsgcReportImporter](../types/TsgcReportImporter.md) | `__property TsgcReportImporter * Importer /* read-only */;` | Read-only. The importer of the Import command and of ImportFromFile. Set its Format, DataSourceMap or ReportName before an import. Its ImportResult holds the result of the last import. |
| `Engine: TsgcReportEngine` | [TsgcReportEngine](../types/TsgcReportEngine.md) | `__property TsgcReportEngine * Engine;` | The engine of the preview. Its `Report` is the report designed. The data sources registered with the engine are picked up when `Engine` is assigned (and by `RefreshPanels`); `AddDataSource` adds more. |
| `Report: TsgcReport` | [TsgcReport](../types/TsgcReport.md) | `__property TsgcReport * Report;` | The report designed when there is no engine. When both are set, `Engine.Report` wins. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |

## Methods

Delphi

```pascal
procedure LoadFromFile(const aFileName: string);
procedure SaveToFile(const aFileName: string);
procedure NewReport;
procedure NewInheritedReport(const aBaseFileName: string);
function Undo: Boolean;
function Redo: Boolean;
procedure ZoomIn;
procedure ZoomOut;
procedure ShowDesign;
procedure ShowPreview;
procedure RefreshPanels;
function DropPayload(const aPayload: string; const aX, aY: Double): TsgcReportItem;
procedure AddDataSource(aSource: TsgcReportDataSource);
procedure RemoveDataSource(aSource: TsgcReportDataSource);
procedure RefreshDataSources;
function FindEditor(const aPath: string): TControl;
function EditScript: Boolean;
function EditHighlights: Boolean;
function EditParameters: Boolean;
function EditTable: Boolean;
procedure ImportFromFile(const aFileName: string);
procedure GetImportLines(aLines: TStrings);
```

C++Builder

```cpp
void __fastcall LoadFromFile(const UnicodeString aFileName);
void __fastcall SaveToFile(const UnicodeString aFileName);
void __fastcall NewReport();
void __fastcall NewInheritedReport(const UnicodeString aBaseFileName);
bool __fastcall Undo();
bool __fastcall Redo();
void __fastcall ZoomIn();
void __fastcall ZoomOut();
void __fastcall ShowDesign();
void __fastcall ShowPreview();
void __fastcall RefreshPanels();
TsgcReportItem * __fastcall DropPayload(const UnicodeString aPayload, const double aX, const double aY);
void __fastcall AddDataSource(TsgcReportDataSource * aSource);
void __fastcall RemoveDataSource(TsgcReportDataSource * aSource);
void __fastcall RefreshDataSources();
TControl * __fastcall FindEditor(const UnicodeString aPath);
bool __fastcall EditScript();
bool __fastcall EditHighlights();
bool __fastcall EditParameters();
bool __fastcall EditTable();
void __fastcall ImportFromFile(const UnicodeString aFileName);
void __fastcall GetImportLines(TStrings * aLines);
```

| Methods | Description |
| --- | --- |
| `LoadFromFile` | Loads a JSON report definition. |
| `SaveToFile` | Saves the report as a JSON report definition. A report with a base report is saved with the base name relative to the file, see Inherited reports. |
| `NewReport` | Starts an empty report with one page and clears the undo history. |
| `NewInheritedReport` | Starts an untitled report that inherits from the base report file aBaseFileName with no differences, and clears the undo history. A base that cannot be loaded raises `ESgcReportDefinitionError` and the designer is not changed. See Inherited reports. |
| `Undo` | Undoes or redoes the last change. False when there is nothing to undo or redo. |
| `Redo` | Undoes or redoes the last change. False when there is nothing to undo or redo. |
| `ZoomIn` | Zooms the design surface. |
| `ZoomOut` | Zooms the design surface. |
| `ShowDesign` | Switches between the Design and the Preview tab. The preview prepares the report with `Engine`. |
| `ShowPreview` | Switches between the Design and the Preview tab. The preview prepares the report with `Engine`. |
| `RefreshPanels` | Picks up the data sources of `Engine` and rebuilds the inspector editors and the trees now. |
| `DropPayload` | Drops a palette payload (`TsgcReportDesignPaletteEntry.Payload`) with its top left corner at the view device point aX, aY, in one undo step. |
| `AddDataSource` | Adds or removes a `TsgcReportDataSource` of the Data tree and of the inspector choices. An added source is also registered with `Engine`. |
| `RemoveDataSource` | Adds or removes a `TsgcReportDataSource` of the Data tree and of the inspector choices. An added source is also registered with `Engine`. |
| `RefreshDataSources` | Adds every data source registered with `Engine` (`DataSourceCount` / `DataSources[]`) to the Data tree and to the inspector choices. A source already added is skipped. Called when `Engine` is assigned and by `RefreshPanels`. |
| `FindEditor` | The inspector editor of a property path, nil when none. |
| `EditScript` | Opens the script editor for `Report.Script`. True when the user changed the script, which is one undo step. See Report scripting. |
| `EditParameters` | Opens the Parameters editor for `Report.Parameters`, as the **...** button of the Parameters row does (the report target, nothing selected). True when OK applied the parameters, which is one undo step (none when nothing changed). False when the row is not shown or is read only. See Report parameters. |
| `EditTable` | Opens the table editor for the selected table item, as the **...** button of the Table row and a double click on the item do. True when OK applied the table, which is one undo step (none when nothing changed). False when not exactly one table item is selected or the row is read only. See Tables in the designer. |
| `ImportFromFile` | Imports a FastReport (.fr3), QuickReport (.dfm) or ReportBuilder (.rtm) report with `Importer` as a new untitled report (FileName empty, Modified True) and clears the undo history. A file that can not be imported raises `ESgcReportImportError` and the designer is not changed. See Import. |
| `GetImportLines` | Fills aLines with the lines of the issues window for the last import: the summary (bands, items and issues), then one line per issue, `Path Property: Reason`, or `Path (Class): Reason` when the issue has no property. |

## Method details

### LoadFromFile

Loads a JSON report definition.

```pascal
procedure LoadFromFile(const aFileName: string);
```

```cpp
void __fastcall LoadFromFile(const UnicodeString aFileName);
```

### SaveToFile

Saves the report as a JSON report definition. A report with a base report is saved with the base name relative to the file, see Inherited reports.

```pascal
procedure SaveToFile(const aFileName: string);
```

```cpp
void __fastcall SaveToFile(const UnicodeString aFileName);
```

### NewReport

Starts an empty report with one page and clears the undo history.

```pascal
procedure NewReport;
```

```cpp
void __fastcall NewReport();
```

### NewInheritedReport

Starts an untitled report that inherits from the base report file aBaseFileName with no differences, and clears the undo history. A base that cannot be loaded raises `ESgcReportDefinitionError` and the designer is not changed. See Inherited reports.

```pascal
procedure NewInheritedReport(const aBaseFileName: string);
```

```cpp
void __fastcall NewInheritedReport(const UnicodeString aBaseFileName);
```

### Undo

Undoes or redoes the last change. False when there is nothing to undo or redo.

```pascal
function Undo: Boolean;
```

```cpp
bool __fastcall Undo();
```

### Redo

Undoes or redoes the last change. False when there is nothing to undo or redo.

```pascal
function Redo: Boolean;
```

```cpp
bool __fastcall Redo();
```

### ZoomIn

Zooms the design surface.

```pascal
procedure ZoomIn;
```

```cpp
void __fastcall ZoomIn();
```

### ZoomOut

Zooms the design surface.

```pascal
procedure ZoomOut;
```

```cpp
void __fastcall ZoomOut();
```

### ShowDesign

Switches between the Design and the Preview tab. The preview prepares the report with `Engine`.

```pascal
procedure ShowDesign;
```

```cpp
void __fastcall ShowDesign();
```

### ShowPreview

Switches between the Design and the Preview tab. The preview prepares the report with `Engine`.

```pascal
procedure ShowPreview;
```

```cpp
void __fastcall ShowPreview();
```

### RefreshPanels

Picks up the data sources of `Engine` and rebuilds the inspector editors and the trees now.

```pascal
procedure RefreshPanels;
```

```cpp
void __fastcall RefreshPanels();
```

### DropPayload

Drops a palette payload (`TsgcReportDesignPaletteEntry.Payload`) with its top left corner at the view device point aX, aY, in one undo step.

```pascal
function DropPayload(const aPayload: string; const aX, aY: Double): TsgcReportItem;
```

```cpp
TsgcReportItem * __fastcall DropPayload(const UnicodeString aPayload, const double aX, const double aY);
```

### AddDataSource

Adds or removes a `TsgcReportDataSource` of the Data tree and of the inspector choices. An added source is also registered with `Engine`.

```pascal
procedure AddDataSource(aSource: TsgcReportDataSource);
```

```cpp
void __fastcall AddDataSource(TsgcReportDataSource * aSource);
```

### RemoveDataSource

Adds or removes a `TsgcReportDataSource` of the Data tree and of the inspector choices. An added source is also registered with `Engine`.

```pascal
procedure RemoveDataSource(aSource: TsgcReportDataSource);
```

```cpp
void __fastcall RemoveDataSource(TsgcReportDataSource * aSource);
```

### RefreshDataSources

Adds every data source registered with `Engine` (`DataSourceCount` / `DataSources[]`) to the Data tree and to the inspector choices. A source already added is skipped. Called when `Engine` is assigned and by `RefreshPanels`.

```pascal
procedure RefreshDataSources;
```

```cpp
void __fastcall RefreshDataSources();
```

### FindEditor

The inspector editor of a property path, nil when none.

```pascal
function FindEditor(const aPath: string): TControl;
```

```cpp
TControl * __fastcall FindEditor(const UnicodeString aPath);
```

### EditScript

Opens the script editor for `Report.Script`. True when the user changed the script, which is one undo step. See Report scripting.

```pascal
function EditScript: Boolean;
```

```cpp
bool __fastcall EditScript();
```

### EditParameters

Opens the Parameters editor for `Report.Parameters`, as the **...** button of the Parameters row does (the report target, nothing selected). True when OK applied the parameters, which is one undo step (none when nothing changed). False when the row is not shown or is read only. See Report parameters.

```pascal
function EditParameters: Boolean;
```

```cpp
bool __fastcall EditParameters();
```

### EditTable

Opens the table editor for the selected table item, as the **...** button of the Table row and a double click on the item do. True when OK applied the table, which is one undo step (none when nothing changed). False when not exactly one table item is selected or the row is read only. See Tables in the designer.

```pascal
function EditTable: Boolean;
```

```cpp
bool __fastcall EditTable();
```

### ImportFromFile

Imports a FastReport (.fr3), QuickReport (.dfm) or ReportBuilder (.rtm) report with `Importer` as a new untitled report (FileName empty, Modified True) and clears the undo history. A file that can not be imported raises `ESgcReportImportError` and the designer is not changed. See Import.

```pascal
procedure ImportFromFile(const aFileName: string);
```

```cpp
void __fastcall ImportFromFile(const UnicodeString aFileName);
```

### GetImportLines

Fills aLines with the lines of the issues window for the last import: the summary (bands, items and issues), then one line per issue, `Path Property: Reason`, or `Path (Class): Reason` when the issue has no property.

```pascal
procedure GetImportLines(aLines: TStrings);
```

```cpp
void __fastcall GetImportLines(TStrings * aLines);
```

