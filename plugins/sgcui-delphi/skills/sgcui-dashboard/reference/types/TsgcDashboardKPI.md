# TsgcDashboardKPI

kind: class
unit: sgcDashboard_KPI

## Overview

**Unit:** sgcDashboard_KPI

**TsgcDashboardKPI** is the framework neutral model and renderer of a KPI card: a title, a big value, an optional icon, a trend arrow with its text, a footer text and a sparkline of the last MaxPoints values. **Render** paints the card on any sgcUICore canvas, so the same code draws TsgcVCLKPICard, TsgcFMXKPICard and the headless PNG and SVG images. It builds on every platform, Linux64 included.

AddValue and ClearValues may be called from any thread, the values are guarded by a lock, and OnChange is then called from that thread. Every other property is meant to be set from the main thread.

### Example

```pascal
uses
  SysUtils,
  sgcUICore_Theme, sgcDashboard_KPI;

procedure SaveKPIImages;
var
  oKPI: TsgcDashboardKPI;
begin
  oKPI := TsgcDashboardKPI.Create;
  try
    oKPI.Title := 'Orders';
    oKPI.Value := '842';
    oKPI.Icon := '#';
    oKPI.Trend := ktUp;
    oKPI.TrendValue := '+12';
    oKPI.FooterText := 'today';
    oKPI.Theme := utDark;
    oKPI.AddValue(790);
    oKPI.AddValue(815);
    oKPI.AddValue(842);
    // 320 x 160 logical pixels, a 640 x 320 image at scale 2
    oKPI.SaveToPNG('orders.png', 320, 160, 2);
    oKPI.SaveToSVG('orders.svg', 320, 160);
  finally
    oKPI.Free;
  end;
end;
```

### Example: a lower is better KPI

For a "Failed tests" card a falling value is good news, so the down arrow must be green. The arrow still points down, only the colour changes.

```pascal
uses
  SysUtils,
  sgcDashboard_KPI;

procedure SaveFailedTestsImage;
var
  oKPI: TsgcDashboardKPI;
begin
  oKPI := TsgcDashboardKPI.Create;
  try
    oKPI.Title := 'Failed tests';
    oKPI.Value := '3';
    oKPI.Trend := ktDown;
    oKPI.TrendValue := '-5';
    // fewer failures is good news: the down arrow is painted green
    oKPI.TrendPolarity := ktpLowerIsBetter;
    oKPI.SaveToPNG('failed_tests.png', 320, 160);
  finally
    oKPI.Free;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `ValueCount: Integer (read-only)` | `Integer` | Number of sparkline values. |
| `Values[Index: Integer]: Double (read-only)` | `Double` | One sparkline value, oldest first. |
| `Title: string` | `string` | Caption at the top of the card. |
| `Value: string` | `string` | The big figure of the card, already formatted. |
| `Icon: string` | `string` | A short text glyph drawn in an accent circle, for example '$' or '%'. Empty draws no icon. |
| `Trend: TsgcDashboardKPITrend` | [TsgcDashboardKPITrend](./TsgcDashboardKPITrend.md) | ktNone (default), ktUp, ktDown or ktNeutral. Draws the trend arrow, up or down as Trend says. Its colour comes from TrendPolarity: with the default polarity, green for up and red for down. |
| `TrendValue: string` | `string` | Text next to the trend arrow, for example '+4.2 %'. |
| `TrendPolarity: TsgcDashboardKPITrendPolarity` | [TsgcDashboardKPITrendPolarity](./TsgcDashboardKPITrendPolarity.md) | Which trend direction is good news. ktpHigherIsBetter (default) paints an up trend green and a down trend red, for sales or uptime. ktpLowerIsBetter paints a down trend green and an up trend red, for failed tests, error rate, latency or cost. ktpNeutral paints every trend in the muted text colour. A ktNeutral trend is always muted. |
| `FooterText: string` | `string` | Small text at the bottom of the card. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | $AARRGGBB colour of the icon circle and the sparkline. 0 (default) uses the accent colour of the theme. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | utDefault (default, follows the application theme), utLight or utDark. Inside a dashboard tile the tile sets it. |
| `MaxPoints: Integer` | `Integer` | Number of values the sparkline keeps. Default 50. The oldest value is dropped when a new one arrives. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | A property or the sparkline changed. Called in the thread that made the change. |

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

| Methods | Description |
| --- | --- |
| `Assign` | Copies the properties and the sparkline values of another TsgcDashboardKPI. |
| `AddValue` | Adds a value to the sparkline. Thread-safe. NaN and infinite values are ignored. |
| `ClearValues` | Removes every sparkline value. |
| `GetValueArray` | A copy of the sparkline values, oldest first. |
| `Render` | Paints the card on aCanvas, aWidth by aHeight device pixels. aScale is the HiDPI factor applied to every size. |
| `SaveToPNG` | Renders the card to a PNG file. aWidth and aHeight are logical pixels, the image is Round(aWidth * aScale) by Round(aHeight * aScale) pixels. An overload writes to a TStream. |
| `SaveToSVG` | Renders the card to an SVG file. An overload writes to a TStream. |

## Method details

### Assign

Copies the properties and the sparkline values of another TsgcDashboardKPI.

```pascal
procedure Assign(Source: TPersistent);
```

```cpp
void __fastcall Assign(TPersistent * Source);
```

### AddValue

Adds a value to the sparkline. Thread-safe. NaN and infinite values are ignored.

```pascal
procedure AddValue(aValue: Double);
```

```cpp
void __fastcall AddValue(double aValue);
```

### ClearValues

Removes every sparkline value.

```pascal
procedure ClearValues;
```

```cpp
void __fastcall ClearValues();
```

### GetValueArray

A copy of the sparkline values, oldest first.

```pascal
function GetValueArray: TsgcDashboardKPIValues;
```

```cpp
TsgcDashboardKPIValues __fastcall GetValueArray();
```

**Returns:** TsgcDashboardKPIValues

### Render

Paints the card on aCanvas, aWidth by aHeight device pixels. aScale is the HiDPI factor applied to every size.

```pascal
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall Render(TsgcUICanvas * aCanvas, int aWidth, int aHeight, double aScale = 1);
```

### SaveToPNG

Renders the card to a PNG file. aWidth and aHeight are logical pixels, the image is Round(aWidth * aScale) by Round(aHeight * aScale) pixels. An overload writes to a TStream.

```pascal
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall SaveToPNG(TStream * aStream, int aWidth, int aHeight, double aScale = 1);
void __fastcall SaveToPNG(const UnicodeString aFileName, int aWidth, int aHeight, double aScale = 1);
```

### SaveToSVG

Renders the card to an SVG file. An overload writes to a TStream.

```pascal
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall SaveToSVG(TStream * aStream, int aWidth, int aHeight, double aScale = 1);
void __fastcall SaveToSVG(const UnicodeString aFileName, int aWidth, int aHeight, double aScale = 1);
```

