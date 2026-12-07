# TsgcGaugeSkin

kind: class
unit: sgcGauges_Skin

## Properties

| Delphi | Type |
| --- | --- |
| `Colors[aIndex: TsgcGaugeSkinColor]: TsgcUIColor` | `TsgcUIColor` |
| `FaceStyle: TsgcGaugeSkinFace` | [TsgcGaugeSkinFace](./TsgcGaugeSkinFace.md) |
| `BezelStyle: TsgcGaugeSkinBezel` | [TsgcGaugeSkinBezel](./TsgcGaugeSkinBezel.md) |
| `NeedleStyle: TsgcGaugeSkinNeedle` | [TsgcGaugeSkinNeedle](./TsgcGaugeSkinNeedle.md) |
| `LabelWeight: TsgcGaugeSkinWeight` | [TsgcGaugeSkinWeight](./TsgcGaugeSkinWeight.md) |
| `ValueWeight: TsgcGaugeSkinWeight` | [TsgcGaugeSkinWeight](./TsgcGaugeSkinWeight.md) |
| `LabelSize: Integer` | `Integer` |
| `ValueSize: Integer` | `Integer` |
| `BackgroundColor: TsgcUIColor` | `TsgcUIColor` |
| `FaceColor: TsgcUIColor` | `TsgcUIColor` |
| `FaceGradientColor: TsgcUIColor` | `TsgcUIColor` |
| `BezelColor: TsgcUIColor` | `TsgcUIColor` |
| `BezelShadeColor: TsgcUIColor` | `TsgcUIColor` |
| `TrackColor: TsgcUIColor` | `TsgcUIColor` |
| `TickColor: TsgcUIColor` | `TsgcUIColor` |
| `LabelColor: TsgcUIColor` | `TsgcUIColor` |
| `TextColor: TsgcUIColor` | `TsgcUIColor` |
| `ValueColor: TsgcUIColor` | `TsgcUIColor` |
| `MutedColor: TsgcUIColor` | `TsgcUIColor` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `NeedleColor: TsgcUIColor` | `TsgcUIColor` |
| `LEDOnColor: TsgcUIColor` | `TsgcUIColor` |
| `LEDOffColor: TsgcUIColor` | `TsgcUIColor` |
| `AdvisoryColor: TsgcUIColor` | `TsgcUIColor` |
| `WarningColor: TsgcUIColor` | `TsgcUIColor` |
| `AlarmColor: TsgcUIColor` | `TsgcUIColor` |
| `KnobCapColor: TsgcUIColor` | `TsgcUIColor` |
| `SliderTrackColor: TsgcUIColor` | `TsgcUIColor` |
| `SliderThumbColor: TsgcUIColor` | `TsgcUIColor` |
| `SwitchTrackColor: TsgcUIColor` | `TsgcUIColor` |
| `SwitchThumbColor: TsgcUIColor` | `TsgcUIColor` |
| `ButtonFaceColor: TsgcUIColor` | `TsgcUIColor` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure Merge(aSource: TsgcGaugeSkin);
procedure Clear;
function IsEmpty: Boolean;
function SameAs(aSkin: TsgcGaugeSkin): Boolean;
procedure BeginUpdate;
procedure EndUpdate;
function SaveToJSON: string;
procedure LoadFromJSON(const aJSON: string);
procedure SaveToFile(const aFileName: string);
procedure LoadFromFile(const aFileName: string);
```

