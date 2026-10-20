# TsgcPivotCellStyleEvent

kind: event handler type
unit: sgcPivotGrid_Render

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aRowItem, aDataCol: Integer; var aBack, aFore: TsgcUIColor; var aBold: Boolean) of object
```

