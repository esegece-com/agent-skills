# TsgcTaskDialogController

kind: class
unit: sgcNavigation_Dialog

## Properties

| Delphi | Type |
| --- | --- |
| `Buttons[aIndex: Integer]: TsgcTaskDialogButtonInfo (read-only)` | [TsgcTaskDialogButtonInfo](./TsgcTaskDialogButtonInfo.md) |
| `Model: TsgcTaskDialogModel (read-only)` | [TsgcTaskDialogModel](./TsgcTaskDialogModel.md) |
| `Layout: TsgcTaskDialogLayout (read-only)` | [TsgcTaskDialogLayout](./TsgcTaskDialogLayout.md) |
| `Focus: TsgcTaskDialogHit` | [TsgcTaskDialogHit](./TsgcTaskDialogHit.md) |
| `Hot: TsgcTaskDialogHit (read-only)` | [TsgcTaskDialogHit](./TsgcTaskDialogHit.md) |
| `Pressed: TsgcTaskDialogHit (read-only)` | [TsgcTaskDialogHit](./TsgcTaskDialogHit.md) |
| `RadioIndex: Integer (read-only)` | `Integer` |
| `Verified: Boolean (read-only)` | `Boolean` |
| `Expanded: Boolean (read-only)` | `Boolean` |
| `Remaining: Integer (read-only)` | `Integer` |
| `MarqueePhase: Double (read-only)` | `Double` |
| `Showing: Boolean (read-only)` | `Boolean` |
| `Closed: Boolean (read-only)` | `Boolean` |
| `ModalResult: Integer (read-only)` | `Integer` |
| `CloseReason: TsgcTaskDialogCloseReason (read-only)` | [TsgcTaskDialogCloseReason](./TsgcTaskDialogCloseReason.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnButtonClicked: TsgcTaskDialogButtonEvent` | [TsgcTaskDialogButtonEvent](./TsgcTaskDialogButtonEvent.md) |
| `OnRadioClicked: TsgcTaskDialogIndexEvent` | [TsgcTaskDialogIndexEvent](./TsgcTaskDialogIndexEvent.md) |
| `OnVerificationClicked: TsgcTaskDialogCheckEvent` | [TsgcTaskDialogCheckEvent](./TsgcTaskDialogCheckEvent.md) |
| `OnExpanded: TsgcTaskDialogCheckEvent` | [TsgcTaskDialogCheckEvent](./TsgcTaskDialogCheckEvent.md) |
| `OnHelp: TNotifyEvent` | `TNotifyEvent` |
| `OnClose: TsgcTaskDialogCloseEvent` | [TsgcTaskDialogCloseEvent](./TsgcTaskDialogCloseEvent.md) |

## Methods

```pascal
procedure Started(aNowMs: Cardinal);
procedure Tick(aNowMs: Cardinal);
procedure PointerMove(X, Y: Integer);
procedure PointerDown(X, Y: Integer);
procedure PointerUp(X, Y: Integer);
procedure PointerLeave;
function KeyDown(aKey: TsgcTaskDialogKey; aShift: TShiftState): Boolean;
function AccessKey(aChar: Char; aAlt: Boolean): Boolean;
procedure ClickButton(aModalResult: Integer);
procedure ClickRadio(aIndex: Integer);
procedure ToggleVerification;
procedure ToggleExpanded;
function Cancel: Boolean;
procedure Close(aModalResult: Integer; aReason: TsgcTaskDialogCloseReason = ndrCode);
function HitTest(X, Y: Integer): TsgcTaskDialogHit;
function CopyText: string;
function WindowCaption: string;
function ButtonCount: Integer;
function DefaultButtonIndex: Integer;
function CancelModalResult(out aModalResult: Integer): Boolean;
procedure AssignLayout(const aLayout: TsgcTaskDialogLayout);
```

