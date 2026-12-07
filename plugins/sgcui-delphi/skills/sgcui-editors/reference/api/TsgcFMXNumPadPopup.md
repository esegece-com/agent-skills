# TsgcFMXNumPadPopup

unit: sgcEditors_FMX_NumPad

Add `sgcEditors_FMX_NumPad` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Model: TsgcNumPadModel (read-only)` | [TsgcNumPadModel](../types/TsgcNumPadModel.md) | `__property TsgcNumPadModel * Model /* read-only */;` |
| `Pad: TsgcFMXNumPad (read-only)` | [TsgcFMXNumPad](../types/TsgcFMXNumPad.md) | `__property TsgcFMXNumPad * Pad /* read-only */;` |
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
| `AutoPopup: Boolean` | `Boolean` | `__property bool AutoPopup;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnCommit: TsgcFMXNumPadCommitEvent` | [TsgcFMXNumPadCommitEvent](../types/TsgcFMXNumPadCommitEvent.md) | `__property TsgcFMXNumPadCommitEvent OnCommit;` |
| `OnCancel: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnCancel;` |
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

