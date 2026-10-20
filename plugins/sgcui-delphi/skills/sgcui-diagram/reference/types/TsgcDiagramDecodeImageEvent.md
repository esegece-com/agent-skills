# TsgcDiagramDecodeImageEvent

kind: event handler type
unit: sgcDiagram_Model

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aKey: string; aStream: TStream; var aImage: TsgcUIImage; var aHandled: Boolean) of object
```

