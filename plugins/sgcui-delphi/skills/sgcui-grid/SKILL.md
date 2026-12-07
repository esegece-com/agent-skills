---
name: sgcui-grid
description: Use for the eSeGeCe sgcGrid data grid in Delphi or C++Builder: TsgcVCLGrid, dataset and in-memory data stores, server side providers, AI assisted queries, and live feed sources over WebSocket, MQTT and SSE.
compatibility: Requires Delphi 7 to Delphi 13 (FireMonkey from Delphi XE6), or C++Builder 2007 to 13. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI
---

# sgcGrid

sgcGrid is a data grid built for rows that change all the time. Every row has
a key, writers update a row by key and field name from any thread, changed
cells flash, and bursts of updates are coalesced into timed repaints. The
same grid also does the classic jobs: a `TDataSet` view, grouping,
summaries, filters, in-place editing, Excel export and printing.

## When to use this skill

- Show a list or a table in a VCL or FireMonkey form with `TsgcVCLGrid` or
  `TsgcFMXGrid`
- Keep a grid current from a feed or a worker thread (prices, telemetry, logs)
- Replace a `TDBGrid`: bind a `TDataSet` with `TsgcGridSource_DataSet`
- Page a table too large to load with server mode
- Group, sort, filter, summarize, freeze columns, show tree or detail rows
- Edit cells in place and write the changes back to a dataset
- Export to XLSX, CSV, JSON, PNG, SVG or PDF, and print

For the input controls used as cell editors (date, spin, colour, token) load
`sgcui-editors`. For a chart of the grid data load `sgcui-charts`. For the
theme, print and PDF functions shared by all products load `sgcui-core`.

## Install and uses clause

The grid is on the sgcGrid palette page. In code you need the control unit
plus the model units for the column and data types:

```pascal
uses
  sgcGrid_Columns, sgcGrid_Data, sgcGrid_VCL;   // FireMonkey: sgcGrid_FMX
```

`sgcGrid_Source_DataSet` holds the dataset binding. The WebSocket, MQTT and
SSE feed sources are in the `sgcGridWS_*` units of the sgcGridWS bridge and
need sgcWebSockets.

## Before you start, ask the developer

1. **Where do the rows come from?** Code (`Data.AppendRow`, `Data.UpdateRow`),
   a `TDataSet` (`TsgcGridSource_DataSet`), a huge table (server mode with
   `TsgcGridServerProvider_DataSet`), or a live feed (sgcGridWS bridge).
2. **Which field is the row key?** Everything (updates, selection, flash,
   dataset sync) is keyed. Without a stable key the grid reloads instead of
   updating in place.
3. **Must users edit cells?** In-place editing, paste, undo, insert, delete
   and dataset write back are Registered only (`SGC_GRID_EDIT`).
4. **Which edition?** Community also lacks tree rows, master detail, Excel
   export, cell formatting, column formulas, server mode, card view and the
   sgcGridWS bridge.
5. **VCL or FireMonkey?** `TsgcFMXGrid` needs Delphi XE6 or later.

## Components in this skill

| Component | Use it for |
| --- | --- |
| `TsgcVCLGrid` / `TsgcFMXGrid` | The grid control |
| `TsgcGridSource_DataSet` | Fills and synchronises the grid from any `TDataSet` |
| `TsgcGridServerProvider_DataSet` | Server mode: one page at a time, SQL sort, filter and group |
| `TsgcGridServerProvider_Callback` | Server mode with your own page fetch code |
| `TsgcGridDataStore` | A shared data model several grids can show |
| `TsgcGridFeedSource_WebSocket`, `_MQTT`, `_SSE` | Write JSON messages from sgcWebSockets clients into a grid |
| `TsgcGridAI`, `TsgcGridAIQuery` | Plain language sort, filter and highlight |

## Quickstart, rows from code

