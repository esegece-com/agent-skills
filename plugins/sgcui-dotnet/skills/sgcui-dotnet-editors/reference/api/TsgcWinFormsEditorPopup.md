# TsgcWinFormsEditorPopup

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.WinForms
host: WinForms

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWinFormsCustomEditor Editor { get; }` | `TsgcWinFormsCustomEditor` |
| `bool IsOpen { get; }` | `bool` |
| `TsgcEditorModel Model { get; set; }` | [TsgcEditorModel](../types/TsgcEditorModel.md) |
| `int PPI { get; }` | `int` |
| `TsgcWinFormsEditorPopupView View { get; }` | `TsgcWinFormsEditorPopupView` |

## Methods

| Method | Returns |
| --- | --- |
| `void ClosePopup()` | `void` |
| `void Popup(Rectangle aAnchor, int aWidth, int aHeight, int aPPI)` | `void` |
| `bool PreProcessMessage(ref Message msg)` | `bool` |

