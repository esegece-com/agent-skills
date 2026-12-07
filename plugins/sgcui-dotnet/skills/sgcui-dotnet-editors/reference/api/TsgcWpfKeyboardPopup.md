# TsgcWpfKeyboardPopup

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Wpf
host: Wpf
delphi: TsgcVCLKeyboardPopup, TsgcFMXKeyboardPopup (unit sgcEditors_VCL_Keyboard)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `FrameworkElement Associate { get; set; }` | `FrameworkElement` |
| `bool AutoPopup { get; set; }` | `bool` |
| `bool AutoPopupAll { get; set; }` | `bool` |
| `bool CloseOnEnter { get; set; }` | `bool` |
| `bool IsOpen { get; }` | `bool` |
| `int KeySize { get; set; }` | `int` |
| `TsgcWpfKeyboard Keyboard { get; }` | `TsgcWpfKeyboard` |
| `string Layout { get; set; }` | `string` |
| `IList<string> Layouts { get; set; }` | `IList<string>` |
| `TsgcKeyboardModel Model { get; }` | [TsgcKeyboardModel](../types/TsgcKeyboardModel.md) |
| `TsgcUINotifyEvent OnCloseUp { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnEnterKey { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnHide { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcWpfKeyboardTextEvent OnKeyText { get; set; }` | [TsgcWpfKeyboardTextEvent](../types/TsgcWpfKeyboardTextEvent.md) |
| `TsgcUINotifyEvent OnLayoutChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnPopup { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcKeyboardPopupPosition PopupPosition { get; set; }` | [TsgcKeyboardPopupPosition](../types/TsgcKeyboardPopupPosition.md) |
| `bool ShowHideKey { get; set; }` | `bool` |
| `bool ShowLayoutKey { get; set; }` | `bool` |
| `bool ShowNumericKey { get; set; }` | `bool` |
| `FrameworkElement Target { get; }` | `FrameworkElement` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ClosePopup()` | `void` |
| `void Dispose()` | `void` |
| `void Popup(FrameworkElement aControl)` | `void` |

