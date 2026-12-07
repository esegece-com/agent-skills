# TsgcFMXReportDesigner

unit: sgcReports_Designer_FMX

Add `sgcReports_Designer_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Designer_FMX. **Package:** sgcReportsDesignerFMX (Delphi XE6 and later). **Edition:** Registered only (`SGC_REPORTS_ADVANCED`), see Editions.

The FireMonkey twin of TsgcVCLReportDesigner: a composite layout (descends from `TLayout`) with the same toolbar, Toolbox, Outline and Data tabs, design surface with rulers, inspector and Design and Preview tabs, built over the same neutral designer units. The preview tab hosts a TsgcReportPreviewFMX.

### Differences from the VCL designer

- The modal helpers and the file dialogs (open, save, picture) are available on the desktop platforms, Windows and macOS. On the other platforms `sgcShowReportDesignerFMX` returns False.
- Colours and fonts are edited as text in the inspector, with no colour or font dialog: a colour is typed as `#RRGGBB` and a font as `Name;Size;Styles;Color`. The **...** button opens the multi-line text editor.
- The surface converts FireMonkey local coordinates into device pixels for the controller. Toolbox entries and data fields are tree items with an automatic drag, and a drop is one undo step.

### Inherited reports

Reports that inherit from a base report are edited as in the VCL designer, see TsgcVCLReportDesigner, Inherited reports and Report inheritance: inherited objects are marked, overridden values are bold in the inspector, inherited objects keep the order of the base, and `SaveToFile` writes the base name relative to the report file. The **New from base report...** button (command `CS_RDF_CMD_NEW_INHERITED`) exists on the desktop platforms only, like Open and Save; `NewInheritedReport` is public on every platform. `DoShowError` shows the message with `ShowMessage`.

### Import

FastReport, QuickReport and ReportBuilder reports are imported as in the VCL designer, see TsgcVCLReportDesigner, Import. The `Importer` property (TsgcReportImporter), `ImportFromFile(const aFileName: string)`, `GetImportLines(aLines: TStrings)` and the protected virtual `DoShowImportIssues(aLines: TStrings)` work the same way, and the command is `CS_RDF_CMD_IMPORT`. The **Import...** button, its file dialog and the issues window exist only on the desktop platforms, Windows and macOS. On the other platforms call `ImportFromFile` from code and show the lines of `GetImportLines` yourself. `DoShowImportIssues` does nothing there.

### Report parameters

The report parameters are edited as in the VCL designer: the **...** button of the **Parameters** row of the report (nothing selected) opens the Parameters editor, with the list (Name, Data type, Caption), Add, Delete, Move up and Move down, and the fields below. OK checks the parameters and keeps the editor open with the message on an error; the change is one undo step. The editor is modal, so it exists on the desktop platforms, Windows and macOS: on iOS and Android `EditParameters` and `sgcReportDesignerEditParametersFMX` return False. The Preview tab asks for the parameter values like TsgcReportPreviewFMX does.

### Tables

Tables are edited as in the VCL designer: the Toolbox has a Table entry, the **Table** row of a table item shows a summary, and its **...** button, or a double click on the item, opens the table editor with the grid, the Insert row ^, Insert row v, Delete row, Insert column <, Insert column >, Delete column, Merge cells and Split cell buttons, and the fields of the selected cell, row and column. A click on a merged cell selects it as a whole, and Shift+click or Shift with the arrow keys extends the range. OK checks the cells and keeps the editor open with the message on an error; the change is one undo step. See Tables in the designer. The editor is modal, so it exists on the desktop platforms, Windows and macOS: on iOS and Android `EditTable` and `sgcReportDesignerEditTableFMX` return False.

### TsgcFMXReportDesignerForm and helper functions

| Member | Description |
| --- | --- |
| TsgcFMXReportDesignerForm | A form built in code that hosts a TsgcFMXReportDesigner (property `Designer`) with OK and Cancel buttons. |
| sgcShowReportDesignerFMX(aEngine: TsgcReportEngine): Boolean | Shows the designer modally for `aEngine.Report`, with the data sources owned by the owner of the engine registered. True when the user accepted the changes; False restores the report. Desktop platforms only, False elsewhere. |
| sgcReportDesignerEditTextFMX(const aCaption: string; var aText: string): Boolean | A modal multi-line text editor (desktop platforms). True when accepted. |
| sgcReportDesignerEditScriptFMX(var aText: string): Boolean | The modal script editor (TsgcFMXReportScriptEditor) for aText, with Check, the caret label and the OK behaviour of the VCL editor (see Report scripting). True when accepted. |
| TsgcFMXReportParametersEditor | The Parameters editor, a form built in code with the members of TsgcVCLReportParametersEditor: CreateEditor(aOwner), LoadParameters(aParameters, aSources), SaveParameters(aParameters), Apply, Designer, Parameters, ItemIndex and the controls. List is a TStringGrid, and ListSourceCombo, ValueFieldCombo and DisplayFieldCombo are TComboEdit controls. |
| sgcReportDesignerEditParametersFMX(aParameters: TsgcReportParameters; aSources: TStrings): Boolean | The modal Parameters editor for aParameters, without a designer (desktop platforms, False elsewhere). True when accepted. |
| TsgcFMXReportTableEditor | The table editor, a form built in code with the members of TsgcVCLReportTableEditor: CreateEditor(aOwner), LoadTable(aTable, aStyles, aSources), SaveTable(aTable), SelectCells, Apply, Designer, ItemStyleName, Table, SelectedRow, SelectedColumn, SelectedRowSpan, SelectedColSpan and the controls. It adds `SelectCell(aRow, aColumn, aExtend = False)`, where aExtend selects the range from the selected cell to aRow, aColumn. Grid is a TStringGrid, and CellLabel, TextMemo and DisplayFormatEdit take the place of the CellGroup, TextEdit, TextButton and FormatEdit of the VCL editor. |
| sgcReportDesignerEditTableFMX(aTable: TsgcReportTableOptions; aStyles, aSources: TStrings): Boolean | The modal table editor for aTable, without a designer (desktop platforms, False elsewhere). True when accepted. |

