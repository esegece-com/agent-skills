# TsgcVCLNumPad

unit: sgcEditors_VCL_NumPad

Add `sgcEditors_VCL_NumPad` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Model: TsgcNumPadModel (read-only)` | [TsgcNumPadModel](../types/TsgcNumPadModel.md) | `__property TsgcNumPadModel * Model /* read-only */;` |
| `Target: TControl (read-only)` | `TControl` | `__property TControl * Target /* read-only */;` |
| `FormatSettings: TFormatSettings` | `TFormatSettings` | `__property TFormatSettings FormatSettings;` |
| `Associate: TControl` | `TControl` | `__property TControl * Associate;` |
| `Validator: TsgcVCLValidator` | [TsgcVCLValidator](../types/TsgcVCLValidator.md) | `__property TsgcVCLValidator * Validator;` |
| `Decimals: Integer` | `Integer` | `__property int Decimals;` |
| `MinValue: Double` | `Double` | `__property double MinValue;` |
| `MaxValue: Double` | `Double` | `__property double MaxValue;` |
| `ShowLimits: Boolean` | `Boolean` | `__property bool ShowLimits;` |
| `ShowSign: Boolean` | `Boolean` | `__property bool ShowSign;` |
| `KeySize: Integer` | `Integer` | `__property int KeySize;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `TextStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * TextStyle;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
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
| `OnCommit: TsgcEditorNumPadCommitEvent` | [TsgcEditorNumPadCommitEvent](../types/TsgcEditorNumPadCommitEvent.md) | `__property TsgcEditorNumPadCommitEvent OnCommit;` |
| `OnCancel: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnCancel;` |

## Methods

Delphi

```pascal
function Commit: Boolean;
procedure Cancel;
function PressKey(aKey: TsgcEditorNumPadKey): Boolean;
procedure SaveToPNG(aStream: TStream; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aScale: Double = 1);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
bool __fastcall Commit();
void __fastcall Cancel();
bool __fastcall PressKey(TsgcEditorNumPadKey aKey);
void __fastcall SaveToPNG(TStream * aStream, double aScale = 1);
void __fastcall SaveToPNG(const UnicodeString aFileName, double aScale = 1);
void __fastcall SaveToSVG(TStream * aStream, double aScale = 1);
void __fastcall SaveToSVG(const UnicodeString aFileName, double aScale = 1);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

