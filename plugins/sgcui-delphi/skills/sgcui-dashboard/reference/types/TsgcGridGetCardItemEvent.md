# TsgcGridGetCardItemEvent

kind: event handler type
unit: sgcGrid_Render

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aData: TsgcGridData; aRow: Integer; aItem: TsgcGridCardItem; var aDraw: TsgcGridCardItemDraw) of object
```

