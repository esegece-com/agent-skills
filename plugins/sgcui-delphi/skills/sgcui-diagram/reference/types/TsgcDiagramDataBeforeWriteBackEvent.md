# TsgcDiagramDataBeforeWriteBackEvent

kind: event handler type
unit: sgcDiagram_Data

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aTable: TsgcDiagramDataTable; const aId: string; aKind: TsgcDiagramDataWriteKind; var aAllow: Boolean) of object
```

