# TsgcGridDetailCellFontEvent

kind: event handler type
unit: sgcGrid_Render

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aRow, aDetailRow, aDetailCol: Integer; var aStyles: TsgcGridFontStyles; var aSize: Double) of object
```

