# TsgcGridServerSummariesEvent

kind: event handler type
unit: sgcGrid_Server

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aQuery: TsgcGridServerQuery; const aCols: array of Integer; const aTypes: array of TsgcGridSummaryType; var aValues: array of Variant) of object
```

