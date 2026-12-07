# TsgcTaskDialogController

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `TsgcTaskDialogCloseReason CloseReason { get; }` | [TsgcTaskDialogCloseReason](TsgcTaskDialogCloseReason.md) |
| `bool Closed { get; }` | `bool` |
| `bool Expanded { get; }` | `bool` |
| `TsgcTaskDialogHit Focus { get; }` | [TsgcTaskDialogHit](TsgcTaskDialogHit.md) |
| `IsgcTaskDialogHost Host { get; }` | [IsgcTaskDialogHost](IsgcTaskDialogHost.md) |
| `TsgcTaskDialogHit Hot { get; }` | [TsgcTaskDialogHit](TsgcTaskDialogHit.md) |
| `TsgcTaskDialogLayout Layout { get; }` | [TsgcTaskDialogLayout](TsgcTaskDialogLayout.md) |
| `double MarqueePhase { get; }` | `double` |
| `int ModalResult { get; }` | `int` |
| `TsgcTaskDialogModel Model { get; }` | [TsgcTaskDialogModel](TsgcTaskDialogModel.md) |
| `TsgcTaskDialogButtonEvent OnButtonClicked { get; set; }` | [TsgcTaskDialogButtonEvent](TsgcTaskDialogButtonEvent.md) |
| `TsgcTaskDialogCloseEvent OnClose { get; set; }` | [TsgcTaskDialogCloseEvent](TsgcTaskDialogCloseEvent.md) |
| `TsgcTaskDialogCheckEvent OnExpanded { get; set; }` | [TsgcTaskDialogCheckEvent](TsgcTaskDialogCheckEvent.md) |
| `TsgcUINotifyEvent OnHelp { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcTaskDialogIndexEvent OnRadioClicked { get; set; }` | [TsgcTaskDialogIndexEvent](TsgcTaskDialogIndexEvent.md) |
| `TsgcTaskDialogCheckEvent OnVerificationClicked { get; set; }` | [TsgcTaskDialogCheckEvent](TsgcTaskDialogCheckEvent.md) |
| `TsgcTaskDialogHit Pressed { get; }` | [TsgcTaskDialogHit](TsgcTaskDialogHit.md) |
| `int RadioIndex { get; }` | `int` |
| `int Remaining { get; }` | `int` |
| `bool Showing { get; }` | `bool` |
| `bool Verified { get; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `bool AccessKey(char aChar, bool aAlt)` | `bool` |
| `void AssignLayout(TsgcTaskDialogLayout aLayout)` | `void` |
| `string ButtonCaption(int aIndex)` | `string` |
| `int ButtonCount()` | `int` |
| `TsgcTaskDialogButtonInfo Buttons(int aIndex)` | [TsgcTaskDialogButtonInfo](TsgcTaskDialogButtonInfo.md) |
| `bool Cancel()` | `bool` |
| `bool CancelModalResult(out int aModalResult)` | `bool` |
| `void ClickButton(int aModalResult)` | `void` |
| `void ClickRadio(int aIndex)` | `void` |
| `void Close(int aModalResult, TsgcTaskDialogCloseReason aReason)` | `void` |
| `string CopyText()` | `string` |
| `int DefaultButtonIndex()` | `int` |
| `string DetailsCaption()` | `string` |
| `void Dispose()` | `void` |
| `TsgcTaskDialogHit HitTest(int X, int Y)` | [TsgcTaskDialogHit](TsgcTaskDialogHit.md) |
| `bool KeyDown(TsgcTaskDialogKey aKey, TsgcNavigationTabShiftState aShift)` | `bool` |
| `void PointerDown(int X, int Y)` | `void` |
| `void PointerLeave()` | `void` |
| `void PointerMove(int X, int Y)` | `void` |
| `void PointerUp(int X, int Y)` | `void` |
| `void Reset()` | `void` |
| `void Started(uint aNowMs)` | `void` |
| `void Tick(uint aNowMs)` | `void` |
| `void ToggleExpanded()` | `void` |
| `void ToggleVerification()` | `void` |
| `string WindowCaption()` | `string` |

