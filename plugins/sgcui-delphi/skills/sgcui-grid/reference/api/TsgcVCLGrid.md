# TsgcVCLGrid

unit: sgcGrid_VCL

Add `sgcGrid_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

The VCL live-data grid, in the unit sgcGrid_VCL. It owns a TsgcGridData and a TsgcGridRenderer, paints with the sgcUICore raster canvas and implements IsgcUITable (delegated to Data) and IsgcGridDataHost, so a chart data source, a feed source or a DataSet source can bind to the grid component itself.

It uses the native Windows scroll bars: the vertical bar counts rows (display lines while rows are grouped) and the horizontal bar logical pixels, and the header row stays fixed. The editing members exist only when SGC_GRID_EDIT is defined.

### Event handlers of the feature examples

The examples of the Features pages assign the methods of this small class to the events.

```pascal
uses
  Windows, SysUtils, Classes, Variants, Forms, Controls, DB,
  sgcUICore_Canvas, sgcUICore_Theme, sgcUICore_Table, sgcGrid_Columns,
  sgcGrid_Data, sgcGrid_Format, sgcGrid_Render, sgcGrid_IO,
  sgcGrid_Source_DataSet, sgcGrid_VCL;

type
  TGridHandlers = class
  public
    procedure FilterRow(Sender: TObject; aRow: Integer; var aAccept: Boolean);
    procedure SelectionChange(Sender: TObject);
    procedure CellClick(Sender: TObject; aRow, aCol: Integer);
    procedure ColumnResized(Sender: TObject; aCol: Integer);
    procedure GetCellStyle(Sender: TObject; aRow, aCol: Integer;
      var aBack, aFore: TsgcUIColor; var aBold: Boolean);
    procedure GetValue(Sender: TObject; aRow, aCol: Integer;
      var aValue: Variant);
    procedure Validate(Sender: TObject; aRow, aCol: Integer;
      var aValue: Variant; var aAccept: Boolean);
    procedure Edited(Sender: TObject; aRow, aCol: Integer;
      const aOldValue, aNewValue: Variant);
    procedure EditError(Sender: TObject; aRow, aCol: Integer;
      const aText: string; var aMessage: string);
  end;
```

### Design time

Right click the grid in the form designer. **Import columns from DB grid...** copies the columns of a TDBGrid or TrDBGrid of the form (field, caption, width, visibility, alignment, read only and pick list, plus FieldsAsBoolean and TitleLines of TrDBGrid). It can also create a TsgcGridSource_DataSet for its DataSource and copy the bounds and the standard events, and it lists the events to port by hand. Save the form first: the import cannot be undone. **Import from a grid on this form...** and **Import from a DFM file...** import a TcxGrid, a TDBGridEh or a TDBGrid from the DFM text of the form or of a .dfm file, with its columns, bands, summaries, grouping, sort and main options, and report what they cannot map, see Migrating from cxGrid and DBGridEh. **Columns editor...** opens the column collection editor. At run time the function sgcGridImportDBGrid of the unit sgcGrid_Import_VCL does the same import. See Migrating from TDBGrid.

### Example

```pascal
uses
  Forms, Classes, Controls,
  sgcGrid_Columns, sgcGrid_Data, sgcGrid_VCL;

procedure CreateGrid(aForm: TForm);
var
  oGrid: TsgcVCLGrid;
