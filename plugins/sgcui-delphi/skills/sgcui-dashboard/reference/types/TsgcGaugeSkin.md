# TsgcGaugeSkin

kind: class
unit: sgcGauges_Skin

## Overview

**Unit:** sgcGauges_Skin (.NET: namespace esegece.sgcGauges)

A set of visual settings applied on top of the theme, a TPersistent (.NET: a class). Every value is optional: a colour of 0, an enumeration at its Inherit value and a size of 0 inherit. A gauge uses a skin through its **Skin** property (a registered name) and its **SkinData** property (its own TsgcGaugeSkin). The registry functions are listed in Skins. In every edition.

### Styles and sizes

| Property | Type | Description |
| --- | --- | --- |
| FaceStyle | TsgcGaugeSkinFace | gsfInherit, gsfFlat (FaceColor) or gsfGradient (a vertical gradient from FaceColor to FaceGradientColor, a darker FaceColor when 0). |
| BezelStyle | TsgcGaugeSkinBezel | gsbInherit, gsbNone (the face fills the bezel ring), gsbThin, gsbThick or gsbChrome (a metallic gradient). The ring width follows the BezelStyle of the gauge. |
| NeedleStyle | TsgcGaugeSkinNeedle | gsnInherit, gsnTapered, gsnLine or gsnArrow, for every needle pointer. |
| LabelWeight, ValueWeight | TsgcGaugeSkinWeight | gswInherit, gswNormal or gswBold, for the scale labels and captions and for the value text. |
| LabelSize, ValueSize | Integer | Percent of the label text size and of the value text size. 0 inherits. |

### Colours

24 colours of type TsgcUIColor ($AARRGGBB; uint on .NET), 0 by default. Each one is also available by index through **Colors[aIndex]** with a TsgcGaugeSkinColor (.NET: the indexer and GetColors / SetColors).

| Property | Index | Used for |
| --- | --- | --- |
| BackgroundColor | gscBackground | The background behind the gauge. |
| FaceColor, FaceGradientColor | gscFace, gscFaceGradient | The face, and the end colour of a gradient face. |
| BezelColor, BezelShadeColor | gscBezel, gscBezelShade | The bezel ring and its shade. |
| TrackColor, TickColor, LabelColor | gscTrack, gscTick, gscLabel | The scale track, the ticks and the scale labels. |
| TextColor, ValueColor, MutedColor, AccentColor | gscText, gscValue, gscMuted, gscAccent | The text, the value text, the muted text and the accent of the theme. |
| NeedleColor | gscNeedle | The needles. |
| LEDOnColor, LEDOffColor | gscLEDOn, gscLEDOff | The LED and the LED bar zones, lit and unlit. |
| AdvisoryColor, WarningColor, AlarmColor | gscAdvisory, gscWarning, gscAlarm | The annunciator states. |
| KnobCapColor | gscKnobCap | The cap of the knob. |
| SliderTrackColor, SliderThumbColor | gscSliderTrack, gscSliderThumb | The track and the thumb of the slider. |
| SwitchTrackColor, SwitchThumbColor | gscSwitchTrack, gscSwitchThumb | The track (on state) and the thumb of the toggle switch. |
| ButtonFaceColor | gscButtonFace | The face of the push button. |

**Events**

OnChange(Sender) fires after a change. A gauge listens to its SkinData and redraws its static layer.

### Example

A plant skin built from the ISA101 preset with a larger bold value text:

```pascal
uses
  SysUtils, Classes,
  sgcGauges_Skin;

function BuildPlantSkin: string;
var
  oSkin, oOverride: TsgcGaugeSkin;
begin
  oSkin := TsgcGaugeSkin.Create;
  oOverride := TsgcGaugeSkin.Create;
  try
    // start from a copy of a built-in skin
    oSkin.Assign(sgcGaugesFindSkin(CS_GAUGE_SKIN_ISA101));
    // the colours can also be set by index
    oOverride.Colors[gscNeedle] := $FF1F3A5F;
    oOverride.ValueSize := 120;
    oOverride.ValueWeight := gswBold;
    // Merge copies only the values that are set in oOverride
    oSkin.Merge(oOverride);
    sgcGaugesRegisterSkin('Plant', oSkin);
    Result := oSkin.SaveToJSON;
  finally
    oOverride.Free;
    oSkin.Free;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Colors[aIndex: TsgcGaugeSkinColor]: TsgcUIColor` | `TsgcUIColor` |  |
