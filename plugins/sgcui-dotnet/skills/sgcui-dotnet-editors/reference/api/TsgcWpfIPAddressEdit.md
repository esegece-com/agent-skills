# TsgcWpfIPAddressEdit

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Wpf
host: Wpf
delphi: TsgcVCLIPAddressEdit, TsgcFMXIPAddressEdit (unit sgcEditors_VCL_IPAddress)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfIPAddressEdit x:Name="WpfIPAddressEdit1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AddressProperty` | `string` | `TsgcWpfIPAddressEdit` |
| `ModeProperty` | `TsgcIPAddressMode` | `TsgcWpfIPAddressEdit` |
| `ReadOnlyProperty` | `bool` | `TsgcWpfIPAddressEdit` |
| `RequiredProperty` | `bool` | `TsgcWpfIPAddressEdit` |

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
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `int GetOctet(int aIndex)` | `int` |
| `double GetScale()` | `double` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SetOctet(int aIndex, int aValue)` | `void` |