```pascal
uses
  SysUtils, Classes, Controls, Forms,
  sgcGrid_Columns, sgcGrid_Data, sgcGrid_VCL;

function CreateQuotesGrid(aForm: TForm): TsgcVCLGrid;
begin
  Result := TsgcVCLGrid.Create(aForm);
  Result.Parent := aForm;
  Result.Align := alClient;
  // FieldName, Caption, DataType
  Result.Columns.Add('Symbol', 'Symbol');
  Result.Columns.Add('Price', 'Price', gdtFloat).DisplayFormat := '0.00';
  Result.Columns.Add('Volume', 'Volume', gdtInteger);
  // one row per key, values in column order
  Result.Data.AppendRow('MSFT', ['MSFT', 412.5, 1200]);
  Result.Data.AppendRow('AAPL', ['AAPL', 228.1, 3400]);
  // later, from any thread: only the named fields change, and they flash
  Result.Data.UpdateRow('MSFT', ['Price', 'Volume'], [413.1, 1350]);
end;
```

Events hand you view rows. Read the key and the values through `Data`:

```pascal
uses
  SysUtils, Variants, Classes, Dialogs,
  sgcUICore_Canvas, sgcGrid_Data, sgcGrid_VCL;

type
  TGridHandlers = class(TComponent)
  public
    procedure CellClick(Sender: TObject; aRow, aCol: Integer);
    procedure CellStyle(Sender: TObject; aRow, aCol: Integer;
      var aBack, aFore: TsgcUIColor; var aBold: Boolean);
  end;

procedure TGridHandlers.CellClick(Sender: TObject; aRow, aCol: Integer);
var
  oGrid: TsgcVCLGrid;
begin
  oGrid := Sender as TsgcVCLGrid;
  // aRow moves with sorting and filtering, the key does not
  ShowMessage(oGrid.Data.KeyOf(aRow) + ': ' +
    VarToStr(oGrid.Data.Cells[aRow, aCol]));
end;

procedure TGridHandlers.CellStyle(Sender: TObject; aRow, aCol: Integer;
  var aBack, aFore: TsgcUIColor; var aBold: Boolean);
var
  vPrice: Variant;
begin
  vPrice := TsgcVCLGrid(Sender).Data.Cells[aRow, 1];
  if (aCol = 1) and not VarIsNull(vPrice) and (vPrice > 400) then
  begin
    aFore := $FFCF222E; // ARGB, not a VCL TColor
    aBold := True;
  end;
end;
```

Assign them with `Grid.OnCellClick := oHandlers.CellClick;` and
`Grid.OnGetCellStyle := oHandlers.CellStyle;`.

FireMonkey has the same columns, data and events:

```pascal
uses
  System.Classes, FMX.Forms, FMX.Types,
  sgcUICore_Theme, sgcGrid_Columns, sgcGrid_Data, sgcGrid_FMX;

function CreateQuotesGridFMX(aForm: TForm): TsgcFMXGrid;
begin
  Result := TsgcFMXGrid.Create(aForm);
  Result.Parent := aForm;
  Result.Align := TAlignLayout.Client;
  Result.Theme := utDark;
  Result.Columns.Add('Symbol', 'Symbol');
  Result.Columns.Add('Price', 'Price', gdtFloat).DisplayFormat := '0.00';
  Result.Data.AppendRow('MSFT', ['MSFT', 412.5]);
end;
```

## Live data from a worker thread

`TsgcGridData` is thread safe. Write from the thread directly, without
`Synchronize`; the grid only marks itself dirty and repaints in the main
thread at most `MaxFPS` times per second.

```pascal
uses
  SysUtils, Classes, sgcGrid_Data, sgcGrid_VCL;

type
  TFeedThread = class(TThread)
  private
    FData: TsgcGridData;
  protected
    procedure Execute; override;
  public
    constructor Create(aData: TsgcGridData);
  end;

constructor TFeedThread.Create(aData: TsgcGridData);
begin
  FData := aData;
  inherited Create(False);
end;

procedure TFeedThread.Execute;
const
  CS_SYMBOLS: array [0 .. 2] of string = ('MSFT', 'AAPL', 'GOOG');
begin
  while not Terminated do
  begin
    FData.UpdateRow(CS_SYMBOLS[Random(3)], ['Price'], [100 + Random * 50]);
    Sleep(5);
  end;
end;

procedure LoadSnapshot(aGrid: TsgcVCLGrid);
var
  i: Integer;
begin
  aGrid.MaxFPS := 30;
  // one notification and one repaint for the whole batch
  aGrid.Data.BeginUpdate;
  try
    aGrid.Data.Clear;
    for i := 1 to 1000 do
      aGrid.Data.AppendRow('S' + IntToStr(i), ['S' + IntToStr(i), 100.0, 0]);
  finally
    aGrid.Data.EndUpdate;
  end;
end;
```

