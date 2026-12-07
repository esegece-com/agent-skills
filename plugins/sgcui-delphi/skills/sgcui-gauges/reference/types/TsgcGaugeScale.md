# TsgcGaugeScale

kind: class
unit: sgcGauges_Model

## Overview

**Unit:** sgcGauges_Model

TsgcGaugeScale is an item of the Scales collection (TsgcGaugeScales) of a gauge. A scale maps values to positions on the arc or the axis and draws its track, ticks, labels and colour ranges. TsgcGaugeRange is an item of the Ranges collection (TsgcGaugeRanges) of a scale. Sizes are fractions of the gauge size.

### TsgcGaugeScale

| Property | Type | Description |
| --- | --- | --- |
| Minimum, Maximum | Double | The range of values. Default 0 and 100. Set them before the values, which are clamped when written. |
| Mapping | TsgcGaugeScaleMapping | gsmLinear (default) or gsmDecibel, where a position follows the amplitude. |
| Reversed | Boolean | Runs the scale from Maximum to Minimum. Default False. |
| Radius | Double | The outer radius of the scale on a dial. Default 1. |
| Offset | Double | The position of the band across the axis of a linear gauge. Default 0. |
| Thickness | Double | The width of the track. Default 0.05. |
| MajorInterval | Double | The step between labelled ticks. 0 (default) picks a step. |
| MinorCount | Integer | The minor ticks between two major ticks. Default 4. |
| TickPlacement | TsgcGaugeTickPlacement | gtpInside (default), gtpOutside or gtpCross. |
| TickColor | TsgcUIColor | The colour of the ticks. 0 uses the theme. |
| ShowLabels | Boolean | Draws the labels of the major ticks. Default True. |
| LabelFormat | string | The FormatFloat mask of the labels. Empty uses the decimals of the step. |
| LabelFont | TsgcUITextStyle | The font of the labels. |
| Ranges | TsgcGaugeRanges | The colour ranges. |
| Visible | Boolean | Draws the scale. Default True. |

MajorStep returns the step in use and ValueToRatio(aValue) the position of a value from 0 to 1.

### TsgcGaugeRange

| Property | Type | Description |
| --- | --- | --- |
| StartValue, EndValue | Double | The values the range covers. |
| Color | TsgcUIColor | The colour of the band. |
| Thickness | Double | The width of the band. 0 uses the thickness of the scale. |
| Caption | string | A name for the range. It is not drawn. |

### Example

```pascal
uses
  SysUtils, Classes,
  sgcGauges_Types, sgcGauges_Model, sgcGauges_Radial;

procedure ConfigureScales(aGauge: TsgcRadialGauge);
var
  oScale: TsgcGaugeScale;
  oRange: TsgcGaugeRange;
begin
  aGauge.BeginUpdate;
  try
    oScale := aGauge.Scales[0];
    oScale.Minimum := 0;
    oScale.Maximum := 220;
    oScale.MajorInterval := 20;
    oScale.MinorCount := 3;
    oScale.TickPlacement := gtpInside;
    oScale.LabelFormat := '0';
    oRange := oScale.Ranges.Add;
    oRange.StartValue := 180;
    oRange.EndValue := 220;
    oRange.Color := $FFE34948;
    oRange.Thickness := 0.08;
    // an inner scale in miles per hour (Registered: more than one scale)
    oScale := aGauge.Scales.Add;
    oScale.Maximum := 140;
    oScale.Radius := 0.7;
    oScale.TickPlacement := gtpOutside;
    aGauge.Pointers.Add.ScaleIndex := 1;
  finally
    aGauge.EndUpdate;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Minimum: Double` | `Double` | The range of values. Default 0 and 100. Set them before the values, which are clamped when written. |
| `Maximum: Double` | `Double` | The range of values. Default 0 and 100. Set them before the values, which are clamped when written. |
| `Mapping: TsgcGaugeScaleMapping` | [TsgcGaugeScaleMapping](./TsgcGaugeScaleMapping.md) | gsmLinear (default) or gsmDecibel, where a position follows the amplitude. |
| `Reversed: Boolean` | `Boolean` | Runs the scale from Maximum to Minimum. Default False. |
| `Radius: Double` | `Double` | The outer radius of the scale on a dial. Default 1. |
| `Offset: Double` | `Double` | The position of the band across the axis of a linear gauge. Default 0. |
| `Thickness: Double` | `Double` | The width of the track. Default 0.05. |
| `MajorInterval: Double` | `Double` | The step between labelled ticks. 0 (default) picks a step. |
| `MinorCount: Integer` | `Integer` | The minor ticks between two major ticks. Default 4. |
| `TickPlacement: TsgcGaugeTickPlacement` | [TsgcGaugeTickPlacement](./TsgcGaugeTickPlacement.md) | gtpInside (default), gtpOutside or gtpCross. |
| `TickColor: TsgcUIColor` | `TsgcUIColor` | The colour of the ticks. 0 uses the theme. |
| `ShowLabels: Boolean` | `Boolean` | Draws the labels of the major ticks. Default True. |
| `LabelFormat: string` | `string` | The FormatFloat mask of the labels. Empty uses the decimals of the step. |
| `LabelFont: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) | The font of the labels. |
| `Ranges: TsgcGaugeRanges` | [TsgcGaugeRanges](./TsgcGaugeRanges.md) | The colour ranges. |
| `Visible: Boolean` | `Boolean` | Draws the scale. Default True. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function Gauge: TsgcCustomGauge;
function MajorStep: Double;
function ValueToRatio(const aValue: Double): Double;
```

