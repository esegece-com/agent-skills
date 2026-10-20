# TsgcGridGetLookupItemsEvent

kind: event handler type
unit: sgcGrid_Columns

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aRow, aCol: Integer; const aFilter: string; aItems: TStrings; var aFiltered: Boolean) of object
```

