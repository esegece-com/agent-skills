# TsgcMapLocationChangedEvent

kind: event handler type
unit: sgcMaps_Location

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aLatitude, aLongitude, aAccuracy, aHeading, aSpeed: Double) of object
```

