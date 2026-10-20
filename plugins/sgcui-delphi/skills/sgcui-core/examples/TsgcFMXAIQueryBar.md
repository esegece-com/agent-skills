# TsgcFMXAIQueryBar - Example

Extracted from `frmMain.pas` in the **Grid/Delphi/FilterAndFindFMX** demo: the interface `uses` clause, the `TsgcFMXAIQueryBar` instance declarations and the routines that use them.

API reference: [TsgcFMXAIQueryBar](../reference/api/TsgcFMXAIQueryBar.md)
Source demo: `Grid/Delphi/FilterAndFindFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.Variants, System.IOUtils, FMX.Types, FMX.Controls, FMX.Forms,
  FMX.Graphics, FMX.StdCtrls, FMX.Objects, FMX.Layouts, FMX.Edit,
  FMX.ListBox, FMX.Controls.Presentation,
  // sgc
  sgcUICore_Font, sgcGrid_Columns, sgcGrid_Data, sgcGrid_Filter,
  sgcGrid_Render, sgcGrid_Popup_FMX, sgcGrid_FMX, sgcUICore_AI_FMX,
  sgcGrid_AI;

    QueryBar: TsgcFMXAIQueryBar;

{ ... truncated, see the full demo at Grid/Delphi/FilterAndFindFMX/frmMain.pas }
```

