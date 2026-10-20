# TsgcMapTileErrorEvent

kind: event handler type
unit: sgcMaps_VCL

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aLayer: TsgcMapLayer; aZoom, aX, aY: Integer; const aError: string) of object
```

