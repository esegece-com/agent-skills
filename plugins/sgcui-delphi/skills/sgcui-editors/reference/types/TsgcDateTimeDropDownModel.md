# TsgcDateTimeDropDownModel

kind: class
unit: sgcEditors_Picker

## Properties

| Delphi | Type |
| --- | --- |
| `Calendar: TsgcCalendarModel (read-only)` | `TsgcCalendarModel` |
| `TimeList: TsgcEditorListModel (read-only)` | `TsgcEditorListModel` |
| `ActivePart: Integer` | `Integer` |
| `ShowTodayButton: Boolean` | `Boolean` |
| `ShowClearButton: Boolean` | `Boolean` |
| `FooterFocus: Integer` | `Integer` |
| `FooterHot: Integer (read-only)` | `Integer` |
| `Painter: TsgcEditorsPainter (read-only)` | `TsgcEditorsPainter` |
| `Focused: Boolean` | `Boolean` |
| `HotPart: Integer` | `Integer` |
| `ErrorText: string` | `string` |
| `Required: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | `TsgcUITheme` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `Enabled: Boolean` | `Boolean` |
| `ReadOnly: Boolean` | `Boolean` |
| `TextStyle: TsgcUITextStyle` | `TsgcUITextStyle` |

## Events

| Delphi | Type |
| --- | --- |
| `OnFooterClick: TsgcDateTimeDropDownFooterEvent` | `TsgcDateTimeDropDownFooterEvent` |
| `OnModelChange: TsgcEditorModelChangeEvent` | `TsgcEditorModelChangeEvent` |
| `OnMeasure: TsgcEditorMeasureEvent` | `TsgcEditorMeasureEvent` |

## Methods

```pascal
procedure HookParts;
procedure SetLayout(aCalendarWidth, aTimeListWidth, aHeight: Double);
function CalendarRect: TsgcUIRect;
function TimeListRect: TsgcUIRect;
function PartAt(aX, aY: Double): Integer;
function HasFooter: Boolean;
function FooterHeight: Double;
function FooterRect: TsgcUIRect;
function FooterButtonRect(aPart: Integer): TsgcUIRect;
function IsTodayEnabled: Boolean;
function TodayDate: TDateTime;
function FooterButtonName(aPart: Integer): string;
function ClickFooterButton(aPart: Integer): Boolean;
function KeyDown(var aKey: Word; aShift: TShiftState): Boolean;
function MouseDown(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
function MouseMove(aShift: TShiftState; aX, aY: Double): Boolean;
function MouseUp(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
function MouseWheel(aShift: TShiftState; aWheelDelta: Integer; aX, aY: Double): Boolean;
function MouseLeave: Boolean;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure RenderOverlay(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure Assign(Source: TPersistent);
procedure BeginUpdate;
procedure EndUpdate;
function IsUpdating: Boolean;
function IsInvalid: Boolean;
function MeasureText(const aText: string; const aFont: TsgcUIFontStyle): Double;
function KeyPress(var aKey: Char): Boolean;
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