begin
  oGrid := TsgcVCLGrid.Create(aForm);
  oGrid.Parent := aForm;
  oGrid.Align := alClient;

  // the columns: FieldName, Caption and DataType
  oGrid.Columns.Add('Symbol', 'Symbol');
  oGrid.Columns.Add('Price', 'Price', gdtFloat).DisplayFormat := '0.00';
  oGrid.Columns.Add('Volume', 'Volume', gdtInteger);

  // one row per key, the values in column order
  oGrid.Data.AppendRow('MSFT', ['MSFT', 412.5, 1200]);
  oGrid.Data.AppendRow('AAPL', ['AAPL', 228.1, 3400]);

  // later, from any thread: update the row of a key by field name
  oGrid.Data.UpdateRow('MSFT', ['Price', 'Volume'], [413.1, 1350]);
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Sheets: TsgcGridWorkbook (read-only)` | [TsgcGridWorkbook](../types/TsgcGridWorkbook.md) | `__property TsgcGridWorkbook * Sheets /* read-only */;` | Public, read only. The sheets of the grid, created on first use. Data and Columns always return the pair of the active sheet. Registered edition only. |
| `ActiveSheet: Integer` | `Integer` | `__property int ActiveSheet;` | Public. The index of the sheet shown; a change raises OnSheetChanging and OnSheetChange. Registered edition only. |
| `SheetCount: Integer (read-only)` | `Integer` | `__property int SheetCount /* read-only */;` | Public, read only. The number of sheets, 1 by default. Registered edition only. |
| `Data: TsgcGridData (read-only)` | [TsgcGridData](../types/TsgcGridData.md) | `__property TsgcGridData * Data /* read-only */;` | The rows, the sort, the filter and the change tracking. Public. It also implements IsgcUITable for the grid. See TsgcGridData. |
| `Renderer: TsgcGridRenderer (read-only)` | [TsgcGridRenderer](../types/TsgcGridRenderer.md) | `__property TsgcGridRenderer * Renderer /* read-only */;` | The renderer the grid paints with. Public, read only. |
| `Lines: TsgcGridLineView (read-only)` | [TsgcGridLineView](../types/TsgcGridLineView.md) | `__property TsgcGridLineView * Lines /* read-only */;` | The display lines: group rows and view rows. Public, read only. See TsgcGridLineView. |
| `TopRow: Integer` | `Integer` | `__property int TopRow;` | The first visible row (the first display line while rows are grouped) and the horizontal scroll position. Public. |
| `FocusedLine: Integer` | `Integer` | `__property int FocusedLine;` | The focused display line, -1 for none. On a group line SelectedRow is -1. Public. |
| `ScrollX: Integer` | `Integer` | `__property int ScrollX;` | The first visible row (the first display line while rows are grouped) and the horizontal scroll position. Public. |
| `SelectedRow: Integer` | `Integer` | `__property int SelectedRow;` | The selected view row and column index, -1 for none. Public. |
| `SelectedCol: Integer` | `Integer` | `__property int SelectedCol;` | The selected view row and column index, -1 for none. Public. |
| `SelectedKey: string (read-only)` | `string` | `__property UnicodeString SelectedKey /* read-only */;` | The key of the selected row. The selection follows its key when the view changes. Public, read only. |
| `FindText: string` | `string` | `__property UnicodeString FindText;` | Public. The text of the find panel, highlighted in the cells. All editions. |
| `CellImages: TsgcGridImageList (read-only)` | [TsgcGridImageList](../types/TsgcGridImageList.md) | `__property TsgcGridImageList * CellImages /* read-only */;` | Public, read only. The images the image cells draw, filled from Images. All editions. |
| `Selection: TsgcGridSelection (read-only)` | [TsgcGridSelection](../types/TsgcGridSelection.md) | `__property TsgcGridSelection * Selection /* read-only */;` | Public, read only. The selection model, kept by row key. All editions. See Multi-Selection. |
| `SelectedRowCount: Integer (read-only)` | `Integer` | `__property int SelectedRowCount /* read-only */;` | Public. The selected rows in the view; in gsmRow and gsmCell 1 with a focused row, else 0. All editions. |
| `RowSelected[aRow: Integer]: Boolean` | `Boolean` | `__property bool RowSelected[aRow: Integer];` | Public. True when the view row aRow is selected; writing it works in gsmMultiRow only. All editions. |
| `EditorActive: Boolean (read-only)` | `Boolean` | `__property bool EditorActive /* read-only */;` | The state of the open editor (SGC_GRID_EDIT). Properties. |
| `Editor: TWinControl (read-only)` | `TWinControl` | `__property TWinControl * Editor /* read-only */;` | The state of the open editor (SGC_GRID_EDIT). Properties. |
| `EditRow: Integer (read-only)` | `Integer` | `__property int EditRow /* read-only */;` | The state of the open editor (SGC_GRID_EDIT). Properties. |
| `EditCol: Integer (read-only)` | `Integer` | `__property int EditCol /* read-only */;` | The state of the open editor (SGC_GRID_EDIT). Properties. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Hint: string` | `string` | `__property UnicodeString Hint;` | The standard VCL properties are published (Margins and AlignWithMargins from Delphi 2006). DragMode dmAutomatic takes the left button from the grid: keep dmManual and call BeginDrag, or use RowDragMode. Color and Font are not published, the theme sets them. |
| `DragCursor: TCursor` | `TCursor` | `__property TCursor DragCursor;` | The standard VCL properties are published (Margins and AlignWithMargins from Delphi 2006). DragMode dmAutomatic takes the left button from the grid: keep dmManual and call BeginDrag, or use RowDragMode. Color and Font are not published, the theme sets them. |
| `DragKind: TDragKind` | `TDragKind` | `__property TDragKind DragKind;` | The standard VCL properties are published (Margins and AlignWithMargins from Delphi 2006). DragMode dmAutomatic takes the left button from the grid: keep dmManual and call BeginDrag, or use RowDragMode. Color and Font are not published, the theme sets them. |
| `DragMode: TDragMode` | `TDragMode` | `__property TDragMode DragMode;` | The standard VCL properties are published (Margins and AlignWithMargins from Delphi 2006). DragMode dmAutomatic takes the left button from the grid: keep dmManual and call BeginDrag, or use RowDragMode. Color and Font are not published, the theme sets them. |
| `RowDragMode: TsgcGridRowDragMode` | [TsgcGridRowDragMode](../types/TsgcGridRowDragMode.md) | `__property TsgcGridRowDragMode RowDragMode;` | grdNone (default) keeps the range selection. grdInternal drags the selected rows inside the application with a TsgcGridDragObject (Keys and Text), which the standard drag events of any control accept; grdOLE drags them to other applications as text, CSV and HTML. A drag starts when a press on a selected row moves past the drag threshold. All editions. |
| `Margins` |  | `__property Margins;` | The standard VCL properties are published (Margins and AlignWithMargins from Delphi 2006). DragMode dmAutomatic takes the left button from the grid: keep dmManual and call BeginDrag, or use RowDragMode. Color and Font are not published, the theme sets them. |
| `AlignWithMargins: Boolean` | `Boolean` | `__property bool AlignWithMargins;` | The standard VCL properties are published (Margins and AlignWithMargins from Delphi 2006). DragMode dmAutomatic takes the left button from the grid: keep dmManual and call BeginDrag, or use RowDragMode. Color and Font are not published, the theme sets them. |
| `BorderStyle: TBorderStyle` | `TBorderStyle` | `__property TBorderStyle BorderStyle;` | A single frame in the Border colour of the theme, or none. |
| `Columns: TsgcGridColumns` | [TsgcGridColumns](../types/TsgcGridColumns.md) | `__property TsgcGridColumns * Columns;` | The columns of the grid. See TsgcGridColumns. |
| `HeaderHeight: Integer` | `Integer` | `__property int HeaderHeight;` | The height of the header (32) and of every row (28), in logical pixels. |
| `RowHeight: Integer` | `Integer` | `__property int RowHeight;` | The height of the header (32) and of every row (28), in logical pixels. |
| `HeaderLines: Integer` | `Integer` | `__property int HeaderLines;` | The text lines of the header, 1 by default. 2 or more makes the header at least that many lines tall and wraps the captions, with an ellipsis on the last line; 0 fits the longest wrapped caption at the current widths, up to 5 lines. All editions. |
| `RowLines: Integer` | `Integer` | `__property int RowLines;` | The text lines of every row, 1 by default; a value below 1 is stored as 1. All rows get the same height. The cells of WordWrap columns wrap their text, the other cells stay centred. All editions. |
| `ShowPreview: Boolean` | `Boolean` | `__property bool ShowPreview;` | Shows the preview row: the display text of the column PreviewColumn drawn under the cells of every data row. False by default. See Preview Row. All editions. |
| `PreviewColumn: string` | `string` | `__property UnicodeString PreviewColumn;` | The FieldName of the column the preview shows, compared case insensitive. The column can be hidden; an empty PreviewColumn shows no preview. All editions. |
| `PreviewLines: Integer` | `Integer` | `__property int PreviewLines;` | The text lines of the preview, 2 by default (a value below 1 is stored as 1), and the extra space in DIPs before its text, 0 by default. All editions. |
| `PreviewIndent: Integer` | `Integer` | `__property int PreviewIndent;` | The text lines of the preview, 2 by default (a value below 1 is stored as 1), and the extra space in DIPs before its text, 0 by default. All editions. |
| `PreviewExport: Boolean` | `Boolean` | `__property bool PreviewExport;` | True by default. While the preview is shown, the Excel, HTML and Word exports write a preview row under each data row; False leaves them out. Printing and the PDF export always draw it. All editions, the Excel and Word exports Registered only. |
| `GridLinesH: Boolean` | `Boolean` | `__property bool GridLinesH;` | Draw the horizontal and vertical gridlines. True by default. |
| `GridLinesV: Boolean` | `Boolean` | `__property bool GridLinesV;` | Draw the horizontal and vertical gridlines. True by default. |
| `AlternateRows: Boolean` | `Boolean` | `__property bool AlternateRows;` | Tint every second row. True by default. |
| `SelectionMode: TsgcGridSelectionMode` | [TsgcGridSelectionMode](../types/TsgcGridSelectionMode.md) | `__property TsgcGridSelectionMode SelectionMode;` | gsmRow (default) selects whole rows, gsmCell selects single cells, gsmMultiRow several rows and gsmCellRange one range of cells. See Multi-Selection. |
| `RowCellNavigation: Boolean` | `Boolean` | `__property bool RowCellNavigation;` | With SelectionMode gsmRow, the whole row stays selected and a focused cell, framed as in gsmCell, moves between the columns of that row. Left, Right, Home, End and a click move it to another column, Up, Down, Page Up and Page Down keep the column. F2 and in-place editing work on the focused cell, and Ctrl+C copies the whole row. Ignored in gsmCell, gsmMultiRow, gsmCellRange and in the card view. False by default. See Selection and Keyboard. |
| `RowHeader: TsgcGridRowHeaderOptions` | `TsgcGridRowHeaderOptions` | `__property TsgcGridRowHeaderOptions RowHeader;` | The row header strip at the left of the rows (right in RTL), empty by default: grhIndicator (current row, edit and insert glyphs), grhNumbers (the position of the row in the view) and grhCheckBox (a selection check box per row and a select all box in the header corner, gsmMultiRow only). The strip never scrolls and is not printed or exported. All editions. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default, follows the application theme), utLight, utDark or utCustom. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` | The accent of the selection and the changed flash. 0 uses the theme accent. |
| `SelectionColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor SelectionColor;` | The colour of the selected cells and rows as $AARRGGBB, 0 by default (the accent, blended as before). The alpha byte sets the blend: $FF paints the colour opaque over the alternate row and rule colours. High contrast themes ignore it. All editions. See Multi-Selection. |
| `SelectionTextColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor SelectionTextColor;` | The text colour of the selected cells and rows, 0 by default (the cell keeps its own text colour, rule colours included). It is applied before OnGetCellStyle, which keeps the last word. High contrast themes ignore it. All editions. |
| `FontSize: Double` | `Double` | `__property double FontSize;` | The size of the cell text. |
| `MaxRows: Integer` | `Integer` | `__property int MaxRows;` | Tail mode: 0 keeps every row, above 0 drops the oldest rows on insert. |
| `FilterText: string` | `string` | `__property UnicodeString FilterText;` | Shows only the rows whose visible text contains it, case-insensitive. |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` | True by default. False enables in-place editing of the Editable columns (SGC_GRID_EDIT). |
| `ExcelMode: Boolean` | `Boolean` | `__property bool ExcelMode;` |  |
| `ShowSheetTabs: Boolean` | `Boolean` | `__property bool ShowSheetTabs;` | Published. Shows the sheet tab strip under the footer. False by default. Declared in every edition, no effect in Community. See Sheets. |
| `ViewStyle: TsgcGridViewStyle` | [TsgcGridViewStyle](../types/TsgcGridViewStyle.md) | `__property TsgcGridViewStyle ViewStyle;` | gvsTable (default) or gvsCard, which draws the view rows as cards: the arrows, Home, End, PgUp and PgDn move between the cards, Tab moves the focused field, a right click on a field caption opens the header menu of its column, and the cards are flat. See Card View. Registered edition only. |
| `CardOptions: TsgcGridCardOptions` | [TsgcGridCardOptions](../types/TsgcGridCardOptions.md) | `__property TsgcGridCardOptions * CardOptions;` | The card layout of ViewStyle gvsCard: caption field, image field, card size, cards per band, spacing and field captions. Registered edition only. |
| `SwipeActions: TsgcGridCardSwipeActions` | [TsgcGridCardSwipeActions](../types/TsgcGridCardSwipeActions.md) | `__property TsgcGridCardSwipeActions * SwipeActions;` | Card view, touch, Delphi 2010 and later: the buttons a horizontal swipe of a card reveals (Name, Caption, ImageIndex, Color, TextColor, Side, Width, Visible). See Touch. Registered edition only. |
| `KineticScrolling: Boolean` | `Boolean` | `__property bool KineticScrolling;` | Touch, Delphi 2010 and later. True (the default): a finger pan glides on with the inertia that Windows sends after the finger lifts. False: the pan stops with the finger. A vertical pan steps whole rows either way. See Touch. All editions. |
| `TailMode: Boolean` | `Boolean` | `__property bool TailMode;` | Keep the newest row in view while the grid is scrolled to the bottom. |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` | The highest number of repaints per second (60). |
| `AllowRowMove: Boolean` | `Boolean` | `__property bool AllowRowMove;` | Lets the user reorder the rows by dragging the selected rows and with Ctrl+Shift+Up and Ctrl+Shift+Down. Rows move while CanMoveRows is True (ReadOnly False and an unsorted flat view), and the drag then moves rows instead of starting a RowDragMode drag. False by default. Published in every edition, rows move in the Registered edition only. See Row Reordering. |
| `ShowTruncatedHints: Boolean` | `Boolean` | `__property bool ShowTruncatedHints;` | With ShowHint, a cell whose text does not fit shows its full text as the hint, and a header its full caption. False by default. All editions. |
| `ImagePreviewSize: Integer` | `Integer` | `__property int ImagePreviewSize;` | With ShowHint, resting the mouse on an image cell of an ImagePreview column shows the image with its longest side up to this size in DIPs, 320 by default. The preview is decoded at this size. All editions. |
| `FlashChanges: Boolean` | `Boolean` | `__property bool FlashChanges;` | Flash changed cells, for how many milliseconds (800), on the background or on the text. |
| `FlashDuration: Integer` | `Integer` | `__property int FlashDuration;` | Flash changed cells, for how many milliseconds (800), on the background or on the text. |
| `FlashUpColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor FlashUpColor;` | The flash colours; 0 uses the theme defaults. |
| `FlashDownColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor FlashDownColor;` | The flash colours; 0 uses the theme defaults. |
| `FlashChangedColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor FlashChangedColor;` | The flash colours; 0 uses the theme defaults. |
| `FlashMode: TsgcGridFlashMode` | [TsgcGridFlashMode](../types/TsgcGridFlashMode.md) | `__property TsgcGridFlashMode FlashMode;` | Flash changed cells, for how many milliseconds (800), on the background or on the text. |
| `FormatRules: TsgcGridFormatRules` | [TsgcGridFormatRules](../types/TsgcGridFormatRules.md) | `__property TsgcGridFormatRules * FormatRules;` | The conditional format rules. See Conditional formatting. |
| `ImageCacheCount: Integer` | `Integer` | `__property int ImageCacheCount;` | The decoded cell images kept in memory (BLOB values and OnGetCellImage results) at the size they are drawn, 4096 by default; 0 keeps none. All editions. See Cell Types. |
| `FrozenColumns: Integer` | `Integer` | `__property int FrozenColumns;` | The number of visible columns that do not scroll horizontally, 0 by default. See Frozen Columns. |
| `FrozenRows: Integer` | `Integer` | `__property int FrozenRows;` | The number of lines at the top that do not scroll, 0 by default. They follow the rows pinned at the top. Not in the card view. All editions. See Frozen Columns and Pinned Rows. |
| `ShowFooter: Boolean` | `Boolean` | `__property bool ShowFooter;` | Shows the footer row with the column summaries, False by default. See Summaries. |
| `SummaryScope: TsgcGridSummaryScope` | [TsgcGridSummaryScope](../types/TsgcGridSummaryScope.md) | `__property TsgcGridSummaryScope SummaryScope;` | gssAll (default) summarises every row in the footer; gssSelection summarises the selected rows while at least one row is selected. Group rows always summarise all their rows. All editions. See Summaries. |
| `ShowGroupPanel: Boolean` | `Boolean` | `__property bool ShowGroupPanel;` | Shows the group panel above the header (False by default) and its height in DIPs (36). See Grouping. |
| `GroupPanelHeight: Integer` | `Integer` | `__property int GroupPanelHeight;` | Shows the group panel above the header (False by default) and its height in DIPs (36). See Grouping. |
| `GroupIndent: Integer` | `Integer` | `__property int GroupIndent;` | The indentation of each group level in DIPs, 20 by default. |
| `GroupsExpanded: Boolean` | `Boolean` | `__property bool GroupsExpanded;` | The state of new groups, True by default. Setting it keeps the state of the current groups. |
| `GroupSummaries: Boolean` | `Boolean` | `__property bool GroupSummaries;` | Shows the column summaries in the group rows, True by default. |
| `ShowFilterButtons: Boolean` | `Boolean` | `__property bool ShowFilterButtons;` | Shows a funnel button in every column header; a filtered column always shows it. Default False. All editions. See Column Filter. |
| `ShowFilterRow: Boolean` | `Boolean` | `__property bool ShowFilterRow;` | Shows a row under the header to type a filter per column. Default False. All editions. See Filter Row. |
| `FirstDayOfWeek: Integer` | `Integer` | `__property int FirstDayOfWeek;` | The first day of the week of the This week and Last week filter periods: 0 (default) follows the locale, 1 to 7 is an ISO day (1 Monday, 7 Sunday). All editions. See Column Filter. |
| `ShowFindPanel: Boolean` | `Boolean` | `__property bool ShowFindPanel;` | Shows the find panel above the header (Ctrl+F). Default False. All editions. See Find Panel. |
| `FindOnlyMatches: Boolean` | `Boolean` | `__property bool FindOnlyMatches;` | Shows only the rows that contain FindText. Default False. All editions. |
| `HeaderMenu: Boolean` | `Boolean` | `__property bool HeaderMenu;` | A right click on a header or a band shows the column menu when PopupMenu is nil. Default True. All editions. See Column Chooser. |
| `HeaderMenuCommands: TsgcGridHeaderCommands` | `TsgcGridHeaderCommands` | `__property TsgcGridHeaderCommands HeaderMenuCommands;` | The commands shown by the header menu and by the selection menu of the row header corner, every command by default. A command left out is not created, and the Summary submenu is omitted when it would be empty. All editions. |
| `ColumnMoving: Boolean` | `Boolean` | `__property bool ColumnMoving;` | Dragging a header moves its column. Default True. All editions. See Column Reordering. |
| `BestFitOnDblClick: Boolean` | `Boolean` | `__property bool BestFitOnDblClick;` | A double click on the resize edge of a header fits the column. Default True. All editions. See Best Fit. |
| `BestFitSampleRows: Integer` | `Integer` | `__property int BestFitSampleRows;` | The rows a best fit measures, sampled evenly across the view, 1000 by default; 0 or less measures the header only. All editions. |
| `AutoFitColumns: Boolean` | `Boolean` | `__property bool AutoFitColumns;` | The columns whose AutoFit is True share the client width in proportion to their Width, which stays their weight. A column resized with the mouse keeps its new width and the others refit. Printing ignores it. False by default. All editions. See Column Resizing. |
| `AutoSaveLayout: Boolean` | `Boolean` | `__property bool AutoSaveLayout;` | Loads the saved layout once, when the grid first has columns after loading, and saves it when the grid is destroyed. Without OnLoadLayout and OnSaveLayout the layout is the file %LOCALAPPDATA%\<exe name>\sgcGrid\<key>.json. The header menu then offers Reset layout. Nothing happens at design time. False by default. All editions. See Layout Persistence. |
| `LayoutStorageKey: string` | `string` | `__property UnicodeString LayoutStorageKey;` | The key of the saved layout. Empty by default, which uses Owner.Name + '.' + Name, or Name when the grid has no owner. All editions. |
| `Bands: TsgcGridBands` | [TsgcGridBands](../types/TsgcGridBands.md) | `__property TsgcGridBands * Bands;` | Band headers above the column headers (Column.Band). All editions. See Bands. |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` | Images of the image cells, copied into CellImages. All editions. See Cell Types. |
| `SpellChecker: TsgcUISpellChecker` | [TsgcUISpellChecker](../types/TsgcUISpellChecker.md) | `__property TsgcUISpellChecker * SpellChecker;` |  |
| `UndoLimit: Integer` | `Integer` | `__property int UndoLimit;` | Undo steps kept, default 100; 0 disables undo. Registered edition only. See Undo and Redo. |
| `AllowInsert: Boolean` | `Boolean` | `__property bool AllowInsert;` | Ins and InsertRow add a row. Default False. Registered edition only. See DataSet Editing. |
| `AllowDelete: Boolean` | `Boolean` | `__property bool AllowDelete;` | Ctrl+Del and DeleteSelectedRows delete the selected rows. Default False. Registered edition only. |
| `Tree: TsgcGridTreeOptions` | [TsgcGridTreeOptions](../types/TsgcGridTreeOptions.md) | `__property TsgcGridTreeOptions * Tree;` | Tree rows: KeyField, ParentField, TreeField, Indent and Expanded. The tree mode is on when KeyField and ParentField name grid columns. Registered edition only. See Tree Rows. |
| `Detail: TsgcGridDetailOptions` | [TsgcGridDetailOptions](../types/TsgcGridDetailOptions.md) | `__property TsgcGridDetailOptions * Detail;` | Master detail rows: Active, Source, MasterKeyField, DetailKeyField, Lines and Columns. Registered edition only. See Master Detail. |
| `ShowValidationErrors: Boolean` | `Boolean` | `__property bool ShowValidationErrors;` | Also marks the cells whose current value breaks a validation rule of its column, not only the cells whose last write failed. False by default (SGC_GRID_EDIT). See Validation Rules. |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | `__property TsgcUIPageSettings * PrintSettings;` | The page settings of Print, ShowPrintPreview and ExportToPDF: the paper, the orientation, the margins, the scaling, the header, the footer and the title. Published, so it is set in the Object Inspector. See Printing. |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` | The number of frames painted so far. Public, read only. |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnGetCardStyle: TsgcGridCardStyleEvent` | [TsgcGridCardStyleEvent](../types/TsgcGridCardStyleEvent.md) | `__property TsgcGridCardStyleEvent OnGetCardStyle;` |  |
| `OnGetCardItem: TsgcGridGetCardItemEvent` | [TsgcGridGetCardItemEvent](../types/TsgcGridGetCardItemEvent.md) | `__property TsgcGridGetCardItemEvent OnGetCardItem;` |  |
| `OnCardItemClick: TsgcGridCardItemEvent` | [TsgcGridCardItemEvent](../types/TsgcGridCardItemEvent.md) | `__property TsgcGridCardItemEvent OnCardItemClick;` |  |
| `OnSheetChanging: TsgcGridSheetAllowEvent` | [TsgcGridSheetAllowEvent](../types/TsgcGridSheetAllowEvent.md) | `__property TsgcGridSheetAllowEvent OnSheetChanging;` | (Sender, aIndex, var aAllow). Before the active sheet changes to aIndex; aAllow False cancels. Registered edition only. |
| `OnSheetChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSheetChange;` | After the active sheet changed, and after LoadFromXLSX loaded a workbook. Registered edition only. |
| `OnBeforeSheetDelete: TsgcGridSheetAllowEvent` | [TsgcGridSheetAllowEvent](../types/TsgcGridSheetAllowEvent.md) | `__property TsgcGridSheetAllowEvent OnBeforeSheetDelete;` | (Sender, aIndex, var aAllow). Before DeleteSheet deletes the sheet aIndex; there is no built-in confirmation. Registered edition only. |
| `OnCardSwipe: TsgcGridCardSwipeEvent` | [TsgcGridCardSwipeEvent](../types/TsgcGridCardSwipeEvent.md) | `__property TsgcGridCardSwipeEvent OnCardSwipe;` | Card view, touch, Delphi 2010 and later: a card was swiped further than 48 DIPs or a quarter of the card width, whichever is larger. aRow is the row of the card and aDirection the direction of the finger, gwdLeft or gwdRight. Registered edition only. |
| `OnSwipeAction: TsgcGridCardSwipeActionEvent` | [TsgcGridCardSwipeActionEvent](../types/TsgcGridCardSwipeActionEvent.md) | `__property TsgcGridCardSwipeActionEvent OnSwipeAction;` | Card view, touch, Delphi 2010 and later: a revealed swipe action was pressed, raised when the finger lifts over it, with aRow and aAction; the swipe closes. Registered edition only. |
| `OnCanResize: TCanResizeEvent` | `TCanResizeEvent` | `__property TCanResizeEvent OnCanResize;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnConstrainedResize` |  | `__property OnConstrainedResize;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnDragDrop: TDragDropEvent` | `TDragDropEvent` | `__property TDragDropEvent OnDragDrop;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnDragOver: TDragOverEvent` | `TDragOverEvent` | `__property TDragOverEvent OnDragOver;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnEndDrag: TEndDragEvent` | `TEndDragEvent` | `__property TEndDragEvent OnEndDrag;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnKeyPress: TKeyPressEvent` | `TKeyPressEvent` | `__property TKeyPressEvent OnKeyPress;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` | `__property TMouseWheelEvent OnMouseWheel;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnMouseWheelDown: TMouseWheelUpDownEvent` | `TMouseWheelUpDownEvent` | `__property TMouseWheelUpDownEvent OnMouseWheelDown;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnMouseWheelUp: TMouseWheelUpDownEvent` | `TMouseWheelUpDownEvent` | `__property TMouseWheelUpDownEvent OnMouseWheelUp;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnStartDrag: TStartDragEvent` | `TStartDragEvent` | `__property TStartDragEvent OnStartDrag;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnStartRowDrag: TsgcGridStartRowDragEvent` | [TsgcGridStartRowDragEvent](../types/TsgcGridStartRowDragEvent.md) | `__property TsgcGridStartRowDragEvent OnStartRowDrag;` | A row drag starts: aKeys holds the keys of the selected rows in view order. Set aAllow to False to cancel it. All editions. |
| `OnRowMoving: TsgcGridRowMovingEvent` | [TsgcGridRowMovingEvent](../types/TsgcGridRowMovingEvent.md) | `__property TsgcGridRowMovingEvent OnRowMoving;` | Before rows move: aKeys holds the moved rows in view order and aBefore the view row they go before, which can be changed. Set aAllow to False to cancel the move. Published in every edition, raised in the Registered edition only. |
| `OnRowMoved: TsgcGridRowMovedEvent` | [TsgcGridRowMovedEvent](../types/TsgcGridRowMovedEvent.md) | `__property TsgcGridRowMovedEvent OnRowMoved;` | After a move, once per row, with aKey, aOldRow and aNewRow (view rows), also after an undo or a redo. Published in every edition, raised in the Registered edition only. |
| `OnRowPinned: TsgcGridRowPinnedEvent` | [TsgcGridRowPinnedEvent](../types/TsgcGridRowPinnedEvent.md) | `__property TsgcGridRowPinnedEvent OnRowPinned;` | A row was pinned or unpinned (gppNone) by PinRow, UnpinRow or ClearPinnedRows, with aKey and aPosition. All editions. |
| `OnMouseActivate` |  | `__property OnMouseActivate;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` | The standard events are published. They are raised before the grid handles the input: Key := 0 in OnKeyDown stops the grid navigation and Handled := True in OnContextPopup stops the header menu. OnMouseActivate, OnMouseEnter and OnMouseLeave from Delphi 2006. All editions. |
| `OnGetCellHint: TsgcGridCellHintEvent` | [TsgcGridCellHintEvent](../types/TsgcGridCellHintEvent.md) | `__property TsgcGridCellHintEvent OnGetCellHint;` | The hint of a data cell with ShowHint. aHint arrives with the tag hint or, with ShowTruncatedHints, the hidden text; an empty result shows the Hint of the control. Sender is the grid. All editions. |
| `OnRenderError: TsgcGridRenderErrorEvent` | [TsgcGridRenderErrorEvent](../types/TsgcGridRenderErrorEvent.md) | `__property TsgcGridRenderErrorEvent OnRenderError;` | An exception was raised while a frame was painted, for example in OnGetCellStyle. Raised once per run of failing frames, and again after a clean frame; the previous frame stays on screen. Without a handler the message goes to OutputDebugString, so a paint error is never silent. Printing and export still raise the exception. All editions. |
| `OnViewChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnViewChange;` | The number of rows in the view or in the data changed: a filter, the find panel with FindOnlyMatches, an insert, a delete or a new Data. Raised on the UI thread after the view is rebuilt, once per change, also for changes made by writer threads. All editions. |
| `OnCellClick: TsgcGridCellEvent` | [TsgcGridCellEvent](../types/TsgcGridCellEvent.md) | `__property TsgcGridCellEvent OnCellClick;` | A cell was clicked or double clicked: view row and column index. |
| `OnLinkClick: TsgcGridLinkClickEvent` | [TsgcGridLinkClickEvent](../types/TsgcGridLinkClickEvent.md) | `__property TsgcGridLinkClickEvent OnLinkClick;` | A gcdLink cell was clicked, or Enter was pressed on it: aText is the cell text and aURL the LinkField text, or aText when LinkField is empty. The grid never opens the link itself, and Ctrl and Shift clicks only select. All editions. |
| `OnCellDblClick: TsgcGridCellEvent` | [TsgcGridCellEvent](../types/TsgcGridCellEvent.md) | `__property TsgcGridCellEvent OnCellDblClick;` | A cell was clicked or double clicked: view row and column index. |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` | The selected row or cell changed. |
| `OnSortChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSortChange;` | A header click changed the sort. |
| `OnHeaderClick: TsgcGridHeaderClickEvent` | [TsgcGridHeaderClickEvent](../types/TsgcGridHeaderClickEvent.md) | `__property TsgcGridHeaderClickEvent OnHeaderClick;` | A header was clicked, or the keyboard sort was used, before the sort changes. aSort arrives True; set it to False to keep the current sort. All editions. |
| `OnHeaderButtonClick: TsgcGridColumnEvent` | [TsgcGridColumnEvent](../types/TsgcGridColumnEvent.md) | `__property TsgcGridColumnEvent OnHeaderButtonClick;` | The header button of a HeaderButton column was clicked. The button does not sort, drag or open the menu, and it is mouse only. All editions. |
| `OnColumnResized: TsgcGridColumnEvent` | [TsgcGridColumnEvent](../types/TsgcGridColumnEvent.md) | `__property TsgcGridColumnEvent OnColumnResized;` | A column was resized with the mouse. |
| `OnGetCellStyle: TsgcGridCellStyleEvent` | [TsgcGridCellStyleEvent](../types/TsgcGridCellStyleEvent.md) | `__property TsgcGridCellStyleEvent OnGetCellStyle;` | Last say on the colours and bold style of every painted cell. It runs inside the paint with the data lock held: read the grid cells, never the DataSet. See Conditional formatting. |
| `OnGetRowIndicator: TsgcGridGetRowIndicatorEvent` | [TsgcGridGetRowIndicatorEvent](../types/TsgcGridGetRowIndicatorEvent.md) | `__property TsgcGridGetRowIndicatorEvent OnGetRowIndicator;` | The glyph of the row indicator (griNone, griCurrent, griEdit, griInsert) of every painted data row when RowHeader holds grhIndicator. Sender is the grid. All editions. |
| `OnGetCellImage: TsgcGridGetCellImageEvent` | [TsgcGridGetCellImageEvent](../types/TsgcGridGetCellImageEvent.md) | `__property TsgcGridGetCellImageEvent OnGetCellImage;` | The image of a gcdImage cell whose value is not an image index, raised once per cache miss with an empty aImage. Sender is the renderer, whose ImageRequestWidth and ImageRequestHeight hold the size in device pixels of the box the image is drawn in, so a thumbnail of that size is enough. When aImage stays empty, a byte array value (a BLOB field) is decoded at the size of the cell as BMP or JPEG, GIF from Delphi 2007 and PNG from Delphi 2009. All editions. |
| `OnGetCellFont: TsgcGridCellFontEvent` | [TsgcGridCellFontEvent](../types/TsgcGridCellFontEvent.md) | `__property TsgcGridCellFontEvent OnGetCellFont;` | The font styles (gfsBold, gfsItalic, gfsUnderline, gfsStrikeOut) and the size in DIPs of a data cell, raised right after OnGetCellStyle. aSize 0 or less keeps the size; the row height does not change. Sender is the grid. All editions. |
| `OnGetTagStyle: TsgcGridGetTagStyleEvent` | [TsgcGridGetTagStyleEvent](../types/TsgcGridGetTagStyleEvent.md) | `__property TsgcGridGetTagStyleEvent OnGetTagStyle;` | The colours and the visibility of every tag of a gcdTags cell. All editions. See Cell Types. |
| `OnCustomDrawCell: TsgcGridCustomDrawCellEvent` | [TsgcGridCustomDrawCellEvent](../types/TsgcGridCustomDrawCellEvent.md) | `__property TsgcGridCustomDrawCellEvent OnCustomDrawCell;` | Draws a data cell after its background; aDefaultDraw False skips the default content. All editions. See Cell Types. |
| `OnGroupingChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnGroupingChange;` | The grouped columns or their levels changed, from the group panel or from code. |
| `OnGroupExpandChange: TsgcGridGroupExpandEvent` | [TsgcGridGroupExpandEvent](../types/TsgcGridGroupExpandEvent.md) | `__property TsgcGridGroupExpandEvent OnGroupExpandChange;` | A group was expanded or collapsed; aGroup is -1 after ExpandAll and CollapseAll. |
| `OnGetGroupText: TsgcGridGetGroupTextEvent` | [TsgcGridGetGroupTextEvent](../types/TsgcGridGetGroupTextEvent.md) | `__property TsgcGridGetGroupTextEvent OnGetGroupText;` | Changes the caption aText of the group row aGroup. Raised with the data lock held. |
| `OnFilterChange: TsgcGridColumnEvent` | [TsgcGridColumnEvent](../types/TsgcGridColumnEvent.md) | `__property TsgcGridColumnEvent OnFilterChange;` | A column filter changed from the popup, the filter row or ClearColumnFilter(s); aCol is -1 for several columns. All editions. |
| `OnSaveLayout: TsgcGridSaveLayoutEvent` | [TsgcGridSaveLayoutEvent](../types/TsgcGridSaveLayoutEvent.md) | `__property TsgcGridSaveLayoutEvent OnSaveLayout;` | Stores the layout aLayout of the key aKey (AutoSaveLayout or SaveLayoutNow). Set aHandled to True and no file is written. All editions. |
| `OnLoadLayout: TsgcGridLoadLayoutEvent` | [TsgcGridLoadLayoutEvent](../types/TsgcGridLoadLayoutEvent.md) | `__property TsgcGridLoadLayoutEvent OnLoadLayout;` | Returns the stored layout of the key aKey in aLayout. Set aHandled to True to use it instead of the file; an empty aLayout loads nothing and a layout that fails to load is ignored. All editions. |
| `OnColumnMoved: TsgcGridColumnMovedEvent` | [TsgcGridColumnMovedEvent](../types/TsgcGridColumnMovedEvent.md) | `__property TsgcGridColumnMovedEvent OnColumnMoved;` | A header drag moved a column (aFromIndex, aToIndex: Columns indexes). All editions. |
| `OnBeforePaste: TsgcGridBeforePasteEvent` | [TsgcGridBeforePasteEvent](../types/TsgcGridBeforePasteEvent.md) | `__property TsgcGridBeforePasteEvent OnBeforePaste;` | Before a paste: change aText or set aAllow to False. Registered edition only. |
| `OnAfterPaste: TsgcGridRangeEvent` | [TsgcGridRangeEvent](../types/TsgcGridRangeEvent.md) | `__property TsgcGridRangeEvent OnAfterPaste;` | After a complete paste, with the written range. Registered edition only. |
| `OnBeforeDelete: TsgcGridBeforeDeleteEvent` | [TsgcGridBeforeDeleteEvent](../types/TsgcGridBeforeDeleteEvent.md) | `__property TsgcGridBeforeDeleteEvent OnBeforeDelete;` | Before rows are deleted, with their count; set aAllow to False to keep them. There is no built-in dialog. Registered edition only. |
| `OnBeforeFill: TsgcGridBeforeFillEvent` | [TsgcGridBeforeFillEvent](../types/TsgcGridBeforeFillEvent.md) | `__property TsgcGridBeforeFillEvent OnBeforeFill;` |  |
| `OnAfterFill: TsgcGridRangeEvent` | [TsgcGridRangeEvent](../types/TsgcGridRangeEvent.md) | `__property TsgcGridRangeEvent OnAfterFill;` |  |
| `OnCreateEditor: TsgcVCLGridCreateEditorEvent` | [TsgcVCLGridCreateEditorEvent](../types/TsgcVCLGridCreateEditorEvent.md) | `__property TsgcVCLGridCreateEditorEvent OnCreateEditor;` | Every time an in-place editor opens: assign a TWinControl to aEditor to use it instead of the built-in editor of aKind. Registered edition only. See Cell Editors. |
| `OnGetEditorValue: TsgcVCLGridEditorValueEvent` | [TsgcVCLGridEditorValueEvent](../types/TsgcVCLGridEditorValueEvent.md) | `__property TsgcVCLGridEditorValueEvent OnGetEditorValue;` | Read the value from a custom editor, and load the value into it. Registered edition only. |
| `OnSetEditorValue: TsgcVCLGridEditorValueEvent` | [TsgcVCLGridEditorValueEvent](../types/TsgcVCLGridEditorValueEvent.md) | `__property TsgcVCLGridEditorValueEvent OnSetEditorValue;` | Read the value from a custom editor, and load the value into it. Registered edition only. |
| `OnGetLookupItems: TsgcGridGetLookupItemsEvent` | [TsgcGridGetLookupItemsEvent](../types/TsgcGridGetLookupItemsEvent.md) | `__property TsgcGridGetLookupItemsEvent OnGetLookupItems;` | The rows of the gedLookup editor for the typed text aFilter: fill aItems with '\|' separated rows, and set aFiltered to True to show them as returned. Sender is the grid. Registered edition only. |
| `OnTreeExpandChange: TsgcGridRowExpandEvent` | [TsgcGridRowExpandEvent](../types/TsgcGridRowExpandEvent.md) | `__property TsgcGridRowExpandEvent OnTreeExpandChange;` | A tree node was expanded or collapsed; aRow is -1 after ExpandAll and CollapseAll in tree mode. Registered edition only. |
| `OnDetailExpandChange: TsgcGridRowExpandEvent` | [TsgcGridRowExpandEvent](../types/TsgcGridRowExpandEvent.md) | `__property TsgcGridRowExpandEvent OnDetailExpandChange;` | A detail band was opened or closed; aRow is the master view row. Registered edition only. |
| `OnGetDetailData: TsgcGridGetDetailDataEvent` | [TsgcGridGetDetailDataEvent](../types/TsgcGridGetDetailDataEvent.md) | `__property TsgcGridGetDetailDataEvent OnGetDetailData;` | Fills the rows of a band (aData) for the master key aMasterKey; set aHandled to True to keep them. Sender is the grid. Raised with no lock held. Registered edition only. |
| `OnDetailCellClick: TsgcGridDetailCellEvent` | [TsgcGridDetailCellEvent](../types/TsgcGridDetailCellEvent.md) | `__property TsgcGridDetailCellEvent OnDetailCellClick;` | A cell of a band was clicked: aRow is the master view row, aDetailRow and aDetailCol the view row and Columns index of the band data. Registered edition only. |
| `OnGetDetailCellStyle: TsgcGridDetailCellStyleEvent` | [TsgcGridDetailCellStyleEvent](../types/TsgcGridDetailCellStyleEvent.md) | `__property TsgcGridDetailCellStyleEvent OnGetDetailCellStyle;` | Last say on the colours and bold style of a cell of a band, like OnGetCellStyle for the master cells; aRow, aDetailRow and aDetailCol as in OnDetailCellClick. Sender is the grid. See Master Detail. Registered edition only. |
| `OnGetDetailCellFont: TsgcGridDetailCellFontEvent` | [TsgcGridDetailCellFontEvent](../types/TsgcGridDetailCellFontEvent.md) | `__property TsgcGridDetailCellFontEvent OnGetDetailCellFont;` | Changes the font styles aStyles and the size aSize of a cell of a band; aRow, aDetailRow and aDetailCol as in OnDetailCellClick. A gcdLink cell of a band shows the hand cursor over its text; a handler that removes gfsUnderline from aStyles makes it plain text, with no hand cursor. Registered edition only. |
| `OnBeforeEdit: TsgcGridBeforeEditEvent` | [TsgcGridBeforeEditEvent](../types/TsgcGridBeforeEditEvent.md) | `__property TsgcGridBeforeEditEvent OnBeforeEdit;` | An editor is about to open; set aAllow to False to refuse (SGC_GRID_EDIT). |
| `OnValidate: TsgcGridValidateEvent` | [TsgcGridValidateEvent](../types/TsgcGridValidateEvent.md) | `__property TsgcGridValidateEvent OnValidate;` | The converted value before it is written; change it or reject it (SGC_GRID_EDIT). |
| `OnEdited: TsgcGridEditedEvent` | [TsgcGridEditedEvent](../types/TsgcGridEditedEvent.md) | `__property TsgcGridEditedEvent OnEdited;` | A value was written, with the old and the new value (SGC_GRID_EDIT). |
| `OnEditorChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEditorChange;` |  |
| `OnEditError: TsgcGridEditErrorEvent` | [TsgcGridEditErrorEvent](../types/TsgcGridEditErrorEvent.md) | `__property TsgcGridEditErrorEvent OnEditError;` | The text did not convert to the column DataType, or the value failed a validation rule of the column (for a paste, once for the first failing cell); aMessage can be changed (SGC_GRID_EDIT). |

## Methods

Delphi

```pascal
procedure ScrollToRow(aRow: Integer);
procedure PinRow(const aKey: string; aPosition: TsgcGridPinPosition = gppTop);
procedure UnpinRow(const aKey: string);
procedure ClearPinnedRows;
function RowPinPosition(aRow: Integer): TsgcGridPinPosition;
procedure GetPinnedRows(aPosition: TsgcGridPinPosition; aKeys: TStrings);
function RowAt(X, Y: Integer): Integer;
function ColAt(X, Y: Integer): Integer;
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer);
procedure GroupBy(const aFieldNames: array of string);
procedure ClearGrouping;
procedure ExpandAll;
procedure CollapseAll;
procedure ExpandGroup(aGroup: Integer);
procedure CollapseGroup(aGroup: Integer);
function GroupCount: Integer;
function GroupInfo(aGroup: Integer): TsgcGridGroupInfo;
function FooterSummary(aCol: Integer): Variant;
function FooterSummaryText(aCol: Integer): string;
procedure ExpandNode(aRow: Integer);
procedure CollapseNode(aRow: Integer);
procedure ExpandDetail(aRow: Integer);
procedure CollapseDetail(aRow: Integer);
function DetailExpanded(aRow: Integer): Boolean;
function DetailData(aRow: Integer): TsgcGridData;
procedure SaveToXLSX(aStream: TStream; const aSheetName: string = 'Sheet1');
procedure SaveToXLSX(const aFileName: string; const aSheetName: string = 'Sheet1');
procedure SaveToDOCX(aStream: TStream; const aTitle: string = ''; aOptions: TsgcGridExportOptions = [geoColors, geoSummaries]);
procedure SaveToDOCX(const aFileName: string; const aTitle: string = ''; aOptions: TsgcGridExportOptions = [geoColors, geoSummaries]);
procedure LoadFromXLSX(aStream: TStream; const aSheetName: string = '');
procedure LoadFromXLSX(const aFileName: string; const aSheetName: string = '');
function AddSheet(const aName: string = ''): Integer;
function DeleteSheet(aIndex: Integer): Boolean;
function RenameSheet(aIndex: Integer; const aName: string): Boolean;
function MoveSheet(aFrom, aTo: Integer): Boolean;
procedure ServerFetchRequired;
procedure SaveToHTML(aStream: TStream; const aTitle: string = ''; aOptions: TsgcGridExportOptions = [geoColors, geoSummaries]);
procedure SaveToHTML(const aFileName: string; const aTitle: string = ''; aOptions: TsgcGridExportOptions = [geoColors, geoSummaries]);
procedure SaveToCSV(aStream: TStream; aOptions: TsgcGridIOExportOptions = CS_SGC_GRID_IO_AS_SHOWN; aDelimiter: Char = ','; aInvariant: Boolean = True);
procedure SaveToCSV(const aFileName: string; aOptions: TsgcGridIOExportOptions = CS_SGC_GRID_IO_AS_SHOWN; aDelimiter: Char = ','; aInvariant: Boolean = True);
procedure SaveToJSON(aStream: TStream; aOptions: TsgcGridIOExportOptions = CS_SGC_GRID_IO_AS_SHOWN);
procedure SaveToJSON(const aFileName: string; aOptions: TsgcGridIOExportOptions = CS_SGC_GRID_IO_AS_SHOWN);
procedure ShowFilterPopup(aCol: Integer);
procedure ClearColumnFilter(aCol: Integer);
procedure ClearColumnFilters;
function FindNext: Boolean;
function FindPrevious: Boolean;
procedure ShowColumnChooser;
procedure BestFitColumn(aCol: Integer);
procedure BestFitColumns;
function SaveLayoutToString: string;
function LoadLayoutFromString(const aText: string): Boolean;
procedure SaveLayoutToStream(aStream: TStream);
function LoadLayoutFromStream(aStream: TStream): Boolean;
procedure SaveLayoutToFile(const aFileName: string);
function LoadLayoutFromFile(const aFileName: string): Boolean;
procedure SaveLayoutNow;
procedure ResetLayout;
procedure BeforeDestruction;
function CellSelected(aRow, aCol: Integer): Boolean;
function SelectedRows: TsgcGridIntArray;
procedure GetSelectedKeys(aKeys: TStrings);
function SelectionRange: TsgcGridCellRange;
procedure SelectAll;
procedure ClearSelection;
procedure InvertSelection;
procedure LinkClick(aRow, aCol: Integer);
function SelectionToText: string;
function PasteFromClipboard: Boolean;
function PasteText(const aText: string): Boolean;
function FillRange(const aSource, aTarget: TsgcGridCellRange): Boolean;
function FormatSelection(const aFormat: TsgcGridCellFormat; aParts: TsgcGridCellFormatParts): Boolean;
function ToggleSelectionFontStyle(aStyle: TsgcGridFontStyle): Boolean;
function ClearSelectionFormat: Boolean;
function SelectionFormat: TsgcGridCellFormat;
function Undo: Boolean;
function Redo: Boolean;
function CanUndo: Boolean;
function CanRedo: Boolean;
procedure ClearUndo;
function CanMoveRows: Boolean;
function MoveRow(aFromRow, aToRow: Integer): Boolean;
function MoveRows(aKeys: TStrings; aBefore: Integer): Boolean;
function InsertRow: Boolean;
function DeleteSelectedRows: Integer;
function StartEdit(aRow, aCol: Integer): Boolean;
function CommitEdit: Boolean;
procedure CancelEdit;
function ValidationError(aRow, aCol: Integer): string;
procedure ClearValidationErrors;
function CreatePrintSource: TsgcUIPageSource;
procedure Print(aShowDialog: Boolean = True);
function ShowPrintPreview: Boolean;
procedure ExportToPDF(const aFileName: string);
procedure ExportToPDF(aStream: TStream);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall ScrollToRow(int aRow);
void __fastcall PinRow(const UnicodeString aKey, TsgcGridPinPosition aPosition = gppTop);
void __fastcall UnpinRow(const UnicodeString aKey);
void __fastcall ClearPinnedRows();
TsgcGridPinPosition __fastcall RowPinPosition(int aRow);
void __fastcall GetPinnedRows(TsgcGridPinPosition aPosition, TStrings * aKeys);
int __fastcall RowAt(int X, int Y);
int __fastcall ColAt(int X, int Y);
void __fastcall SaveToPNG(const UnicodeString aFileName, int aWidth, int aHeight);
void __fastcall SaveToSVG(const UnicodeString aFileName, int aWidth, int aHeight);
void __fastcall GroupBy(const UnicodeString *aFieldNames, const NativeInt aFieldNames_High);
void __fastcall ClearGrouping();
void __fastcall ExpandAll();
void __fastcall CollapseAll();
void __fastcall ExpandGroup(int aGroup);
void __fastcall CollapseGroup(int aGroup);
int __fastcall GroupCount();
TsgcGridGroupInfo __fastcall GroupInfo(int aGroup);
System::Variant __fastcall FooterSummary(int aCol);
UnicodeString __fastcall FooterSummaryText(int aCol);
void __fastcall ExpandNode(int aRow);
void __fastcall CollapseNode(int aRow);
void __fastcall ExpandDetail(int aRow);
void __fastcall CollapseDetail(int aRow);
bool __fastcall DetailExpanded(int aRow);
TsgcGridData * __fastcall DetailData(int aRow);
void __fastcall SaveToXLSX(TStream * aStream, const UnicodeString aSheetName = 'Sheet1');
void __fastcall SaveToXLSX(const UnicodeString aFileName, const UnicodeString aSheetName = 'Sheet1');
void __fastcall SaveToDOCX(TStream * aStream, const UnicodeString aTitle = '', TsgcGridExportOptions aOptions = [geoColors, geoSummaries]);
void __fastcall SaveToDOCX(const UnicodeString aFileName, const UnicodeString aTitle = '', TsgcGridExportOptions aOptions = [geoColors, geoSummaries]);
void __fastcall LoadFromXLSX(TStream * aStream, const UnicodeString aSheetName = '');
void __fastcall LoadFromXLSX(const UnicodeString aFileName, const UnicodeString aSheetName = '');
int __fastcall AddSheet(const UnicodeString aName = '');
bool __fastcall DeleteSheet(int aIndex);
bool __fastcall RenameSheet(int aIndex, const UnicodeString aName);
bool __fastcall MoveSheet(int aFrom, int aTo);
void __fastcall ServerFetchRequired();
void __fastcall SaveToHTML(TStream * aStream, const UnicodeString aTitle = '', TsgcGridExportOptions aOptions = [geoColors, geoSummaries]);
void __fastcall SaveToHTML(const UnicodeString aFileName, const UnicodeString aTitle = '', TsgcGridExportOptions aOptions = [geoColors, geoSummaries]);
void __fastcall SaveToCSV(TStream * aStream, TsgcGridIOExportOptions aOptions = CS_SGC_GRID_IO_AS_SHOWN, wchar_t aDelimiter = ',', bool aInvariant = True);
void __fastcall SaveToCSV(const UnicodeString aFileName, TsgcGridIOExportOptions aOptions = CS_SGC_GRID_IO_AS_SHOWN, wchar_t aDelimiter = ',', bool aInvariant = True);
void __fastcall SaveToJSON(TStream * aStream, TsgcGridIOExportOptions aOptions = CS_SGC_GRID_IO_AS_SHOWN);
void __fastcall SaveToJSON(const UnicodeString aFileName, TsgcGridIOExportOptions aOptions = CS_SGC_GRID_IO_AS_SHOWN);
void __fastcall ShowFilterPopup(int aCol);
void __fastcall ClearColumnFilter(int aCol);
void __fastcall ClearColumnFilters();
bool __fastcall FindNext();
bool __fastcall FindPrevious();
void __fastcall ShowColumnChooser();
void __fastcall BestFitColumn(int aCol);
void __fastcall BestFitColumns();
UnicodeString __fastcall SaveLayoutToString();
bool __fastcall LoadLayoutFromString(const UnicodeString aText);
void __fastcall SaveLayoutToStream(TStream * aStream);
bool __fastcall LoadLayoutFromStream(TStream * aStream);
void __fastcall SaveLayoutToFile(const UnicodeString aFileName);
bool __fastcall LoadLayoutFromFile(const UnicodeString aFileName);
void __fastcall SaveLayoutNow();
void __fastcall ResetLayout();
void __fastcall BeforeDestruction();
bool __fastcall CellSelected(int aRow, int aCol);
TsgcGridIntArray __fastcall SelectedRows();
void __fastcall GetSelectedKeys(TStrings * aKeys);
TsgcGridCellRange __fastcall SelectionRange();
void __fastcall SelectAll();
void __fastcall ClearSelection();
void __fastcall InvertSelection();
void __fastcall LinkClick(int aRow, int aCol);
UnicodeString __fastcall SelectionToText();
bool __fastcall PasteFromClipboard();
bool __fastcall PasteText(const UnicodeString aText);
bool __fastcall FillRange(const TsgcGridCellRange &aSource, const TsgcGridCellRange &aTarget);
bool __fastcall FormatSelection(const TsgcGridCellFormat &aFormat, TsgcGridCellFormatParts aParts);
bool __fastcall ToggleSelectionFontStyle(TsgcGridFontStyle aStyle);
bool __fastcall ClearSelectionFormat();
TsgcGridCellFormat __fastcall SelectionFormat();
bool __fastcall Undo();
bool __fastcall Redo();
bool __fastcall CanUndo();
bool __fastcall CanRedo();
void __fastcall ClearUndo();
bool __fastcall CanMoveRows();
bool __fastcall MoveRow(int aFromRow, int aToRow);
bool __fastcall MoveRows(TStrings * aKeys, int aBefore);
bool __fastcall InsertRow();
int __fastcall DeleteSelectedRows();
bool __fastcall StartEdit(int aRow, int aCol);
bool __fastcall CommitEdit();
void __fastcall CancelEdit();
UnicodeString __fastcall ValidationError(int aRow, int aCol);
void __fastcall ClearValidationErrors();
TsgcUIPageSource * __fastcall CreatePrintSource();
void __fastcall Print(bool aShowDialog = True);
bool __fastcall ShowPrintPreview();
void __fastcall ExportToPDF(const UnicodeString aFileName);
void __fastcall ExportToPDF(TStream * aStream);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

