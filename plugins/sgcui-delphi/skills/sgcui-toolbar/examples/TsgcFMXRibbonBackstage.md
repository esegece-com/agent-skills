# TsgcFMXRibbonBackstage - Example

Extracted from `RibbonSuite_Main.pas` in the **Suite/FMX/RibbonSuite** demo: the interface `uses` clause, the `TsgcFMXRibbonBackstage` instance declarations and the routines that use them.

API reference: [TsgcFMXRibbonBackstage](../reference/api/TsgcFMXRibbonBackstage.md)
Source demo: `Suite/FMX/RibbonSuite` (file `RibbonSuite_Main.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types,
  FMX.Controls.Presentation, FMX.Layouts, System.SysUtils, System.Classes,
  FMX.Graphics, FMX.Controls, FMX.Forms, FMX.Dialogs, FMX.Menus,
  FMX.StdCtrls, FMX.ImgList, FMX.MultiResBitmap, System.Math, Data.DB,
  System.ImageList,
  FireDAC.Stan.Intf, FireDAC.Stan.Option, FireDAC.Stan.Param,
  FireDAC.Stan.Error, FireDAC.DatS, FireDAC.Phys.Intf, FireDAC.DApt.Intf,
  FireDAC.Comp.DataSet, FireDAC.Comp.Client, ERP_Data,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcUICore_Table, sgcUICore_Print,
  sgcToolbar_Model, sgcToolbar_FMX, sgcToolbar_Ribbon_Model,
  sgcToolbar_Ribbon_Controller, sgcToolbar_Ribbon_FMX, sgcGrid_Columns,
  sgcGrid_Data, sgcGrid_FMX, sgcGrid_Source_DataSet, sgcPivotGrid_Types,
  sgcPivotGrid_Fields, sgcPivotGrid_Engine, sgcPivotGrid_Source_DataSet,
  sgcPivotGrid_FMX, sgcCharts_Types, sgcCharts_Chart, sgcCharts_FMX,
  sgcCharts_TableLink, sgcDashboard_KPI, sgcDashboard_KPI_FMX,
  sgcDashboard_FMX, sgcPlanner_Data, sgcPlanner_Scheduler,
  sgcPlanner_Scheduler_FMX, sgcUICore_Lang, sgcToolbar_Strings;

    bksMain: TsgcFMXRibbonBackstage;

{ ... truncated, see the full demo at Suite/FMX/RibbonSuite/RibbonSuite_Main.pas }
```

