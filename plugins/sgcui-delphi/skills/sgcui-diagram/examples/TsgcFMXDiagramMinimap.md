# TsgcFMXDiagramMinimap - Example

Extracted from `frmMain.pas` in the **Diagram/Delphi/DiagramStudioFMX** demo: the interface `uses` clause, the `TsgcFMXDiagramMinimap` instance declarations and the routines that use them.

API reference: [TsgcFMXDiagramMinimap](../reference/api/TsgcFMXDiagramMinimap.md)
Source demo: `Diagram/Delphi/DiagramStudioFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.IOUtils, FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics,
  FMX.StdCtrls, FMX.Objects, FMX.Layouts, FMX.ListBox, FMX.Dialogs, FMX.Edit,
  FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcUICore_FMX, sgcDiagram_Types, sgcDiagram_Model,
  sgcDiagram_Palette, sgcDiagram_Layout, sgcDiagram_Stencil,
  sgcDiagram_Import, sgcDiagram_MindMap, sgcDiagram_Status, sgcDiagram_FMX;

    mmDiagram: TsgcFMXDiagramMinimap;

procedure TFormMain.chkMinimapChange(Sender: TObject);
begin
  mmDiagram.Visible := chkMinimap.IsChecked;
end;

{ ... truncated, see the full demo at Diagram/Delphi/DiagramStudioFMX/frmMain.pas }
```

