# TsgcStatusBarModel

kind: class
unit: sgcToolbar_Model

## Properties

| Delphi | Type |
| --- | --- |
| `GripRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `Owner: TPersistent` | `TPersistent` |
| `Panels: TsgcStatusBarPanels` | [TsgcStatusBarPanels](./TsgcStatusBarPanels.md) |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `SizeGrip: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure BeginUpdate;
procedure EndUpdate;
procedure Lock;
procedure Unlock;
function GetAccent: TsgcUIColor;
function GetIndicatorColor(aState: TsgcStatusIndicatorState): TsgcUIColor;
procedure SetPanelText(aIndex: Integer; const aText: string);
procedure SetProgress(aIndex: Integer; aValue: Integer);
procedure SetIndicator(aIndex: Integer; aState: TsgcStatusIndicatorState);
procedure SetPanelVisible(aIndex: Integer; aValue: Boolean);
procedure Layout(aWidth, aHeight: Integer; aScale: Double; aMeasure: TsgcToolbarMeasureEvent);
procedure Layout(aWidth, aHeight: Integer; aScale: Double; aCanvas: TsgcUICanvas);
function HitTest(aX, aY: Double): Integer;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

