# TsgcGaugeSkin

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `uint AdvisoryColor { get; set; }` | `uint` |
| `uint AlarmColor { get; set; }` | `uint` |
| `uint BackgroundColor { get; set; }` | `uint` |
| `uint BezelColor { get; set; }` | `uint` |
| `uint BezelShadeColor { get; set; }` | `uint` |
| `TsgcGaugeSkinBezel BezelStyle { get; set; }` | `TsgcGaugeSkinBezel` |
| `uint ButtonFaceColor { get; set; }` | `uint` |
| `uint FaceColor { get; set; }` | `uint` |
| `uint FaceGradientColor { get; set; }` | `uint` |
| `TsgcGaugeSkinFace FaceStyle { get; set; }` | `TsgcGaugeSkinFace` |
| `uint this[TsgcGaugeSkinColor aIndex] { get; set; }` | `uint` |
| `uint KnobCapColor { get; set; }` | `uint` |
| `uint LEDOffColor { get; set; }` | `uint` |
| `uint LEDOnColor { get; set; }` | `uint` |
| `uint LabelColor { get; set; }` | `uint` |
| `int LabelSize { get; set; }` | `int` |
| `TsgcGaugeSkinWeight LabelWeight { get; set; }` | `TsgcGaugeSkinWeight` |
| `uint MutedColor { get; set; }` | `uint` |
| `uint NeedleColor { get; set; }` | `uint` |
| `TsgcGaugeSkinNeedle NeedleStyle { get; set; }` | `TsgcGaugeSkinNeedle` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `uint SliderThumbColor { get; set; }` | `uint` |
| `uint SliderTrackColor { get; set; }` | `uint` |
| `uint SwitchThumbColor { get; set; }` | `uint` |
| `uint SwitchTrackColor { get; set; }` | `uint` |
| `uint TextColor { get; set; }` | `uint` |
| `uint TickColor { get; set; }` | `uint` |
| `uint TrackColor { get; set; }` | `uint` |
| `uint ValueColor { get; set; }` | `uint` |
| `int ValueSize { get; set; }` | `int` |
| `TsgcGaugeSkinWeight ValueWeight { get; set; }` | `TsgcGaugeSkinWeight` |
| `uint WarningColor { get; set; }` | `uint` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void EndUpdate()` | `void` |
| `uint GetColors(TsgcGaugeSkinColor aIndex)` | `uint` |
| `bool IsEmpty()` | `bool` |
| `void LoadFromFile(string aFileName)` | `void` |
| `void LoadFromJSON(string aJSON)` | `void` |
| `void Merge(TsgcGaugeSkin aSource)` | `void` |
| `bool SameAs(TsgcGaugeSkin aSkin)` | `bool` |
| `void SaveToFile(string aFileName)` | `void` |
| `string SaveToJSON()` | `string` |
| `void SetColors(TsgcGaugeSkinColor aIndex, uint aValue)` | `void` |

