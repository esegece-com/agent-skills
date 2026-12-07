# TsgcFMXKeyboard

kind: class
unit: sgcEditors_FMX_Keyboard

## Properties

| Delphi | Type |
| --- | --- |
| `Model: TsgcKeyboardModel (read-only)` | [TsgcKeyboardModel](./TsgcKeyboardModel.md) |
| `Target: TControl (read-only)` | `TControl` |
| `Associate: TControl` | `TControl` |
| `Layout: string` | `string` |
| `Layouts: TStrings` | `TStrings` |
| `KeySize: Integer` | `Integer` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `TextStyle: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) |
| `ShowLayoutKey: Boolean` | `Boolean` |
| `ShowHideKey: Boolean` | `Boolean` |
| `ShowNumericKey: Boolean` | `Boolean` |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Enabled: Boolean` | `Boolean` |
| `Height` |  |
| `Margins` |  |
| `Opacity` |  |
| `Position` |  |
| `Size` |  |
| `Hint: string` | `string` |
| `ParentShowHint: Boolean` | `Boolean` |
| `ShowHint: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `Width` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `MaxFPS: Integer` | `Integer` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnKeyText: TsgcFMXKeyboardTextEvent` | [TsgcFMXKeyboardTextEvent](./TsgcFMXKeyboardTextEvent.md) |
| `OnEnterKey: TNotifyEvent` | `TNotifyEvent` |
| `OnHide: TNotifyEvent` | `TNotifyEvent` |
| `OnLayoutChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function HandleKeyDown(var aKey: Word; var aKeyChar: WideChar; aShift: TShiftState): Boolean;
procedure HandleKeyUp(aKey: Word; aShift: TShiftState);
function PressKey(aIndex: Integer): Boolean;
function InsertText(const aText: string): Boolean;
function PerformAction(aAction: TsgcKeyboardAction): Boolean;
function TextTarget: TControl;
procedure SaveToPNG(aStream: TStream; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aScale: Double = 1);
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

