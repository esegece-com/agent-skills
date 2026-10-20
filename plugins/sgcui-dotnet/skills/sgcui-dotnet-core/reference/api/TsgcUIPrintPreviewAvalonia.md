# TsgcUIPrintPreviewAvalonia

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.Avalonia
host: Avalonia

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcUIPrintPreviewAvalonia x:Name="UIPrintPreviewAvalonia1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `TsgcUIPDFOptions PDFOptions { get; set; }` | [TsgcUIPDFOptions](../types/TsgcUIPDFOptions.md) |
| `int PageCount { get; }` | `int` |
| `int PageIndex { get; set; }` | `int` |
| `TsgcUIPageSettings Settings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) |
| `bool ShowToolbar { get; set; }` | `bool` |
| `TsgcUIPageSource Source { get; }` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) |
| `int Zoom { get; set; }` | `int` |
| `TsgcUIPrintZoomMode ZoomMode { get; set; }` | [TsgcUIPrintZoomMode](../types/TsgcUIPrintZoomMode.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnPageChange` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `void ExportPDF()` | `void` |
| `void FirstPage()` | `void` |
| `void LastPage()` | `void` |
| `void NextPage()` | `void` |
| `bool PageSetup()` | `bool` |
| `void Print()` | `void` |
| `void PriorPage()` | `void` |
| `void SetSource(TsgcUIPageSource aSource)` | `void` |

