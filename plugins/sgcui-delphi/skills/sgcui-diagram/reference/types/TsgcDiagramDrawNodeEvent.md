# TsgcDiagramDrawNodeEvent

kind: event handler type
unit: sgcDiagram_Render

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aCanvas: TsgcUICanvas; aNode: TsgcDiagramNode; const aRect: TsgcDiagramRect; const aZoom, aScale: Double; var aDefault: Boolean) of object
```

