# TsgcGridGetDetailDataEvent

kind: event handler type
unit: sgcGrid_Detail

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aRow: Integer; const aMasterKey: string; aData: TsgcGridData; var aHandled: Boolean) of object
```

