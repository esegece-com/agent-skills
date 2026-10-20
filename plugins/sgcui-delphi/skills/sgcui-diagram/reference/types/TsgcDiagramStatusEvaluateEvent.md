# TsgcDiagramStatusEvaluateEvent

kind: event handler type
unit: sgcDiagram_Status

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aItem: TsgcDiagramItem; const aKey: string; var aEffects: TsgcDiagramStatusEffects) of object
```

