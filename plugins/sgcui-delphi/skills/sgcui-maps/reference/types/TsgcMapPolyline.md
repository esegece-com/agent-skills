# TsgcMapPolyline

kind: class
unit: sgcMaps_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `Color: TColor` | `TColor` |
| `Width: Integer` | `Integer` |
| `Opacity: Double` | `Double` |
| `Visible: Boolean` | `Boolean` |
| `Dashed: Boolean` | `Boolean` |
| `Editable: Boolean` | `Boolean` |
| `Geodesic: Boolean` | `Boolean` |
| `Tag: Integer` | `Integer` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure AddPoint(aLat, aLon: Double);
procedure ClearPoints;
function PointCount: Integer;
function GetPoint(aIndex: Integer): TsgcMapCoord;
```

