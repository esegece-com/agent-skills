# TsgcPivotSQLAssignEvent

kind: event handler type
unit: sgcPivotGrid_Source_SQL

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aDataSet: TDataSet; const aSQL: string; var aHandled: Boolean) of object
```

