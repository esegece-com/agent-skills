# TsgcDiagramDataBinding - Example

Extracted from `frmMain.pas` in the **Diagram/Delphi/OrgChart** demo: the interface `uses` clause, the `TsgcDiagramDataBinding` instance declarations and the routines that use them.

API reference: [TsgcDiagramDataBinding](../reference/api/TsgcDiagramDataBinding.md)
Source demo: `Diagram/Delphi/OrgChart` (file `frmMain.pas`)

```pascal
uses
  Types, Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms,
  StdCtrls, ExtCtrls, Dialogs, Variants, DB, DBClient, Grids, DBGrids, DBCtrls,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcUICore_Canvas, sgcDiagram_Types, sgcDiagram_Model, sgcDiagram_Data,
  sgcDiagram_VCL;

    bndStaff: TsgcDiagramDataBinding;

{ ... truncated, see the full demo at Diagram/Delphi/OrgChart/frmMain.pas }
```

