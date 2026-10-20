# TsgcMapPolygonHoles

kind: class
unit: sgcMaps_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `Points[aHole, aIndex: Integer]: TsgcMapCoord (read-only)` | `TsgcMapCoord` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function Count: Integer;
function AddHole: Integer;
procedure AddPoint(aHole: Integer; aLat, aLon: Double);
function PointCount(aHole: Integer): Integer;
procedure Clear;
```

