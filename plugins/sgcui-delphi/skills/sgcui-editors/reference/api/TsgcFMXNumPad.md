# TsgcFMXNumPad

unit: sgcEditors_FMX_NumPad

Add `sgcEditors_FMX_NumPad` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Model: TsgcNumPadModel (read-only)` | [TsgcNumPadModel](../types/TsgcNumPadModel.md) | `__property TsgcNumPadModel * Model /* read-only */;` |
| `Target: TControl (read-only)` | `TControl` | `__property TControl * Target /* read-only */;` |
| `FormatSettings: TFormatSettings` | `TFormatSettings` | `__property TFormatSettings FormatSettings;` |
| `Associate: TControl` | `TControl` | `__property TControl * Associate;` |
| `Validator: TsgcFMXValidator` | [TsgcFMXValidator](../types/TsgcFMXValidator.md) | `__property TsgcFMXValidator * Validator;` |
| `Decimals: Integer` | `Integer` | `__property int Decimals;` |
| `MinValue: Double` | `Double` | `__property double MinValue;` |
| `MaxValue: Double` | `Double` | `__property double MaxValue;` |
| `ShowLimits: Boolean` | `Boolean` | `__property bool ShowLimits;` |
| `ShowSign: Boolean` | `Boolean` | `__property bool ShowSign;` |
| `KeySize: Integer` | `Integer` | `__property int KeySize;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `TextStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * TextStyle;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Height` |  | `__property Height;` |
| `Margins` |  | `__property Margins;` |
| `Opacity` |  | `__property Opacity;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnCommit: TsgcFMXNumPadCommitEvent` | [TsgcFMXNumPadCommitEvent](../types/TsgcFMXNumPadCommitEvent.md) | `__property TsgcFMXNumPadCommitEvent OnCommit;` |
| `OnCancel: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnCancel;` |

## Methods

Delphi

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

C++Builder

```cpp
bool __fastcall HandleKey(unsigned short &aKey, wchar_t &aKeyChar, TShiftState aShift);
bool __fastcall Commit();
void __fastcall Cancel();
bool __fastcall PressKey(TsgcEditorNumPadKey aKey);
void __fastcall SaveToPNG(TStream * aStream, double aScale = 1);
void __fastcall SaveToPNG(const UnicodeString aFileName, double aScale = 1);
void __fastcall SaveToSVG(TStream * aStream, double aScale = 1);
void __fastcall SaveToSVG(const UnicodeString aFileName, double aScale = 1);
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

