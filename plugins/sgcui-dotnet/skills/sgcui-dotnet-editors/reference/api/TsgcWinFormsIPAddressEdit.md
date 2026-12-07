# TsgcWinFormsIPAddressEdit

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.WinForms
host: WinForms
delphi: TsgcVCLIPAddressEdit, TsgcFMXIPAddressEdit (unit sgcEditors_VCL_IPAddress)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `string Address { get; set; }` | `string` |
| `uint FrameCount { get; }` | `uint` |
| `bool IsValid { get; }` | `bool` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcIPAddressMode Mode { get; set; }` | [TsgcIPAddressMode](../types/TsgcIPAddressMode.md) |
| `TsgcEditorsIPAddress Model { get; }` | [TsgcEditorsIPAddress](../types/TsgcEditorsIPAddress.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool Required { get; set; }` | `bool` |
| `bool TabStop { get; set; }` | `bool` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Events

| Event | Handler |
| --- | --- |
| `AddressChanged` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `int GetOctet(int aIndex)` | `int` |
| `double GetScale()` | `double` |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SetOctet(int aIndex, int aValue)` | `void` |

