# TsgcGridSQLBindParamsEvent

kind: event handler type
unit: sgcGrid_Server_SQL

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aDataSet: TDataSet; aParams: TsgcGridSQLParams; var aHandled: Boolean) of object
```