Start it with `TFeedThread.Create(Grid.Data)`. For logs, `MaxRows` drops the
oldest rows and `TailMode` keeps the newest in view.

## Binding a dataset

```pascal
{$I sgcVer.inc}
uses
  SysUtils, Classes, DB, DBClient,
  sgcGrid_Source_DataSet, sgcGrid_VCL;

function BindOrders(aGrid: TsgcVCLGrid; aDataSet: TDataSet)
  : TsgcGridSource_DataSet;
begin
  Result := TsgcGridSource_DataSet.Create(aGrid.Owner);
  Result.Grid := aGrid;
  Result.DataSet := aDataSet;
  Result.KeyField := 'ID';      // changed rows update in place and flash
  Result.AutoColumns := True;   // columns from the fields when the grid has none
  Result.LiveUpdates := True;   // follow Post, Delete and Refresh
{$IFDEF SGC_GRID_EDIT}
  // Registered: cell edits are posted back to the dataset
  Result.WriteBack := True;
  aGrid.ReadOnly := False;
{$ENDIF}
  Result.Active := True;
end;
```

Moving from a `TDBGrid`: right click the grid at design time, choose
"Import columns from DB grid...", and the importer copies the columns,
bounds and events and creates the `TsgcGridSource_DataSet`.

## Things that catch people out

- Row indexes in events and in `Data.Cells`, `Data.KeyOf` are view rows. Keep
  the key (`Data.KeyOf(aRow)`, `SelectedKey`), not the index.
- `AppendRow` takes values in column order; `UpdateRow` takes field names.
  `UpdateRow` inserts an unknown key unless `Data.AutoInsert` is False.
- Do not call `Synchronize` or `Queue` to update rows; that only slows the
  feed. Wrap bulk loads in `Data.BeginUpdate` / `Data.EndUpdate`.
- `Theme`, `AccentColor` and the cell style colours are ARGB `TsgcUIColor`
  values. `Theme = utDefault` follows the application theme.
- Editing members (`StartEdit`, `InsertRow`, `Undo`, `PasteFromClipboard`,
  `WriteBack`) do not exist in a Community build. `SaveToXLSX`, tree and
  detail rows need `SGC_GRID_ADVANCED`. Guard them with `{$IFDEF}` if the same
  code must compile in both editions.
- A dataset source loads every record. For large tables use server mode;
  a dataset source does not load into a grid in server mode.
- Cell formulas are switched off over a dataset (`Data.Formulas` False);
  computed columns with `Formula` still work in the Registered edition.
- Printing is `Grid.Print(True)`, `Grid.ShowPrintPreview` and
  `Grid.ExportToPDF(aFileName)`; see `sgcui-core` for page settings and the
  PDF bridge.

## Routing

- **Find a component**: `reference/components-index.md` lists every component and its `unit`, grouped by module.
- **Uses clause**: add the component's `unit:` value (shown on its API page) to your `uses` clause. Nothing compiles without it.
- **API detail**: `reference/api/<Component>.md` has the Properties, Events and Methods, each in both Delphi and C++Builder form. Where the help documents a component, the page also opens with an `Overview` section (what it is and how to set it up) and ends with `Method details` (parameters, return value, remarks and examples for each documented method).
- **Option / enum / event types**: property and event types link to `reference/types/<TypeName>.md`, which documents the sub-properties of option classes, the values of enums, and the parameter list of event handlers.
- **Examples**: `examples/index.md` is the full demo catalog; `examples/<Component>.md` is a focused, real usage snippet.
- **Concepts**: `concepts/overview.md` (getting started + uses-clause rule).
- **Version history**: `reference/history.md` lists what changed in each sgcUI release.

Only public and published members are documented. Method bodies, private fields and protected members are intentionally not included.

