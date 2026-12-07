# TsgcFMXPivotFieldList - Example

Extracted from `uPivotSalesApp.pas` in the **PivotGrid/FMX/00.QuickStart/05.PivotSalesApp** demo: the interface `uses` clause, the `TsgcFMXPivotFieldList` instance declarations and the routines that use them.

API reference: [TsgcFMXPivotFieldList](../reference/api/TsgcFMXPivotFieldList.md)
Source demo: `PivotGrid/FMX/00.QuickStart/05.PivotSalesApp` (file `uPivotSalesApp.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types, FMX.Graphics,
  FMX.Controls.Presentation, FMX.Layouts, System.SysUtils, System.Classes,
  FMX.Controls, FMX.Forms, FMX.Dialogs, FMX.StdCtrls,
  // sgc
  sgcPivotGrid_Types, sgcPivotGrid_Engine, sgcPivotGrid_FMX,
  sgcPivotGrid_FieldList_FMX;

    FieldList: TsgcFMXPivotFieldList;

```

