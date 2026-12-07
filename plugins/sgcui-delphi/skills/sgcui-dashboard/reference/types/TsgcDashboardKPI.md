# TsgcDashboardKPI

kind: class
unit: sgcDashboard_KPI

## Properties

| Delphi | Type |
| --- | --- |
| `ValueCount: Integer (read-only)` | `Integer` |
| `Values[Index: Integer]: Double (read-only)` | `Double` |
| `Title: string` | `string` |
| `Value: string` | `string` |
| `Icon: string` | `string` |
| `Trend: TsgcDashboardKPITrend` | [TsgcDashboardKPITrend](./TsgcDashboardKPITrend.md) |
| `TrendValue: string` | `string` |
| `TrendPolarity: TsgcDashboardKPITrendPolarity` | [TsgcDashboardKPITrendPolarity](./TsgcDashboardKPITrendPolarity.md) |
| `FooterText: string` | `string` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `MaxPoints: Integer` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure AddValue(aValue: Double);
procedure ClearValues;
function GetValueArray: TsgcDashboardKPIValues;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