| Methods | Description |
| --- | --- |
| `ScrollToRow` | Scrolls the view row into view. |
| `PinRow` | Pins the row of the data key aKey at the top (gppTop, the default) or at the bottom (gppBottom); gppNone unpins it. All editions. See Pinned Rows. |
| `UnpinRow` | Unpins one row or every row, with one OnRowPinned per key. All editions. |
| `ClearPinnedRows` | Unpins one row or every row, with one OnRowPinned per key. All editions. |
| `RowPinPosition` | The pin position of the view row aRow, gppNone when it is not pinned. All editions. |
| `GetPinnedRows` | Fills aKeys with the keys pinned at aPosition, in pin order. All editions. |
| `RowAt` | The view row and the column index under a point, -1 for none. |
| `ColAt` | The view row and the column index under a point, -1 for none. |
| `SaveToPNG` | Writes the current view to a PNG file. |
| `SaveToSVG` | Writes the current view to an SVG file. |
| `GroupBy` | Groups by the given fields (FieldName, level 0 first; unknown fields are ignored), or removes the grouping. |
| `ClearGrouping` | Groups by the given fields (FieldName, level 0 first; unknown fields are ignored), or removes the grouping. |
| `ExpandAll` | Expands or collapses every group, and the new groups from now on. In tree mode they act on the tree nodes (Registered edition). |
| `CollapseAll` | Expands or collapses every group, and the new groups from now on. In tree mode they act on the tree nodes (Registered edition). |
| `ExpandGroup` | Expands or collapses one group. |
| `CollapseGroup` | Expands or collapses one group. |
| `GroupCount` | The number of groups. |
| `GroupInfo` | Level, parent, column, member, row count, state and line of a group. |
| `FooterSummary` | The footer value of a column (Columns index) and its text; Null and an empty string when the column has no SummaryType. |
| `FooterSummaryText` | The footer value of a column (Columns index) and its text; Null and an empty string when the column has no SummaryType. |
| `ExpandNode` | Expands or collapses the tree node of the view row aRow and raises OnTreeExpandChange. Registered edition only. |
| `CollapseNode` | Expands or collapses the tree node of the view row aRow and raises OnTreeExpandChange. Registered edition only. |
| `ExpandDetail` | Opens or closes the detail band of the master view row aRow and raises OnDetailExpandChange. Registered edition only. |
| `CollapseDetail` | Opens or closes the detail band of the master view row aRow and raises OnDetailExpandChange. Registered edition only. |
| `DetailExpanded` | True when the band of the view row aRow is open. Registered edition only. |
| `DetailData` | The rows of the band of the view row aRow, nil when it is collapsed. Read only. Registered edition only. |
| `SaveToXLSX` | Writes the grid as an Excel workbook with the current column widths and FrozenColumns. In ExcelMode it writes every sheet with its formulas and cell formats. Registered edition only. See Excel Export. |
| `SaveToDOCX` | Writes the same view as SaveToHTML as a Word document, on A4 pages that turn to landscape for a wide grid. Registered edition only. See HTML and Word Export. |
| `LoadFromXLSX` | Reads a sheet of an Excel workbook into Data. In ExcelMode an empty aSheetName loads every sheet with its formulas and formats. Clears the undo history and the selection. Registered edition only. See Excel Mode. |
| `AddSheet` | Adds a sheet and returns its index, -1 for an invalid or duplicate name. Registered edition only. See Sheets. |
| `DeleteSheet` | Asks OnBeforeSheetDelete and deletes the sheet; never the last one. Registered edition only. |
| `RenameSheet` | Renames a sheet and rewrites the formulas that name it. Registered edition only. |
| `MoveSheet` | Moves a sheet. Registered edition only. |
| `SaveToHTML` | Writes the grid as an HTML document as shown: the visible columns with their widths on screen, the bands, the group rows, the summaries, the footer and the theme and format rule colours. See HTML and Word Export. |
| `SaveToCSV` | Writes the visible columns as CSV as shown: by aOptions, the group rows, a footer line per group and the footer summaries. See JSON and CSV. |
| `SaveToJSON` | Writes the visible columns as JSON as shown: by aOptions, the rows nested in group objects with their summaries, and the footer summaries. See JSON and CSV. |
| `ShowFilterPopup` | Opens the filter popup of the column aCol (Columns index) under its header. All editions. |
| `ClearColumnFilter` | Clears the filter of one column or of every column, and raises OnFilterChange. All editions. |
| `ClearColumnFilters` | Clears the filter of one column or of every column, and raises OnFilterChange. All editions. |
| `FindNext` | Focuses the next or previous cell that contains FindText, row by row from the focused cell, wrapping. False when there is none. All editions. |
| `FindPrevious` | Focuses the next or previous cell that contains FindText, row by row from the focused cell, wrapping. False when there is none. All editions. |
| `ShowColumnChooser` | Opens the column chooser under the header. All editions. |
| `BestFitColumn` | Fits the width of one column, or of every visible column, to its header and cells. All editions. |
| `BestFitColumns` | Fits the width of one column, or of every visible column, to its header and cells. All editions. |
| `SaveLayoutToString` | The layout as JSON: column order, widths, visibility, sorting, grouping, filters, bands and panel options. All editions. See Layout Persistence. |
| `LoadLayoutFromString` | Applies a saved layout. False, and nothing changed, when aText is not a layout. All editions. |
| `SaveLayoutToStream` | The layout as UTF-8 JSON in a stream. All editions. |
| `LoadLayoutFromStream` | The layout as UTF-8 JSON in a stream. All editions. |
| `SaveLayoutToFile` | The layout in a file. Loading a missing file returns False. All editions. |
| `LoadLayoutFromFile` | The layout in a file. Loading a missing file returns False. All editions. |
| `SaveLayoutNow` | Saves the layout now, through OnSaveLayout or to the default layout file. Works without AutoSaveLayout and does nothing at design time. All editions. |
| `ResetLayout` | Restores the design layout captured before the automatic load of AutoSaveLayout, summaries included; nothing happens before one was captured. All editions. |
| `CellSelected` | True when the cell (view row, Columns index) is selected. All editions. |
| `SelectedRows` | The selected view rows, ascending. All editions. |
| `GetSelectedKeys` | Fills aKeys with the keys of the selected rows in the view. All editions. |
| `SelectionRange` | gsmCellRange: the range (view rows, visible column positions); the other modes: the focused cell. All editions. |
| `SelectAll` | Selects every row (gsmMultiRow, gsmCellRange only), or nothing. All editions. |
| `ClearSelection` | Selects every row (gsmMultiRow, gsmCellRange only), or nothing. All editions. |
| `InvertSelection` | Flips the selection of every row of the view, in gsmMultiRow only. Rows hidden by a filter keep their state. All editions. |
| `LinkClick` | Raises OnLinkClick for a cell of a gcdLink column, as a click, the Enter key and the accessibility Invoke do. All editions. |
| `SelectionToText` | The tab separated text Ctrl+C copies. All editions. |
| `PasteFromClipboard` | Pastes tab separated text into the range or from the focused cell, as one undo step. True when cells were written. Registered edition only. See Clipboard Paste. |
| `PasteText` | Pastes tab separated text into the range or from the focused cell, as one undo step. True when cells were written. Registered edition only. See Clipboard Paste. |
| `FormatSelection` | Merges the parts aParts of the TsgcGridCellFormat aFormat over every cell of the range, or the focused cell, as one undo step. False when ReadOnly or nothing changed. Registered edition only. See Cell Formatting. |
| `ToggleSelectionFontStyle` | Adds or removes a font style with the Excel rule (Ctrl+B, Ctrl+I, Ctrl+U, Ctrl+5). Registered edition only. |
| `ClearSelectionFormat` | Removes the format of the range or the focused cell, one undo step. Registered edition only. |
| `SelectionFormat` | The format of the focused cell, for a toolbar. Registered edition only. |
| `Undo` | Undoes or redoes the last step. True when something was applied. Registered edition only. |
| `Redo` | Undoes or redoes the last step. True when something was applied. Registered edition only. |
| `CanUndo` | True when there is a step and the grid is not ReadOnly. Registered edition only. |
| `CanRedo` | True when there is a step and the grid is not ReadOnly. Registered edition only. |
| `ClearUndo` | Removes every undo and redo step. Registered edition only. |
| `CanMoveRows` | True when rows can move: AllowRowMove True, ReadOnly False, no sort, no grouping, no tree, no card view, no server or virtual mode and no write back to a DataSet. Registered edition only. |
| `MoveRow` | Moves the view row aFromRow so that it ends as the view row aToRow. One undo step. Registered edition only. See Row Reordering. |
| `MoveRows` | Moves the rows of aKeys, in view order, before the view row aBefore (the view row count: the end). One undo step. Registered edition only. |
| `InsertRow` | Adds a row and focuses it. Needs AllowInsert. Registered edition only. |
| `DeleteSelectedRows` | Deletes the selected rows after OnBeforeDelete and returns how many were deleted. Needs AllowDelete. Registered edition only. |
| `StartEdit` | Opens the editor on a cell, or toggles a boolean cell (SGC_GRID_EDIT). |
| `CommitEdit` | Converts, validates and writes the editor text; False keeps the editor open (SGC_GRID_EDIT). |
| `CancelEdit` | Closes the editor without writing (SGC_GRID_EDIT). |
| `ValidationError` | The validation message of a cell: the failed rule of its last write (commit or paste), else, with ShowValidationErrors, the first rule its current value breaks; empty when there is none (SGC_GRID_EDIT). |
| `ClearValidationErrors` | Forgets the failed writes, so their error markers go away (SGC_GRID_EDIT). |
| `CreatePrintSource` | Returns a new page source (TsgcGridPrintSource) with the current content of the grid, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it. |
| `Print` | Prints the grid. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing. |
| `ShowPrintPreview` | Shows the modal print preview of the grid and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview. |
| `ExportToPDF` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |

