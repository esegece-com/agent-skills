---
name: sgcui-pivotgrid
description: Use for the eSeGeCe sgcPivotGrid components in Delphi or C++Builder: pivot grid, pivot field list, dataset and table pivot sources, the pivot chart table, and AI assisted pivot queries.
compatibility: Requires Delphi 7 to Delphi 13 (FireMonkey from Delphi XE6), or C++Builder 2007 to 13. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI
---

# sgcPivotGrid

sgcPivotGrid summarises rows into a cross tab: fields on the rows, the columns
and the filters, aggregated values in the cells. The grid owns its engine,
`Pivot`, a `TsgcPivotEngine` that also works without any UI, so the same
layout drives the VCL grid, the FireMonkey grid and headless exports.

## When to use this skill

- Summarise sales, orders or log rows by two or more dimensions
- Let the user drag fields between rows, columns, filters and values
- Pivot a `TDataSet` and follow its posts and deletes
- Group dates by year, quarter or month
- Show Top N members, percentages of a total, or calculated fields
- Export the pivot to CSV, JSON, HTML, XLSX, PNG, SVG or PDF
- Turn a plain language question into a pivot layout with an AI provider

For a flat editable table load `sgcui-grid`. For a chart of the pivot result
load `sgcui-charts` (the pivot chart link is described here). A pivot inside
a dashboard tile is covered by `sgcui-dashboard`.

## Install and uses clause

The components are on the SGC PivotGrid palette page. The usual units:

```pascal
uses
  sgcPivotGrid_Types, sgcPivotGrid_Engine, sgcPivotGrid_VCL,
  sgcPivotGrid_FieldList_VCL;
```

`sgcPivotGrid_Types` gives you the enumerations: areas (`pvaRow`,
`pvaColumn`, `pvaFilter`, `pvaData`), column types (`pvtText`, `pvtFloat`,
`pvtDateTime`), aggregations (`pvfSum`, `pvfCount`, ...) and date grouping
(`pvdYear`, `pvdQuarter`, ...). Add `sgcPivotGrid_Source_DataSet` for a
dataset, `sgcPivotGrid_Fields` when you keep a `TsgcPivotField` in a variable,
and `sgcPivotGrid_FMX` / `sgcPivotGrid_FieldList_FMX` for FireMonkey.

## Before you start, ask the developer

If your host offers a structured question tool, for example Claude Code's
`AskUserQuestion`, use it. Otherwise ask in chat before writing code:

1. **Where are the rows?** A `TDataSet` (use `TsgcPivotSource_DataSet`), a
   sgcGrid or any `IsgcUITable` (use `TsgcPivotSource_Table`), or rows
   appended in code.
2. **How many rows?** Up to a few hundred thousand load fine inside
   `BeginLoad`/`EndLoad`. Millions may need `AsyncCalculation` (Registered).
3. **Registered or Community?** Calculated fields, show values as, Top N,
   layout persistence, async calculation, XLSX export and the pivot chart are
   Registered only.
4. **Fixed layout or user editable?** A user editable layout needs a field
   list next to the grid.
5. **Which exports?** PDF export needs the sgcPDF export unit linked.

## Components in this skill

| Component | Use it for |
| --- | --- |
| `TsgcVCLPivotGrid` / `TsgcFMXPivotGrid` | The pivot grid, with its engine in `Pivot` |
| `TsgcVCLPivotFieldList` / `TsgcFMXPivotFieldList` | Drag and drop field list bound to a grid |
| `TsgcPivotSource_DataSet` | Loads a `TDataSet` into a grid or engine, with live updates |
| `TsgcPivotSource_Table` | Loads any `IsgcUITable`, for example a sgcGrid grid |
| `TsgcPivotChartTable` | Feeds a sgcCharts chart from the pivot (Registered) |
| `TsgcPivotGridAI` | Question to pivot layout through any AI provider |
| `TsgcPivotGridAIQuery` | The same through a `TsgcAIChat` of sgcWebSockets |

## Quickstart, rows in code

```pascal
uses
  SysUtils, Controls, Forms,
  sgcPivotGrid_Types, sgcPivotGrid_Engine, sgcPivotGrid_VCL,
  sgcPivotGrid_FieldList_VCL;

procedure CreatePivot(aForm: TForm);
var
  oGrid: TsgcVCLPivotGrid;
  oList: TsgcVCLPivotFieldList;
begin
  // the field list on the right, the grid fills the rest
  oList := TsgcVCLPivotFieldList.Create(aForm);
  oList.Parent := aForm;
  oList.Align := alRight;
  oList.Width := 260;
  oGrid := TsgcVCLPivotGrid.Create(aForm);
  oGrid.Parent := aForm;
  oGrid.Align := alClient;
  oList.PivotGrid := oGrid;

  // the source rows: one recalculation at EndLoad
  oGrid.Pivot.BeginLoad;
  try
    oGrid.Pivot.DefineColumn('Region', pvtText);
    oGrid.Pivot.DefineColumn('Product', pvtText);
    oGrid.Pivot.DefineColumn('Date', pvtDateTime);
    oGrid.Pivot.DefineColumn('Sales', pvtFloat);
    oGrid.Pivot.AppendRow(['North', 'Bikes', EncodeDate(2025, 1, 14), 1200.0]);
    oGrid.Pivot.AppendRow(['North', 'Helmets', EncodeDate(2025, 2, 3), 310.5]);
    oGrid.Pivot.AppendRow(['South', 'Bikes', EncodeDate(2025, 4, 22), 980.0]);
  finally
    oGrid.Pivot.EndLoad;
  end;

  // the layout: one recalculation at EndUpdate
  oGrid.Pivot.BeginUpdate;
  try
    oGrid.Pivot.AddField('Region', pvaRow);
    oGrid.Pivot.AddField('Product', pvaRow);
    oGrid.Pivot.AddField('Date', pvaColumn, pvdYear);
    oGrid.Pivot.AddDataField('Sales', pvfSum).DisplayFormat := '#,##0.00';
  finally
    oGrid.Pivot.EndUpdate;
  end;
end;
```

