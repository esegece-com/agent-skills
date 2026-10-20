# TsgcGridCustomDrawCellEvent

kind: event handler type
unit: sgcGrid_Render

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aCanvas: TsgcUICanvas; aRow, aCol, aLeft, aTop, aRight, aBottom: Integer; aState: TsgcGridCellDrawStates; var aDefaultDraw: Boolean) of object
```