## Method details

### ScrollToRow

Scrolls the view row into view.

```pascal
procedure ScrollToRow(aRow: Integer);
```

```cpp
void __fastcall ScrollToRow(int aRow);
```

### PinRow

Pins the row of the data key aKey at the top (gppTop, the default) or at the bottom (gppBottom); gppNone unpins it. All editions. See Pinned Rows.

```pascal
procedure PinRow(const aKey: string; aPosition: TsgcGridPinPosition = gppTop);
```

```cpp
void __fastcall PinRow(const UnicodeString aKey, TsgcGridPinPosition aPosition = gppTop);
```

### UnpinRow

Unpins one row or every row, with one OnRowPinned per key. All editions.

```pascal
procedure UnpinRow(const aKey: string);
```

```cpp
void __fastcall UnpinRow(const UnicodeString aKey);
```

### ClearPinnedRows

Unpins one row or every row, with one OnRowPinned per key. All editions.

```pascal
procedure ClearPinnedRows;
```

```cpp
void __fastcall ClearPinnedRows();
```

### RowPinPosition

The pin position of the view row aRow, gppNone when it is not pinned. All editions.

```pascal
function RowPinPosition(aRow: Integer): TsgcGridPinPosition;
```

```cpp
TsgcGridPinPosition __fastcall RowPinPosition(int aRow);
```

