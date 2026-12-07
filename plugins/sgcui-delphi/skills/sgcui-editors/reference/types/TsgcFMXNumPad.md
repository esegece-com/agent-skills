# TsgcFMXNumPad

kind: class
unit: sgcEditors_FMX_NumPad

## Properties

| Delphi | Type |
| --- | --- |
| `Model: TsgcNumPadModel (read-only)` | [TsgcNumPadModel](./TsgcNumPadModel.md) |
| `Target: TControl (read-only)` | `TControl` |
| `FormatSettings: TFormatSettings` | `TFormatSettings` |
| `Associate: TControl` | `TControl` |
| `Validator: TsgcFMXValidator` | [TsgcFMXValidator](./TsgcFMXValidator.md) |
| `Decimals: Integer` | `Integer` |
| `MinValue: Double` | `Double` |
| `MaxValue: Double` | `Double` |
| `ShowLimits: Boolean` | `Boolean` |
| `ShowSign: Boolean` | `Boolean` |
| `KeySize: Integer` | `Integer` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `TextStyle: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) |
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
| `OnCommit: TsgcFMXNumPadCommitEvent` | [TsgcFMXNumPadCommitEvent](./TsgcFMXNumPadCommitEvent.md) |
| `OnCancel: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function HandleKey(var aKey: Word; var aKeyChar: WideChar; aShift: TShiftState): Boolean;
function Commit: Boolean;
procedure Cancel;
function PressKey(aKey: TsgcEditorNumPadKey): Boolean;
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

