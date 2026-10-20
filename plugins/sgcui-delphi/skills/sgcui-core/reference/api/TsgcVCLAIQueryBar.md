# TsgcVCLAIQueryBar

unit: sgcUICore_AI_VCL

Add `sgcUICore_AI_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Text: string` | `string` | `__property UnicodeString Text;` |
| `Explanation: string (read-only)` | `string` | `__property UnicodeString Explanation /* read-only */;` |
| `Busy: Boolean (read-only)` | `Boolean` | `__property bool Busy /* read-only */;` |
| `Recent: TStrings (read-only)` | `TStrings` | `__property TStrings * Recent /* read-only */;` |
| `Edit: TComboBox (read-only)` | `TComboBox` | `__property TComboBox * Edit /* read-only */;` |
| `Target: TComponent` | `TComponent` | `__property TComponent * Target;` |
| `TextPrompt: string` | `string` | `__property UnicodeString TextPrompt;` |
| `AskCaption: string` | `string` | `__property UnicodeString AskCaption;` |
| `CancelCaption: string` | `string` | `__property UnicodeString CancelCaption;` |
| `UndoCaption: string` | `string` | `__property UnicodeString UndoCaption;` |
| `ShowExplanation: Boolean` | `Boolean` | `__property bool ShowExplanation;` |
| `ShowSuggestions: Boolean` | `Boolean` | `__property bool ShowSuggestions;` |
| `Suggestions: TStrings` | `TStrings` | `__property TStrings * Suggestions;` |
| `MaxRecent: Integer` | `Integer` | `__property int MaxRecent;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Font: TFont` | `TFont` | `__property TFont * Font;` |
| `ParentFont: Boolean` | `Boolean` | `__property bool ParentFont;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnBeforeAsk: TsgcUIAIBeforeAskEvent` | [TsgcUIAIBeforeAskEvent](../types/TsgcUIAIBeforeAskEvent.md) | `__property TsgcUIAIBeforeAskEvent OnBeforeAsk;` |
| `OnAnswered: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAnswered;` |
| `OnError: TsgcUIAIErrorEvent` | [TsgcUIAIErrorEvent](../types/TsgcUIAIErrorEvent.md) | `__property TsgcUIAIErrorEvent OnError;` |

## Methods

Delphi

```pascal
procedure UpdateTexts;
procedure SetBounds(ALeft, ATop, aWidth, aHeight: Integer);
function Ask: Boolean;
procedure Cancel;
procedure Undo;
procedure Clear;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall UpdateTexts();
void __fastcall SetBounds(int ALeft, int ATop, int aWidth, int aHeight);
bool __fastcall Ask();
void __fastcall Cancel();
void __fastcall Undo();
void __fastcall Clear();
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