**Returns:** TsgcGridPinPosition

### GetPinnedRows

Fills aKeys with the keys pinned at aPosition, in pin order. All editions.

```pascal
procedure GetPinnedRows(aPosition: TsgcGridPinPosition; aKeys: TStrings);
```

```cpp
void __fastcall GetPinnedRows(TsgcGridPinPosition aPosition, TStrings * aKeys);
```

### RowAt

The view row and the column index under a point, -1 for none.

```pascal
function RowAt(X, Y: Integer): Integer;
```

```cpp
int __fastcall RowAt(int X, int Y);
```

**Returns:** Integer

### ColAt

The view row and the column index under a point, -1 for none.

```pascal
function ColAt(X, Y: Integer): Integer;
```

```cpp
int __fastcall ColAt(int X, int Y);
```

**Returns:** Integer

### SaveToPNG

Writes the current view to a PNG file.

```pascal
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer);
```

```cpp
void __fastcall SaveToPNG(const UnicodeString aFileName, int aWidth, int aHeight);
```

### SaveToSVG

Writes the current view to an SVG file.

```pascal
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer);
```

```cpp
void __fastcall SaveToSVG(const UnicodeString aFileName, int aWidth, int aHeight);
```

### GroupBy

Groups by the given fields (FieldName, level 0 first; unknown fields are ignored), or removes the grouping.

