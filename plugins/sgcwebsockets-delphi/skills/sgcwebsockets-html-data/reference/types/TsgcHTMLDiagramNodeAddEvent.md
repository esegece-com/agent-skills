# TsgcHTMLDiagramNodeAddEvent

kind: event handler type
unit: sgcHTML_Component_Diagram

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aLabel: string; aX, aY: Integer; var aNodeID: string; var aAccept: Boolean; var aResponse: string) of object
```

