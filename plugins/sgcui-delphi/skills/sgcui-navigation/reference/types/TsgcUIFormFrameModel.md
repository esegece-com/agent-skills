# TsgcUIFormFrameModel

kind: class
unit: sgcUICore_FormFrame

## Properties

| Delphi | Type |
| --- | --- |
| `Height: Double (read-only)` | `Double` |
| `TitleBarHeight: Integer` | `Integer` |
| `ShowIcon: Boolean` | `Boolean` |
| `ShowCaption: Boolean` | `Boolean` |
| `CaptionAlignment: TsgcUIFrameCaptionAlignment` | [TsgcUIFrameCaptionAlignment](./TsgcUIFrameCaptionAlignment.md) |
| `SystemMenu: Boolean` | `Boolean` |
| `MinimizeEnabled: Boolean` | `Boolean` |
| `MaximizeEnabled: Boolean` | `Boolean` |
| `MinMaxVisible: Boolean` | `Boolean` |
| `Resizable: Boolean` | `Boolean` |
| `Maximized: Boolean` | `Boolean` |
| `Active: Boolean` | `Boolean` |
| `Caption: string` | `string` |
| `CaptionWidth: Double` | `Double` |
| `Width: Double` | `Double` |
| `Scale: Double` | `Double` |
| `Hover: TsgcUIFrameHit (read-only)` | [TsgcUIFrameHit](./TsgcUIFrameHit.md) |
| `Pressed: TsgcUIFrameHit (read-only)` | [TsgcUIFrameHit](./TsgcUIFrameHit.md) |
| `UseIconFont: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnButtonClick: TsgcUIFrameButtonEvent` | [TsgcUIFrameButtonEvent](./TsgcUIFrameButtonEvent.md) |

## Methods

```pascal
procedure BeginUpdate;
procedure EndUpdate;
function ButtonVisible(aButton: TsgcUIFrameButton): Boolean;
function ButtonEnabled(aButton: TsgcUIFrameButton): Boolean;
function VisibleButtons: TsgcUIFrameButtons;
function ButtonRect(aButton: TsgcUIFrameButton): TsgcUIRect;
function ButtonState(aButton: TsgcUIFrameButton): TsgcUIFrameButtonState;
function IconRect: TsgcUIRect;
function IconVisible: Boolean;
function CaptionRect: TsgcUIRect;
function ContentRect: TsgcUIRect;
function HitTest(aX, aY: Double; aMaximized: Boolean): TsgcUIFrameHit;
class function HitButton(aHit: TsgcUIFrameHit; out aButton: TsgcUIFrameButton): Boolean;
class function ButtonHit(aButton: TsgcUIFrameButton): TsgcUIFrameHit;
function MouseMove(aHit: TsgcUIFrameHit): Boolean;
function MouseDown(aHit: TsgcUIFrameHit): Boolean;
function MouseUp(aHit: TsgcUIFrameHit; out aButton: TsgcUIFrameButton): Boolean;
procedure MouseLeave;
function ButtonCommand(aButton: TsgcUIFrameButton): TsgcUIFrameCommand;
function ClickButton(aButton: TsgcUIFrameButton): Boolean;
procedure MeasureCaption(aCanvas: TsgcUICanvas);
procedure Paint(aCanvas: TsgcUICanvas; const aColors: TsgcUIFormFrameColors);
```

