# TsgcDiagramConnectingEvent

kind: event handler type
unit: sgcDiagram_Controller

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aSource: TsgcDiagramNode; const aSourcePort: string; aTarget: TsgcDiagramNode; const aTargetPort: string; var aAccept: Boolean) of object
```

