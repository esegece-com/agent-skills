# TsgcGridBeforePasteEvent

kind: event handler type
unit: sgcGrid_Selection

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aRange: TsgcGridCellRange; var aText: string; var aAllow: Boolean) of object
```

