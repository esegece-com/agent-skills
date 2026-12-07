# TsgcGaugeBeforeWriteBackEvent

kind: event handler type
unit: sgcGauges_DB

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aField: TField; var aValue: Double; var aAllow: Boolean) of object
```

