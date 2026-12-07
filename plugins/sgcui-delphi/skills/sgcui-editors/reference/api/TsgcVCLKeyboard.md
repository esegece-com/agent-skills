# TsgcVCLKeyboard

unit: sgcEditors_VCL_Keyboard

Add `sgcEditors_VCL_Keyboard` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Model: TsgcKeyboardModel (read-only)` | [TsgcKeyboardModel](../types/TsgcKeyboardModel.md) | `__property TsgcKeyboardModel * Model /* read-only */;` |
| `Target: TControl (read-only)` | `TControl` | `__property TControl * Target /* read-only */;` |
| `Associate: TControl` | `TControl` | `__property TControl * Associate;` |
| `Layout: string` | `string` | `__property UnicodeString Layout;` |
| `Layouts: TStrings` | `TStrings` | `__property TStrings * Layouts;` |
| `KeySize: Integer` | `Integer` | `__property int KeySize;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `TextStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * TextStyle;` |
| `ShowLayoutKey: Boolean` | `Boolean` | `__property bool ShowLayoutKey;` |
| `ShowHideKey: Boolean` | `Boolean` | `__property bool ShowHideKey;` |
| `ShowNumericKey: Boolean` | `Boolean` | `__property bool ShowNumericKey;` |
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
| `OnKeyText: TsgcEditorKeyboardTextEvent` | [TsgcEditorKeyboardTextEvent](../types/TsgcEditorKeyboardTextEvent.md) | `__property TsgcEditorKeyboardTextEvent OnKeyText;` |
| `OnEnterKey: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnterKey;` |
| `OnHide: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnHide;` |
| `OnLayoutChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnLayoutChange;` |

## Methods

Delphi

```pascal
function PressKey(aIndex: Integer): Boolean;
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
bool __fastcall PressKey(int aIndex);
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

