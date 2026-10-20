# TsgcMapHeatmap

kind: class
unit: sgcMaps_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `Points[aIndex: Integer]: TsgcMapHeatmapPoint (read-only)` | [TsgcMapHeatmapPoint](./TsgcMapHeatmapPoint.md) |
| `Radius: Integer` | `Integer` |
| `Opacity: Double` | `Double` |
| `MaxIntensity: Double` | `Double` |
| `Gradient: TsgcMapHeatmapGradient` | [TsgcMapHeatmapGradient](./TsgcMapHeatmapGradient.md) |
| `Visible: Boolean` | `Boolean` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure AddPoint(aLat, aLon: Double; aWeight: Double = 1.0);
procedure Clear;
function Count: Integer;
```

