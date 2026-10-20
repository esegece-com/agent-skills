# TsgcChartBeforeAppendOHLCEvent

kind: event handler type
unit: sgcCharts_DataSource

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; var aX, aOpen, aHigh, aLow, aClose, aVolume: Double; var aAccept: Boolean) of object
```

