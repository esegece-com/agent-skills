# TsgcGridGetCellImageEvent

kind: event handler type
unit: sgcGrid_Render

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aRow, aCol: Integer; const aValue: Variant; var aImage: TsgcUIImage) of object
```

