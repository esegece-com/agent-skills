# TsgcFMXPivotGrid - Example

Extracted from `uHelloPivot.pas` in the **PivotGrid/FMX/00.QuickStart/01.HelloPivot** demo: the interface `uses` clause, the `TsgcFMXPivotGrid` instance declarations and the routines that use them.

API reference: [TsgcFMXPivotGrid](../reference/api/TsgcFMXPivotGrid.md)
Source demo: `PivotGrid/FMX/00.QuickStart/01.HelloPivot` (file `uHelloPivot.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Variants, FMX.Types,
  FMX.Graphics, FMX.Dialogs, FMX.StdCtrls, FMX.Controls.Presentation,
  System.Classes, FMX.Controls, FMX.Forms,
  // sgc
  sgcPivotGrid_Types, sgcPivotGrid_Engine, sgcPivotGrid_FMX;

    Grid: TsgcFMXPivotGrid;

procedure TfrmHelloPivot.FormCreate(Sender: TObject);
begin
  { BeginLoad and EndLoad bracket the load, so the pivot is calculated once,
    at EndLoad, and not after every record. }
  Grid.Pivot.BeginLoad;
  try
    { First the columns of the source data: a name and a type. The names
      are the ones used by FieldName in Grid.Pivot.Fields. }
    Grid.Pivot.DefineColumn('Region', pvtText);
    Grid.Pivot.DefineColumn('Product', pvtText);
    Grid.Pivot.DefineColumn('Sales', pvtFloat);

    { Then one AppendRow per record, the values in the order of the
      columns above. }
    Grid.Pivot.AppendRow(['North', 'Laptop', 1200]);
    Grid.Pivot.AppendRow(['North', 'Monitor', 320]);
    Grid.Pivot.AppendRow(['North', 'Laptop', 1150]);
    Grid.Pivot.AppendRow(['North', 'Keyboard', 45]);
    Grid.Pivot.AppendRow(['South', 'Laptop', 1300]);
    Grid.Pivot.AppendRow(['South', 'Keyboard', 90]);
    Grid.Pivot.AppendRow(['South', 'Monitor', 640]);
    Grid.Pivot.AppendRow(['East', 'Monitor', 310]);
    Grid.Pivot.AppendRow(['East', 'Laptop', 2400]);
    Grid.Pivot.AppendRow(['East', 'Keyboard', 50]);
    Grid.Pivot.AppendRow(['West', 'Laptop', 1250]);
    Grid.Pivot.AppendRow(['West', 'Monitor', 960]);
    Grid.Pivot.AppendRow(['West', 'Keyboard', 135]);
  finally
    Grid.Pivot.EndLoad;
  end;
end;

```

