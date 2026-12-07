# TsgcFMXKeyboardPopup

unit: sgcEditors_FMX_Keyboard

Add `sgcEditors_FMX_Keyboard` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Model: TsgcKeyboardModel (read-only)` | [TsgcKeyboardModel](../types/TsgcKeyboardModel.md) | `__property TsgcKeyboardModel * Model /* read-only */;` |
| `Keyboard: TsgcFMXKeyboard (read-only)` | [TsgcFMXKeyboard](../types/TsgcFMXKeyboard.md) | `__property TsgcFMXKeyboard * Keyboard /* read-only */;` |
| `Target: TControl (read-only)` | `TControl` | `__property TControl * Target /* read-only */;` |
| `Associate: TControl` | `TControl` | `__property TControl * Associate;` |
| `Layout: string` | `string` | `__property UnicodeString Layout;` |
| `Layouts: TStrings` | `TStrings` | `__property TStrings * Layouts;` |
| `KeySize: Integer` | `Integer` | `__property int KeySize;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `ShowLayoutKey: Boolean` | `Boolean` | `__property bool ShowLayoutKey;` |
| `ShowHideKey: Boolean` | `Boolean` | `__property bool ShowHideKey;` |
| `ShowNumericKey: Boolean` | `Boolean` | `__property bool ShowNumericKey;` |
| `AutoPopup: Boolean` | `Boolean` | `__property bool AutoPopup;` |
| `AutoPopupAll: Boolean` | `Boolean` | `__property bool AutoPopupAll;` |
| `PopupPosition: TsgcFMXKeyboardPopupPosition` | [TsgcFMXKeyboardPopupPosition](../types/TsgcFMXKeyboardPopupPosition.md) | `__property TsgcFMXKeyboardPopupPosition PopupPosition;` |
| `CloseOnEnter: Boolean` | `Boolean` | `__property bool CloseOnEnter;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnKeyText: TsgcFMXKeyboardTextEvent` | [TsgcFMXKeyboardTextEvent](../types/TsgcFMXKeyboardTextEvent.md) | `__property TsgcFMXKeyboardTextEvent OnKeyText;` |
| `OnEnterKey: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnterKey;` |
| `OnHide: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnHide;` |
| `OnLayoutChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnLayoutChange;` |
| `OnPopup: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnPopup;` |
| `OnCloseUp: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnCloseUp;` |

## Methods

Delphi

```pascal
procedure Popup(aControl: TControl = nil);
procedure ClosePopup;
function IsOpen: Boolean;
```

C++Builder

```cpp
void __fastcall Popup(TControl * aControl = nil);
void __fastcall ClosePopup();
bool __fastcall IsOpen();
```

