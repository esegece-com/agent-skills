# TsgcDatePickerModel

kind: class
unit: sgcEditors_Picker

## Properties

| Delphi | Type |
| --- | --- |
| `Text: string (read-only)` | `string` |
| `IsEmpty: Boolean (read-only)` | `Boolean` |
| `SegmentCount: Integer (read-only)` | `Integer` |
| `Segments[aIndex: Integer]: TsgcEditorDateSegment (read-only)` | [TsgcEditorDateSegment](./TsgcEditorDateSegment.md) |
| `ActiveSegment: Integer` | `Integer` |
| `DroppedDown: Boolean` | `Boolean` |
| `ShowText: Boolean` | `Boolean` |
| `Today: TDateTime` | `TDateTime` |
| `Locale: TsgcEditorLocale` | [TsgcEditorLocale](./TsgcEditorLocale.md) |
| `ViewWidth: Double (read-only)` | `Double` |
| `ViewHeight: Double (read-only)` | `Double` |
| `Kind: TsgcDatePickerKind` | [TsgcDatePickerKind](./TsgcDatePickerKind.md) |
| `TwoDigitYearPivot: Integer` | `Integer` |
| `AllowDayOnly: Boolean` | `Boolean` |
| `ClampInvalidDay: Boolean` | `Boolean` |
| `DayStepKeys: Boolean` | `Boolean` |
| `Value: TDateTime` | `TDateTime` |
| `DisplayFormat: string` | `string` |
| `AllowEmpty: Boolean` | `Boolean` |
| `MinDate: TDateTime` | `TDateTime` |
| `MaxDate: TDateTime` | `TDateTime` |
| `MinTime: TDateTime` | `TDateTime` |
| `MaxTime: TDateTime` | `TDateTime` |
| `ListInterval: Integer` | `Integer` |
| `Painter: TsgcEditorsPainter (read-only)` | [TsgcEditorsPainter](./TsgcEditorsPainter.md) |
| `Focused: Boolean` | `Boolean` |
| `HotPart: Integer` | `Integer` |
| `ErrorText: string` | `string` |
| `Required: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `Enabled: Boolean` | `Boolean` |
| `ReadOnly: Boolean` | `Boolean` |
| `TextStyle: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnParseError: TsgcDatePickerParseErrorEvent` | [TsgcDatePickerParseErrorEvent](./TsgcDatePickerParseErrorEvent.md) |
| `OnShortcutKey: TsgcDatePickerShortcutKeyEvent` | [TsgcDatePickerShortcutKeyEvent](./TsgcDatePickerShortcutKeyEvent.md) |
| `OnModelChange: TsgcEditorModelChangeEvent` | [TsgcEditorModelChangeEvent](./TsgcEditorModelChangeEvent.md) |
| `OnMeasure: TsgcEditorMeasureEvent` | [TsgcEditorMeasureEvent](./TsgcEditorMeasureEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure SetViewSize(aWidth, aHeight: Double);
function EffectiveFormat: string;
function ClampValue(const aValue: TDateTime): TDateTime;
function FormatValue(const aValue: TDateTime): string;
function SegmentAt(aCaret: Integer): Integer;
procedure SegmentSelection(aSegment: Integer; out aSelStart, aSelLength: Integer);
function StepSegment(aSegment, aDelta: Integer): Boolean;
function ParseText(const aText: string; out aValue: TDateTime): Boolean;
function CommitText(const aText: string): Boolean;
function ShortcutKey(aKey: Char; const aText: string; out aValue: TDateTime): Boolean;
procedure Clear;
function HasCalendar: Boolean;
function HasTimeList: Boolean;
function HasDropDown: Boolean;
function TimeListCount: Integer;
function TimeListTime(aIndex: Integer): TDateTime;
function TimeListIndexOf(const aTime: TDateTime): Integer;
procedure FillTimeList(aItems: TStrings);
function SelectTimeListItem(aIndex: Integer): Boolean;
function TextRect: TsgcUIRect;
function ButtonRect: TsgcUIRect;
function HitTest(aX, aY: Double): Integer;
function KeyDown(var aKey: Word; aShift: TShiftState): Boolean;
function MouseDown(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
function MouseMove(aShift: TShiftState; aX, aY: Double): Boolean;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure RenderOverlay(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure BeginUpdate;
procedure EndUpdate;
function IsUpdating: Boolean;
function IsInvalid: Boolean;
function MeasureText(const aText: string; const aFont: TsgcUIFontStyle): Double;
function KeyPress(var aKey: Char): Boolean;
function MouseUp(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
function MouseWheel(aShift: TShiftState; aWheelDelta: Integer; aX, aY: Double): Boolean;
function MouseLeave: Boolean;
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

