# TsgcGridSQLPageEvent

kind: event handler type
unit: sgcGrid_Server_SQL

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aSQL: string; aFirst, aCount: Integer; var aPageSQL: string) of object
```