On FireMonkey use `TsgcFMXPivotGrid` and `TsgcFMXPivotFieldList` from
`sgcPivotGrid_FMX` and `sgcPivotGrid_FieldList_FMX`, with
`Align := TAlignLayout.Client`. The `Pivot` code is identical.

## Binding a dataset

The layout names dataset fields by `FieldName`, so it can be defined before
the data arrives:

```pascal
uses
  SysUtils, Classes, Controls, Forms, DB,
  sgcPivotGrid_Types, sgcPivotGrid_VCL, sgcPivotGrid_Source_DataSet;

procedure BindDataSet(aForm: TForm; aDataSet: TDataSet);
var
  oGrid: TsgcVCLPivotGrid;
  oSource: TsgcPivotSource_DataSet;
begin
  oGrid := TsgcVCLPivotGrid.Create(aForm);
  oGrid.Parent := aForm;
  oGrid.Align := alClient;

  // the layout names dataset fields, so it can come before the data
  oGrid.Pivot.BeginUpdate;
  try
    oGrid.Pivot.AddField('Country', pvaRow);
    oGrid.Pivot.AddField('OrderDate', pvaColumn, pvdYear);
    oGrid.Pivot.AddField('OrderDate', pvaColumn, pvdQuarter);
    oGrid.Pivot.AddDataField('Amount', pvfSum);
    oGrid.Pivot.AddDataField('OrderNo', pvfCount);
  finally
    oGrid.Pivot.EndUpdate;
  end;

  // copies the dataset into the engine and reloads on post or delete
  oSource := TsgcPivotSource_DataSet.Create(aForm);
  oSource.Columns.CommaText := 'Country,OrderDate,Amount,OrderNo';
  oSource.DataSet := aDataSet;
  oSource.PivotGrid := oGrid;
  oSource.LiveUpdates := True;
  oSource.Active := True;
end;
```

Exports are methods of the grid: `aGrid.SaveToCSV('pivot.csv');`,
`aGrid.SaveToHTML('pivot.html');`, `aGrid.SaveToPNG('pivot.png');` and, in the
Registered edition, `aGrid.SaveToXLSX('pivot.xlsx', 'Sales');`. Set
`aGrid.Pivot.EmptyText := '-';` to show a dash in empty cells. Top N is a
property of the field: `aGrid.Pivot.AddField('Country', pvaRow).TopN := 5;`
(Registered).

## Things that catch people out

- `AppendRow` or `DefineColumn` outside a `BeginLoad`/`EndLoad` bracket
  recalculates after every call. Always load inside the bracket.
- A column without `DefineColumn` takes its type from the first value. A
  first value that is a string makes a text column: dates stop grouping and
  numbers sort as text.
- A row, column or filter field whose name matches no source column is
  silently ignored. Names are compared ignoring case.
- `EsgcPivotError` about too many cells means the layout exceeded
  `MaxCells`. Group the dates, move a field to the filters or use Top N.
- In the Community build `CalculatedFields`, `ShowAs`, `TopN`,
  `SaveLayoutToString` and `SaveToXLSX` do not exist. The define
  `SGC_PIVOTGRID_ADVANCED` comes from `sgcVer.inc`, so a unit of yours that
  tests it with `{$IFDEF}` must include `{$I sgcVer.inc}`.
- `LiveUpdates` reloads on post, append, delete, refresh, `First` and `Last`.
  `Next`, `Prior` and `MoveBy` do not reload, and an edit reloads only after
  `Post`.
- Totals are computed from the source rows. An average total is the average
  of the rows, not of the cells.
- Another thread may read `Result` only between `Lock` and `Unlock` of the
  engine.
- C++Builder: the headers drop default arguments, so write
  `new TsgcPivotEngine(NULL)`.
- `TsgcFMXPivotGrid` and `TsgcFMXPivotFieldList` need Delphi XE6 or later.

## Routing

- **Find a component**: `reference/components-index.md` lists every component and its `unit`, grouped by module.
- **Uses clause**: add the component's `unit:` value (shown on its API page) to your `uses` clause. Nothing compiles without it.
- **API detail**: `reference/api/<Component>.md` has the Properties, Events and Methods, each in both Delphi and C++Builder form. Where the help documents a component, the page also opens with an `Overview` section (what it is and how to set it up) and ends with `Method details` (parameters, return value, remarks and examples for each documented method).
- **Option / enum / event types**: property and event types link to `reference/types/<TypeName>.md`, which documents the sub-properties of option classes, the values of enums, and the parameter list of event handlers.
- **Examples**: `examples/index.md` is the full demo catalog; `examples/<Component>.md` is a focused, real usage snippet.
- **Concepts**: `concepts/overview.md` (getting started + uses-clause rule).
- **Version history**: `reference/history.md` lists what changed in each sgcUI release.

Only public and published members are documented. Method bodies, private fields and protected members are intentionally not included.

