# TsgcGridBeforeFillEvent

kind: event handler type
unit: sgcGrid_Selection

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aSource, aTarget: TsgcGridCellRange; var aAllow: Boolean) of object
```

