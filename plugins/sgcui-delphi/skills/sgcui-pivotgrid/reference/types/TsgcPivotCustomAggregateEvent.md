# TsgcPivotCustomAggregateEvent

kind: event handler type
unit: sgcPivotGrid_Engine

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aField: TsgcPivotField; const aRowMembers, aColumnMembers: TsgcPivotStrings; const aValues: TsgcPivotDoubles; var aValue: Double) of object
```

