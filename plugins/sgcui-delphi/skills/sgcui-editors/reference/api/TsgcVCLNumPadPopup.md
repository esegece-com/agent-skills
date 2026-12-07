# TsgcVCLNumPadPopup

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
| `AutoPopup: Boolean` | `Boolean` | `__property bool AutoPopup;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnCommit: TsgcEditorNumPadCommitEvent` | [TsgcEditorNumPadCommitEvent](../types/TsgcEditorNumPadCommitEvent.md) | `__property TsgcEditorNumPadCommitEvent OnCommit;` |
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