```pascal
procedure GroupBy(const aFieldNames: array of string);
```

```cpp
void __fastcall GroupBy(const UnicodeString *aFieldNames, const NativeInt aFieldNames_High);
```

### ClearGrouping

Groups by the given fields (FieldName, level 0 first; unknown fields are ignored), or removes the grouping.

```pascal
procedure ClearGrouping;
```

```cpp
void __fastcall ClearGrouping();
```

### ExpandAll

Expands or collapses every group, and the new groups from now on. In tree mode they act on the tree nodes (Registered edition).

```pascal
procedure ExpandAll;
```

```cpp
void __fastcall ExpandAll();
```

### CollapseAll

Expands or collapses every group, and the new groups from now on. In tree mode they act on the tree nodes (Registered edition).

```pascal
procedure CollapseAll;
```

```cpp
void __fastcall CollapseAll();
```

### ExpandGroup

Expands or collapses one group.

```pascal
procedure ExpandGroup(aGroup: Integer);
```

```cpp
void __fastcall ExpandGroup(int aGroup);
```

### CollapseGroup

Expands or collapses one group.

```pascal
procedure CollapseGroup(aGroup: Integer);
```

```cpp
void __fastcall CollapseGroup(int aGroup);
```

### GroupCount

The number of groups.

```pascal
function GroupCount: Integer;
```

