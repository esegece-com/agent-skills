# TsgcVCLDiagramView - Example

Extracted from `uHelloDiagram.pas` in the **Diagram/Delphi/00.QuickStart/01.HelloDiagram** demo: the interface `uses` clause, the `TsgcVCLDiagramView` instance declarations and the routines that use them.

API reference: [TsgcVCLDiagramView](../reference/api/TsgcVCLDiagramView.md)
Source demo: `Diagram/Delphi/00.QuickStart/01.HelloDiagram` (file `uHelloDiagram.pas`)

```pascal
uses
  SysUtils, Classes, Controls, Forms,
  // sgc
  sgcDiagram_Types, sgcDiagram_Model, sgcDiagram_VCL;

    View: TsgcVCLDiagramView;

procedure TfrmHelloDiagram.FormCreate(Sender: TObject);
var
  oIdea, oBuild, oShip: TsgcDiagramNode;
begin
  // three rounded boxes on one row, 200 units apart
  oIdea := View.Diagram.AddNode(dgsRoundRect, 60, 140, 140, 60, 'Idea');
  oBuild := View.Diagram.AddNode(dgsRoundRect, 260, 140, 140, 60, 'Build');
  oShip := View.Diagram.AddNode(dgsRoundRect, 460, 140, 140, 60, 'Ship');

  // and two connectors: Idea to Build, Build to Ship
  View.Diagram.AddConnector(oIdea, oBuild);
  View.Diagram.AddConnector(oBuild, oShip);
end;

```