### Example

```pascal
sgcDesigner := TsgcFMXReportDesigner.Create(Self);
sgcDesigner.Parent := Self;
sgcDesigner.Align := TAlignLayout.Client;
sgcDesigner.Engine := sgcEngine;
sgcDesigner.LoadFromFile('invoice.json');
```

Open the Parameters editor from code, or edit a copy of the parameters without a designer:

```pascal
procedure EditInDialogs(aDesigner: TsgcFMXReportDesigner; aReport: TsgcReport);
var
  oParameters: TsgcReportParameters;
begin
  // the ... button of the Parameters row (nothing selected) does the same
  if aDesigner.EditParameters then
    WriteLn('parameters changed (one undo step)');
  // any collection in the modal editor, without a designer
  oParameters := TsgcReportParameters.Create(nil);
  try
    oParameters.Assign(aReport.Parameters);
    if sgcReportDesignerEditParametersFMX(oParameters, nil) then
      aReport.Parameters := oParameters;
  finally
    oParameters.Free;
  end;
end;
```

Open the table editor for the selected table item, or edit a copy of a table without a designer:

```pascal
procedure EditTables(aDesigner: TsgcFMXReportDesigner; aItem: TsgcReportItem);
var
  oTable: TsgcReportTableOptions;
begin
  // the ... button of the Table row and a double click on the table item do the same
  if aDesigner.EditTable then
    WriteLn('table changed (one undo step)');
  // a copy of a table in the modal editor, without a designer
  oTable := TsgcReportTableOptions.Create;
  try
    oTable.Assign(aItem.Table);
    if sgcReportDesignerEditTableFMX(oTable, nil, nil) then
      aItem.Table.Assign(oTable);
  finally
    oTable.Free;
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
| `Surface: TsgcFMXReportDesignSurface (read-only)` | [TsgcFMXReportDesignSurface](../types/TsgcFMXReportDesignSurface.md) | `__property TsgcFMXReportDesignSurface * Surface /* read-only */;` | Read-only. The design surface control. |
| `Preview: TsgcReportPreviewFMX (read-only)` | [TsgcReportPreviewFMX](../types/TsgcReportPreviewFMX.md) | `__property TsgcReportPreviewFMX * Preview /* read-only */;` | Read-only. The preview of the Preview tab. |
| `ToolboxTree: TTreeView (read-only)` | `TTreeView` | `__property TTreeView * ToolboxTree /* read-only */;` | Read-only. The trees of the Toolbox, Outline and Data tabs. |
| `OutlineTree: TTreeView (read-only)` | `TTreeView` | `__property TTreeView * OutlineTree /* read-only */;` | Read-only. The trees of the Toolbox, Outline and Data tabs. |
| `DataTree: TTreeView (read-only)` | `TTreeView` | `__property TTreeView * DataTree /* read-only */;` | Read-only. The trees of the Toolbox, Outline and Data tabs. |
| `TreeImages: TImageList (read-only)` | `TImageList` | `__property TImageList * TreeImages /* read-only */;` | Public, read-only, Delphi XE8 and later. The icons of the Toolbox, Outline and Data trees: the built-in design icons followed by the DesignIcon of each custom item kind, drawn in the text colour of the theme. |
| `PreviewActive: Boolean (read-only)` | `Boolean` | `__property bool PreviewActive /* read-only */;` | Read-only. True while the Preview tab is shown. |
| `FileName: string` | `string` | `__property UnicodeString FileName;` | The JSON file last loaded or saved. |
| `Modified: Boolean` | `Boolean` | `__property bool Modified;` | The report changed since it was loaded, created or saved. |
| `Saved: Boolean` | `Boolean` | `__property bool Saved;` | The report was saved at least once. |
| `Importer: TsgcReportImporter (read-only)` | [TsgcReportImporter](../types/TsgcReportImporter.md) | `__property TsgcReportImporter * Importer /* read-only */;` | Read-only. The importer of the Import command and of ImportFromFile. Set its Format, DataSourceMap or ReportName before an import. Its ImportResult holds the result of the last import. |
| `Engine: TsgcReportEngine` | [TsgcReportEngine](../types/TsgcReportEngine.md) | `__property TsgcReportEngine * Engine;` | The engine of the preview. Its `Report` is the report designed. The data sources registered with the engine are picked up when `Engine` is assigned (and by `RefreshPanels`); `AddDataSource` adds more. |
| `Report: TsgcReport` | [TsgcReport](../types/TsgcReport.md) | `__property TsgcReport * Report;` | The report designed when there is no engine. When both are set, `Engine.Report` wins. |
| `ToolbarButtonSize: Single` | `Single` | `__property float ToolbarButtonSize;` | Published. The height, and the minimum width, of the toolbar buttons, 26 by default. Raise it, for example to 44, to make the buttons easy to tap on a touch screen. The toolbar height follows the buttons. |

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