```cpp
int __fastcall GroupCount();
```

**Returns:** Integer

### GroupInfo

Level, parent, column, member, row count, state and line of a group.

```pascal
function GroupInfo(aGroup: Integer): TsgcGridGroupInfo;
```

```cpp
TsgcGridGroupInfo __fastcall GroupInfo(int aGroup);
```

**Returns:** TsgcGridGroupInfo

### FooterSummary

The footer value of a column (Columns index) and its text; Null and an empty string when the column has no SummaryType.

```pascal
function FooterSummary(aCol: Integer): Variant;
```

```cpp
System::Variant __fastcall FooterSummary(int aCol);
```

**Returns:** Variant, string

### FooterSummaryText

The footer value of a column (Columns index) and its text; Null and an empty string when the column has no SummaryType.

```pascal
function FooterSummaryText(aCol: Integer): string;
```

```cpp
UnicodeString __fastcall FooterSummaryText(int aCol);
```

**Returns:** Variant, string

### ExpandNode

Expands or collapses the tree node of the view row aRow and raises OnTreeExpandChange. Registered edition only.

```pascal
procedure ExpandNode(aRow: Integer);
```

```cpp
void __fastcall ExpandNode(int aRow);
```

### CollapseNode

Expands or collapses the tree node of the view row aRow and raises OnTreeExpandChange. Registered edition only.

```pascal
procedure CollapseNode(aRow: Integer);
```

```cpp
void __fastcall CollapseNode(int aRow);
```

### ExpandDetail

Opens or closes the detail band of the master view row aRow and raises OnDetailExpandChange. Registered edition only.

```pascal
procedure ExpandDetail(aRow: Integer);
```

```cpp
void __fastcall ExpandDetail(int aRow);
```

### CollapseDetail

Opens or closes the detail band of the master view row aRow and raises OnDetailExpandChange. Registered edition only.

```pascal
procedure CollapseDetail(aRow: Integer);
```

```cpp
void __fastcall CollapseDetail(int aRow);
```

### DetailExpanded

True when the band of the view row aRow is open. Registered edition only.

```pascal
function DetailExpanded(aRow: Integer): Boolean;
```

```cpp
bool __fastcall DetailExpanded(int aRow);
```

**Returns:** Boolean

### DetailData

The rows of the band of the view row aRow, nil when it is collapsed. Read only. Registered edition only.

```pascal
function DetailData(aRow: Integer): TsgcGridData;
```

```cpp
TsgcGridData * __fastcall DetailData(int aRow);
```

**Returns:** TsgcGridData

### SaveToXLSX

Writes the grid as an Excel workbook with the current column widths and FrozenColumns. In ExcelMode it writes every sheet with its formulas and cell formats. Registered edition only. See Excel Export.

```pascal
procedure SaveToXLSX(aStream: TStream; const aSheetName: string = 'Sheet1');
procedure SaveToXLSX(const aFileName: string; const aSheetName: string = 'Sheet1');
```

```cpp
void __fastcall SaveToXLSX(TStream * aStream, const UnicodeString aSheetName = 'Sheet1');
void __fastcall SaveToXLSX(const UnicodeString aFileName, const UnicodeString aSheetName = 'Sheet1');
```

### SaveToDOCX

Writes the same view as SaveToHTML as a Word document, on A4 pages that turn to landscape for a wide grid. Registered edition only. See HTML and Word Export.

```pascal
procedure SaveToDOCX(aStream: TStream; const aTitle: string = ''; aOptions: TsgcGridExportOptions = [geoColors, geoSummaries]);
procedure SaveToDOCX(const aFileName: string; const aTitle: string = ''; aOptions: TsgcGridExportOptions = [geoColors, geoSummaries]);
```

```cpp
void __fastcall SaveToDOCX(TStream * aStream, const UnicodeString aTitle = '', TsgcGridExportOptions aOptions = [geoColors, geoSummaries]);
void __fastcall SaveToDOCX(const UnicodeString aFileName, const UnicodeString aTitle = '', TsgcGridExportOptions aOptions = [geoColors, geoSummaries]);
```

### LoadFromXLSX

Reads a sheet of an Excel workbook into Data. In ExcelMode an empty aSheetName loads every sheet with its formulas and formats. Clears the undo history and the selection. Registered edition only. See Excel Mode.

```pascal
procedure LoadFromXLSX(aStream: TStream; const aSheetName: string = '');
procedure LoadFromXLSX(const aFileName: string; const aSheetName: string = '');
```

```cpp
void __fastcall LoadFromXLSX(TStream * aStream, const UnicodeString aSheetName = '');
void __fastcall LoadFromXLSX(const UnicodeString aFileName, const UnicodeString aSheetName = '');
```

### AddSheet

Adds a sheet and returns its index, -1 for an invalid or duplicate name. Registered edition only. See Sheets.

```pascal
function AddSheet(const aName: string = ''): Integer;
```

```cpp
int __fastcall AddSheet(const UnicodeString aName = '');
```

**Returns:** Integer

### DeleteSheet

Asks OnBeforeSheetDelete and deletes the sheet; never the last one. Registered edition only.

```pascal
function DeleteSheet(aIndex: Integer): Boolean;
```

```cpp
bool __fastcall DeleteSheet(int aIndex);
```

**Returns:** Boolean

### RenameSheet

Renames a sheet and rewrites the formulas that name it. Registered edition only.

```pascal
function RenameSheet(aIndex: Integer; const aName: string): Boolean;
```

```cpp
bool __fastcall RenameSheet(int aIndex, const UnicodeString aName);
```

**Returns:** Boolean

### MoveSheet

Moves a sheet. Registered edition only.

```pascal
function MoveSheet(aFrom, aTo: Integer): Boolean;
```

```cpp
bool __fastcall MoveSheet(int aFrom, int aTo);
```

**Returns:** Boolean

### SaveToHTML

Writes the grid as an HTML document as shown: the visible columns with their widths on screen, the bands, the group rows, the summaries, the footer and the theme and format rule colours. See HTML and Word Export.

```pascal
procedure SaveToHTML(aStream: TStream; const aTitle: string = ''; aOptions: TsgcGridExportOptions = [geoColors, geoSummaries]);
procedure SaveToHTML(const aFileName: string; const aTitle: string = ''; aOptions: TsgcGridExportOptions = [geoColors, geoSummaries]);
```

```cpp
void __fastcall SaveToHTML(TStream * aStream, const UnicodeString aTitle = '', TsgcGridExportOptions aOptions = [geoColors, geoSummaries]);
void __fastcall SaveToHTML(const UnicodeString aFileName, const UnicodeString aTitle = '', TsgcGridExportOptions aOptions = [geoColors, geoSummaries]);
```

### SaveToCSV

Writes the visible columns as CSV as shown: by aOptions, the group rows, a footer line per group and the footer summaries. See JSON and CSV.

```pascal
procedure SaveToCSV(aStream: TStream; aOptions: TsgcGridIOExportOptions = CS_SGC_GRID_IO_AS_SHOWN; aDelimiter: Char = ','; aInvariant: Boolean = True);
procedure SaveToCSV(const aFileName: string; aOptions: TsgcGridIOExportOptions = CS_SGC_GRID_IO_AS_SHOWN; aDelimiter: Char = ','; aInvariant: Boolean = True);
```

```cpp
void __fastcall SaveToCSV(TStream * aStream, TsgcGridIOExportOptions aOptions = CS_SGC_GRID_IO_AS_SHOWN, wchar_t aDelimiter = ',', bool aInvariant = True);
void __fastcall SaveToCSV(const UnicodeString aFileName, TsgcGridIOExportOptions aOptions = CS_SGC_GRID_IO_AS_SHOWN, wchar_t aDelimiter = ',', bool aInvariant = True);
```

### SaveToJSON

Writes the visible columns as JSON as shown: by aOptions, the rows nested in group objects with their summaries, and the footer summaries. See JSON and CSV.

```pascal
procedure SaveToJSON(aStream: TStream; aOptions: TsgcGridIOExportOptions = CS_SGC_GRID_IO_AS_SHOWN);
procedure SaveToJSON(const aFileName: string; aOptions: TsgcGridIOExportOptions = CS_SGC_GRID_IO_AS_SHOWN);
```

```cpp
void __fastcall SaveToJSON(TStream * aStream, TsgcGridIOExportOptions aOptions = CS_SGC_GRID_IO_AS_SHOWN);
void __fastcall SaveToJSON(const UnicodeString aFileName, TsgcGridIOExportOptions aOptions = CS_SGC_GRID_IO_AS_SHOWN);
```

### ShowFilterPopup

Opens the filter popup of the column aCol (Columns index) under its header. All editions.

```pascal
procedure ShowFilterPopup(aCol: Integer);
```

```cpp
void __fastcall ShowFilterPopup(int aCol);
```

### ClearColumnFilter

Clears the filter of one column or of every column, and raises OnFilterChange. All editions.

```pascal
procedure ClearColumnFilter(aCol: Integer);
```

```cpp
void __fastcall ClearColumnFilter(int aCol);
```

### ClearColumnFilters

Clears the filter of one column or of every column, and raises OnFilterChange. All editions.

```pascal
procedure ClearColumnFilters;
```

```cpp
void __fastcall ClearColumnFilters();
```

### FindNext

Focuses the next or previous cell that contains FindText, row by row from the focused cell, wrapping. False when there is none. All editions.

```pascal
function FindNext: Boolean;
```

```cpp
bool __fastcall FindNext();
```

**Returns:** Boolean

### FindPrevious

Focuses the next or previous cell that contains FindText, row by row from the focused cell, wrapping. False when there is none. All editions.

```pascal
function FindPrevious: Boolean;
```

