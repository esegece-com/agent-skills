# TsgcGaugeSkin

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges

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

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | |
| `uint AdvisoryColor { get; set; }` | `uint` | |
| `uint AlarmColor { get; set; }` | `uint` | |
| `uint BackgroundColor { get; set; }` | `uint` | |
| `uint BezelColor { get; set; }` | `uint` | |
| `uint BezelShadeColor { get; set; }` | `uint` | |
| `TsgcGaugeSkinBezel BezelStyle { get; set; }` | [TsgcGaugeSkinBezel](TsgcGaugeSkinBezel.md) | gsbInherit, gsbNone (the face fills the bezel ring), gsbThin, gsbThick or gsbChrome (a metallic gradient). The ring width follows the BezelStyle of the gauge. |
| `uint ButtonFaceColor { get; set; }` | `uint` | |
| `uint FaceColor { get; set; }` | `uint` | |
| `uint FaceGradientColor { get; set; }` | `uint` | |
| `TsgcGaugeSkinFace FaceStyle { get; set; }` | [TsgcGaugeSkinFace](TsgcGaugeSkinFace.md) | gsfInherit, gsfFlat (FaceColor) or gsfGradient (a vertical gradient from FaceColor to FaceGradientColor, a darker FaceColor when 0). |
| `uint this[TsgcGaugeSkinColor aIndex] { get; set; }` | `uint` | |
| `uint KnobCapColor { get; set; }` | `uint` | |
| `uint LEDOffColor { get; set; }` | `uint` | |
| `uint LEDOnColor { get; set; }` | `uint` | |
| `uint LabelColor { get; set; }` | `uint` | |
| `int LabelSize { get; set; }` | `int` | Percent of the label text size and of the value text size. 0 inherits. |
| `TsgcGaugeSkinWeight LabelWeight { get; set; }` | [TsgcGaugeSkinWeight](TsgcGaugeSkinWeight.md) | gswInherit, gswNormal or gswBold, for the scale labels and captions and for the value text. |
| `uint MutedColor { get; set; }` | `uint` | |
| `uint NeedleColor { get; set; }` | `uint` | |
| `TsgcGaugeSkinNeedle NeedleStyle { get; set; }` | [TsgcGaugeSkinNeedle](TsgcGaugeSkinNeedle.md) | gsnInherit, gsnTapered, gsnLine or gsnArrow, for every needle pointer. |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | |
| `uint SliderThumbColor { get; set; }` | `uint` | |
| `uint SliderTrackColor { get; set; }` | `uint` | |
| `uint SwitchThumbColor { get; set; }` | `uint` | |
| `uint SwitchTrackColor { get; set; }` | `uint` | |
| `uint TextColor { get; set; }` | `uint` | |
| `uint TickColor { get; set; }` | `uint` | |
| `uint TrackColor { get; set; }` | `uint` | |
| `uint ValueColor { get; set; }` | `uint` | |
| `int ValueSize { get; set; }` | `int` | Percent of the label text size and of the value text size. 0 inherits. |
| `TsgcGaugeSkinWeight ValueWeight { get; set; }` | [TsgcGaugeSkinWeight](TsgcGaugeSkinWeight.md) | gswInherit, gswNormal or gswBold, for the scale labels and captions and for the value text. |
| `uint WarningColor { get; set; }` | `uint` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(object Source)` | `void` | Copies every value of another skin (.NET: null clears). |
| `void BeginUpdate()` | `void` | Group several changes into one OnChange. |
| `void Clear()` | `void` | Sets every value back to inherit. |
| `void EndUpdate()` | `void` | Group several changes into one OnChange. |
| `uint GetColors(TsgcGaugeSkinColor aIndex)` | `uint` | |
| `bool IsEmpty()` | `bool` | True when no value is set. |
| `void LoadFromFile(string aFileName)` | `void` | The same JSON in a file. |
| `void LoadFromJSON(string aJSON)` | `void` | The values that are set as a JSON object: the enumerations by name, the colours as "#AARRGGBB" in "colors". LoadFromJSON clears the skin first, accepts "#RRGGBB" and ignores unknown members. Malformed JSON raises EsgcUIJSONError. |
| `void Merge(TsgcGaugeSkin aSource)` | `void` | Copies only the values that are set in aSource and keeps the others. |
| `bool SameAs(TsgcGaugeSkin aSkin)` | `bool` | True when both skins hold the same values. |
| `void SaveToFile(string aFileName)` | `void` | The same JSON in a file. |
| `string SaveToJSON()` | `string` | The values that are set as a JSON object: the enumerations by name, the colours as "#AARRGGBB" in "colors". LoadFromJSON clears the skin first, accepts "#RRGGBB" and ignores unknown members. Malformed JSON raises EsgcUIJSONError. |
| `void SetColors(TsgcGaugeSkinColor aIndex, uint aValue)` | `void` | |

