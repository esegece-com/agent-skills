# TsgcFMXDiagramMinimap - Example

Extracted from `uDiagramFlowApp.pas` in the **Diagram/FMX/00.QuickStart/05.DiagramFlowApp** demo: the interface `uses` clause, the `TsgcFMXDiagramMinimap` instance declarations and the routines that use them.

API reference: [TsgcFMXDiagramMinimap](../reference/api/TsgcFMXDiagramMinimap.md)
Source demo: `Diagram/FMX/00.QuickStart/05.DiagramFlowApp` (file `uDiagramFlowApp.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types, FMX.Graphics,
  FMX.Controls.Presentation, FMX.ListBox, FMX.Layouts, System.SysUtils,
  System.Classes, FMX.Controls, FMX.Forms, FMX.StdCtrls, FMX.Dialogs,
  // sgc
  sgcDiagram_Types, sgcDiagram_Model, sgcDiagram_FMX;

    Minimap: TsgcFMXDiagramMinimap;

```