```cpp
bool __fastcall FindPrevious();
```

**Returns:** Boolean

### ShowColumnChooser

Opens the column chooser under the header. All editions.

```pascal
procedure ShowColumnChooser;
```

```cpp
void __fastcall ShowColumnChooser();
```

### BestFitColumn

Fits the width of one column, or of every visible column, to its header and cells. All editions.

```pascal
procedure BestFitColumn(aCol: Integer);
```

```cpp
void __fastcall BestFitColumn(int aCol);
```

### BestFitColumns

Fits the width of one column, or of every visible column, to its header and cells. All editions.

```pascal
procedure BestFitColumns;
```

```cpp
void __fastcall BestFitColumns();
```

### SaveLayoutToString

The layout as JSON: column order, widths, visibility, sorting, grouping, filters, bands and panel options. All editions. See Layout Persistence.

```pascal
function SaveLayoutToString: string;
```

```cpp
UnicodeString __fastcall SaveLayoutToString();
```

**Returns:** string

### LoadLayoutFromString

Applies a saved layout. False, and nothing changed, when aText is not a layout. All editions.

```pascal
function LoadLayoutFromString(const aText: string): Boolean;
```

```cpp
bool __fastcall LoadLayoutFromString(const UnicodeString aText);
```

**Returns:** Boolean

### SaveLayoutToStream

The layout as UTF-8 JSON in a stream. All editions.

```pascal
procedure SaveLayoutToStream(aStream: TStream);
```

```cpp
void __fastcall SaveLayoutToStream(TStream * aStream);
```

### LoadLayoutFromStream

The layout as UTF-8 JSON in a stream. All editions.

```pascal
function LoadLayoutFromStream(aStream: TStream): Boolean;
```

```cpp
bool __fastcall LoadLayoutFromStream(TStream * aStream);
```

**Returns:** Boolean (load)

### SaveLayoutToFile

The layout in a file. Loading a missing file returns False. All editions.

```pascal
procedure SaveLayoutToFile(const aFileName: string);
```

```cpp
void __fastcall SaveLayoutToFile(const UnicodeString aFileName);
```

### LoadLayoutFromFile

The layout in a file. Loading a missing file returns False. All editions.

```pascal
function LoadLayoutFromFile(const aFileName: string): Boolean;
```

```cpp
bool __fastcall LoadLayoutFromFile(const UnicodeString aFileName);
```

**Returns:** Boolean (load)

### SaveLayoutNow

Saves the layout now, through OnSaveLayout or to the default layout file. Works without AutoSaveLayout and does nothing at design time. All editions.

```pascal
procedure SaveLayoutNow;
```

```cpp
void __fastcall SaveLayoutNow();
```

### ResetLayout

Restores the design layout captured before the automatic load of AutoSaveLayout, summaries included; nothing happens before one was captured. All editions.

```pascal
procedure ResetLayout;
```

```cpp
void __fastcall ResetLayout();
```

### CellSelected

True when the cell (view row, Columns index) is selected. All editions.

```pascal
function CellSelected(aRow, aCol: Integer): Boolean;
```

```cpp
bool __fastcall CellSelected(int aRow, int aCol);
```

**Returns:** Boolean

### SelectedRows

The selected view rows, ascending. All editions.

```pascal
function SelectedRows: TsgcGridIntArray;
```

```cpp
TsgcGridIntArray __fastcall SelectedRows();
```

**Returns:** TsgcGridIntArray

### GetSelectedKeys

Fills aKeys with the keys of the selected rows in the view. All editions.

```pascal
procedure GetSelectedKeys(aKeys: TStrings);
```

```cpp
void __fastcall GetSelectedKeys(TStrings * aKeys);
```

### SelectionRange

gsmCellRange: the range (view rows, visible column positions); the other modes: the focused cell. All editions.

```pascal
function SelectionRange: TsgcGridCellRange;
```

```cpp
TsgcGridCellRange __fastcall SelectionRange();
```

**Returns:** TsgcGridCellRange

### SelectAll

Selects every row (gsmMultiRow, gsmCellRange only), or nothing. All editions.

```pascal
procedure SelectAll;
```

```cpp
void __fastcall SelectAll();
```

### ClearSelection

Selects every row (gsmMultiRow, gsmCellRange only), or nothing. All editions.

```pascal
procedure ClearSelection;
```

```cpp
void __fastcall ClearSelection();
```

### InvertSelection

Flips the selection of every row of the view, in gsmMultiRow only. Rows hidden by a filter keep their state. All editions.

```pascal
procedure InvertSelection;
```

```cpp
void __fastcall InvertSelection();
```

### LinkClick

Raises OnLinkClick for a cell of a gcdLink column, as a click, the Enter key and the accessibility Invoke do. All editions.

```pascal
procedure LinkClick(aRow, aCol: Integer);
```

```cpp
void __fastcall LinkClick(int aRow, int aCol);
```

### SelectionToText

The tab separated text Ctrl+C copies. All editions.

```pascal
function SelectionToText: string;
```

```cpp
UnicodeString __fastcall SelectionToText();
```

**Returns:** string

### PasteFromClipboard

Pastes tab separated text into the range or from the focused cell, as one undo step. True when cells were written. Registered edition only. See Clipboard Paste.

```pascal
function PasteFromClipboard: Boolean;
```

```cpp
bool __fastcall PasteFromClipboard();
```

**Returns:** Boolean

### PasteText

Pastes tab separated text into the range or from the focused cell, as one undo step. True when cells were written. Registered edition only. See Clipboard Paste.

```pascal
function PasteText(const aText: string): Boolean;
```

```cpp
bool __fastcall PasteText(const UnicodeString aText);
```

**Returns:** Boolean

### FormatSelection

Merges the parts aParts of the TsgcGridCellFormat aFormat over every cell of the range, or the focused cell, as one undo step. False when ReadOnly or nothing changed. Registered edition only. See Cell Formatting.

```pascal
function FormatSelection(const aFormat: TsgcGridCellFormat; aParts: TsgcGridCellFormatParts): Boolean;
```

```cpp
bool __fastcall FormatSelection(const TsgcGridCellFormat &aFormat, TsgcGridCellFormatParts aParts);
```

**Returns:** Boolean

### ToggleSelectionFontStyle

Adds or removes a font style with the Excel rule (Ctrl+B, Ctrl+I, Ctrl+U, Ctrl+5). Registered edition only.

```pascal
function ToggleSelectionFontStyle(aStyle: TsgcGridFontStyle): Boolean;
```

```cpp
bool __fastcall ToggleSelectionFontStyle(TsgcGridFontStyle aStyle);
```

**Returns:** Boolean

### ClearSelectionFormat

Removes the format of the range or the focused cell, one undo step. Registered edition only.

```pascal
function ClearSelectionFormat: Boolean;
```

```cpp
bool __fastcall ClearSelectionFormat();
```

**Returns:** Boolean

### SelectionFormat

The format of the focused cell, for a toolbar. Registered edition only.

```pascal
function SelectionFormat: TsgcGridCellFormat;
```

```cpp
TsgcGridCellFormat __fastcall SelectionFormat();
```

**Returns:** TsgcGridCellFormat

### Undo

Undoes or redoes the last step. True when something was applied. Registered edition only.

```pascal
function Undo: Boolean;
```

```cpp
bool __fastcall Undo();
```

**Returns:** Boolean

### Redo

Undoes or redoes the last step. True when something was applied. Registered edition only.

```pascal
function Redo: Boolean;
```

```cpp
bool __fastcall Redo();
```

**Returns:** Boolean

### CanUndo

True when there is a step and the grid is not ReadOnly. Registered edition only.

```pascal
function CanUndo: Boolean;
```

```cpp
bool __fastcall CanUndo();
```

**Returns:** Boolean

### CanRedo

True when there is a step and the grid is not ReadOnly. Registered edition only.

```pascal
function CanRedo: Boolean;
```

```cpp
bool __fastcall CanRedo();
```

**Returns:** Boolean

### ClearUndo

Removes every undo and redo step. Registered edition only.

```pascal
procedure ClearUndo;
```

```cpp
void __fastcall ClearUndo();
```

### CanMoveRows

True when rows can move: AllowRowMove True, ReadOnly False, no sort, no grouping, no tree, no card view, no server or virtual mode and no write back to a DataSet. Registered edition only.

```pascal
function CanMoveRows: Boolean;
```

```cpp
bool __fastcall CanMoveRows();
```

**Returns:** Boolean

### MoveRow

Moves the view row aFromRow so that it ends as the view row aToRow. One undo step. Registered edition only. See Row Reordering.

```pascal
function MoveRow(aFromRow, aToRow: Integer): Boolean;
```

```cpp
bool __fastcall MoveRow(int aFromRow, int aToRow);
```

**Returns:** Boolean

### MoveRows

Moves the rows of aKeys, in view order, before the view row aBefore (the view row count: the end). One undo step. Registered edition only.

```pascal
function MoveRows(aKeys: TStrings; aBefore: Integer): Boolean;
```

```cpp
bool __fastcall MoveRows(TStrings * aKeys, int aBefore);
```

**Returns:** Boolean

### InsertRow

Adds a row and focuses it. Needs AllowInsert. Registered edition only.

```pascal
function InsertRow: Boolean;
```

```cpp
bool __fastcall InsertRow();
```

**Returns:** Boolean

### DeleteSelectedRows

Deletes the selected rows after OnBeforeDelete and returns how many were deleted. Needs AllowDelete. Registered edition only.

```pascal
function DeleteSelectedRows: Integer;
```

```cpp
int __fastcall DeleteSelectedRows();
```

**Returns:** Integer

### StartEdit

Opens the editor on a cell, or toggles a boolean cell (SGC_GRID_EDIT).

```pascal
function StartEdit(aRow, aCol: Integer): Boolean;
```

```cpp
bool __fastcall StartEdit(int aRow, int aCol);
```

**Returns:** Boolean

### CommitEdit

Converts, validates and writes the editor text; False keeps the editor open (SGC_GRID_EDIT).

```pascal
function CommitEdit: Boolean;
```

```cpp
bool __fastcall CommitEdit();
```

**Returns:** Boolean

### CancelEdit

Closes the editor without writing (SGC_GRID_EDIT).

```pascal
procedure CancelEdit;
```

```cpp
void __fastcall CancelEdit();
```

### ValidationError

The validation message of a cell: the failed rule of its last write (commit or paste), else, with ShowValidationErrors, the first rule its current value breaks; empty when there is none (SGC_GRID_EDIT).

```pascal
function ValidationError(aRow, aCol: Integer): string;
```

```cpp
UnicodeString __fastcall ValidationError(int aRow, int aCol);
```

**Returns:** string

### ClearValidationErrors

Forgets the failed writes, so their error markers go away (SGC_GRID_EDIT).

```pascal
procedure ClearValidationErrors;
```

```cpp
void __fastcall ClearValidationErrors();
```

### CreatePrintSource

Returns a new page source (TsgcGridPrintSource) with the current content of the grid, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it.

```pascal
function CreatePrintSource: TsgcUIPageSource;
```

```cpp
TsgcUIPageSource * __fastcall CreatePrintSource();
```

**Returns:** TsgcUIPageSource

### Print

Prints the grid. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing.

```pascal
procedure Print(aShowDialog: Boolean = True);
```

```cpp
void __fastcall Print(bool aShowDialog = True);
```

### ShowPrintPreview

Shows the modal print preview of the grid and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview.

```pascal
function ShowPrintPreview: Boolean;
```

```cpp
bool __fastcall ShowPrintPreview();
```

**Returns:** Boolean

### ExportToPDF

Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export.

```pascal
procedure ExportToPDF(const aFileName: string);
procedure ExportToPDF(aStream: TStream);
```

```cpp
void __fastcall ExportToPDF(const UnicodeString aFileName);
void __fastcall ExportToPDF(TStream * aStream);
```

