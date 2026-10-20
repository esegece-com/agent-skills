# TsgcMapCalculateRouteEvent

kind: event handler type
unit: sgcMaps_RouteCalculator

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aWaypoints: array of TsgcMapCoord; aRoute: TsgcMapRoute; var aHandled: Boolean) of object
```

