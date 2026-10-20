# TsgcMapPolygon

kind: class
unit: sgcMaps_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `FillColor: TColor` | `TColor` |
| `StrokeColor: TColor` | `TColor` |
| `StrokeWidth: Integer` | `Integer` |
| `FillOpacity: Double` | `Double` |
| `Visible: Boolean` | `Boolean` |
| `Editable: Boolean` | `Boolean` |
| `Tag: Integer` | `Integer` |
| `Holes: TsgcMapPolygonHoles` | [TsgcMapPolygonHoles](./TsgcMapPolygonHoles.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure AddPoint(aLat, aLon: Double);
procedure ClearPoints;
function PointCount: Integer;
function GetPoint(aIndex: Integer): TsgcMapCoord;
```

