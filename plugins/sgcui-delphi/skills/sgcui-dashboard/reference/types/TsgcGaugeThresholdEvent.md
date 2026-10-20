# TsgcGaugeThresholdEvent

kind: event handler type
unit: sgcGauges_Model

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aThreshold: TsgcGaugeThreshold; aValue: Double; aRising: Boolean) of object
```

