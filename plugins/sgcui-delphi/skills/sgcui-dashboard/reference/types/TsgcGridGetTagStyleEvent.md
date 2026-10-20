# TsgcGridGetTagStyleEvent

kind: event handler type
unit: sgcGrid_Render

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aRow, aCol, aIndex: Integer; const aTag: string; var aBack, aFore: TsgcUIColor; var aVisible: Boolean) of object
```