| `FaceStyle: TsgcGaugeSkinFace` | [TsgcGaugeSkinFace](./TsgcGaugeSkinFace.md) | gsfInherit, gsfFlat (FaceColor) or gsfGradient (a vertical gradient from FaceColor to FaceGradientColor, a darker FaceColor when 0). |
| `BezelStyle: TsgcGaugeSkinBezel` | [TsgcGaugeSkinBezel](./TsgcGaugeSkinBezel.md) | gsbInherit, gsbNone (the face fills the bezel ring), gsbThin, gsbThick or gsbChrome (a metallic gradient). The ring width follows the BezelStyle of the gauge. |
| `NeedleStyle: TsgcGaugeSkinNeedle` | [TsgcGaugeSkinNeedle](./TsgcGaugeSkinNeedle.md) | gsnInherit, gsnTapered, gsnLine or gsnArrow, for every needle pointer. |
| `LabelWeight: TsgcGaugeSkinWeight` | [TsgcGaugeSkinWeight](./TsgcGaugeSkinWeight.md) | gswInherit, gswNormal or gswBold, for the scale labels and captions and for the value text. |
| `ValueWeight: TsgcGaugeSkinWeight` | [TsgcGaugeSkinWeight](./TsgcGaugeSkinWeight.md) | gswInherit, gswNormal or gswBold, for the scale labels and captions and for the value text. |
| `LabelSize: Integer` | `Integer` | Percent of the label text size and of the value text size. 0 inherits. |
| `ValueSize: Integer` | `Integer` | Percent of the label text size and of the value text size. 0 inherits. |
| `BackgroundColor: TsgcUIColor` | `TsgcUIColor` |  |
| `FaceColor: TsgcUIColor` | `TsgcUIColor` |  |
| `FaceGradientColor: TsgcUIColor` | `TsgcUIColor` |  |
| `BezelColor: TsgcUIColor` | `TsgcUIColor` |  |
| `BezelShadeColor: TsgcUIColor` | `TsgcUIColor` |  |
| `TrackColor: TsgcUIColor` | `TsgcUIColor` |  |
| `TickColor: TsgcUIColor` | `TsgcUIColor` |  |
| `LabelColor: TsgcUIColor` | `TsgcUIColor` |  |
| `TextColor: TsgcUIColor` | `TsgcUIColor` |  |
| `ValueColor: TsgcUIColor` | `TsgcUIColor` |  |
| `MutedColor: TsgcUIColor` | `TsgcUIColor` |  |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |  |
| `NeedleColor: TsgcUIColor` | `TsgcUIColor` |  |
| `LEDOnColor: TsgcUIColor` | `TsgcUIColor` |  |
| `LEDOffColor: TsgcUIColor` | `TsgcUIColor` |  |
| `AdvisoryColor: TsgcUIColor` | `TsgcUIColor` |  |
| `WarningColor: TsgcUIColor` | `TsgcUIColor` |  |
| `AlarmColor: TsgcUIColor` | `TsgcUIColor` |  |
| `KnobCapColor: TsgcUIColor` | `TsgcUIColor` |  |
| `SliderTrackColor: TsgcUIColor` | `TsgcUIColor` |  |
| `SliderThumbColor: TsgcUIColor` | `TsgcUIColor` |  |
| `SwitchTrackColor: TsgcUIColor` | `TsgcUIColor` |  |
| `SwitchThumbColor: TsgcUIColor` | `TsgcUIColor` |  |
| `ButtonFaceColor: TsgcUIColor` | `TsgcUIColor` |  |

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

| Methods | Description |
| --- | --- |
| `Assign` | Copies every value of another skin (.NET: null clears). |
| `Merge` | Copies only the values that are set in aSource and keeps the others. |
| `Clear` | Sets every value back to inherit. |
| `IsEmpty` | True when no value is set. |
| `SameAs` | True when both skins hold the same values. |
| `BeginUpdate` | Group several changes into one OnChange. |
| `EndUpdate` | Group several changes into one OnChange. |
| `SaveToJSON` | The values that are set as a JSON object: the enumerations by name, the colours as "#AARRGGBB" in "colors". LoadFromJSON clears the skin first, accepts "#RRGGBB" and ignores unknown members. Malformed JSON raises EsgcUIJSONError. |
| `LoadFromJSON` | The values that are set as a JSON object: the enumerations by name, the colours as "#AARRGGBB" in "colors". LoadFromJSON clears the skin first, accepts "#RRGGBB" and ignores unknown members. Malformed JSON raises EsgcUIJSONError. |
| `SaveToFile` | The same JSON in a file. |
| `LoadFromFile` | The same JSON in a file. |

## Method details

### Assign

Copies every value of another skin (.NET: null clears).

```pascal
procedure Assign(Source: TPersistent);
```

```cpp
void __fastcall Assign(TPersistent * Source);
```

### Merge

Copies only the values that are set in aSource and keeps the others.

```pascal
procedure Merge(aSource: TsgcGaugeSkin);
```

```cpp
void __fastcall Merge(TsgcGaugeSkin * aSource);
```

### Clear

Sets every value back to inherit.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### IsEmpty

True when no value is set.

```pascal
function IsEmpty: Boolean;
```

```cpp
bool __fastcall IsEmpty();
```

### SameAs

True when both skins hold the same values.

```pascal
function SameAs(aSkin: TsgcGaugeSkin): Boolean;
```

```cpp
bool __fastcall SameAs(TsgcGaugeSkin * aSkin);
```

### BeginUpdate

Group several changes into one OnChange.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

Group several changes into one OnChange.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### SaveToJSON

The values that are set as a JSON object: the enumerations by name, the colours as "#AARRGGBB" in "colors". LoadFromJSON clears the skin first, accepts "#RRGGBB" and ignores unknown members. Malformed JSON raises EsgcUIJSONError.

```pascal
function SaveToJSON: string;
```

```cpp
UnicodeString __fastcall SaveToJSON();
```

### LoadFromJSON

The values that are set as a JSON object: the enumerations by name, the colours as "#AARRGGBB" in "colors". LoadFromJSON clears the skin first, accepts "#RRGGBB" and ignores unknown members. Malformed JSON raises EsgcUIJSONError.

```pascal
procedure LoadFromJSON(const aJSON: string);
```

```cpp
void __fastcall LoadFromJSON(const UnicodeString aJSON);
```

### SaveToFile

The same JSON in a file.

```pascal
procedure SaveToFile(const aFileName: string);
```

```cpp
void __fastcall SaveToFile(const UnicodeString aFileName);
```

### LoadFromFile

The same JSON in a file.

```pascal
procedure LoadFromFile(const aFileName: string);
```

```cpp
void __fastcall LoadFromFile(const UnicodeString aFileName);
```

