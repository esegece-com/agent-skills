# TsgcMapRoute

kind: class
unit: sgcMaps_Directions

## Properties

| Delphi | Type |
| --- | --- |
| `Points[Index: Integer]: TsgcMapCoord (read-only)` | [TsgcMapCoord](./TsgcMapCoord.md) |
| `Legs[Index: Integer]: TsgcMapRouteLeg (read-only)` | [TsgcMapRouteLeg](./TsgcMapRouteLeg.md) |
| `Distance: Double` | `Double` |
| `Duration: Double` | `Double` |
| `Summary: string` | `string` |
| `BoundsNorth: Double` | `Double` |
| `BoundsSouth: Double` | `Double` |
| `BoundsEast: Double` | `Double` |
| `BoundsWest: Double` | `Double` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure Clear;
procedure AddPoint(aLat, aLon: Double);
procedure ClearPoints;
function PointCount: Integer;
function GetPoints: TsgcMapCoordArray;
function AddLeg: TsgcMapRouteLeg;
function LegCount: Integer;
procedure CalcBounds;
```

