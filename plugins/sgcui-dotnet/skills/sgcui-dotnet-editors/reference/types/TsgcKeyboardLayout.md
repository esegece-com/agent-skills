# TsgcKeyboardLayout

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `string DeadKeys { get; }` | `string` |
| `string DisplayName { get; set; }` | `string` |
| `string Name { get; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `bool HasAltGr()` | `bool` |
| `bool IsDeadKey(string aText)` | `bool` |
| `int KeyCount(int aRow)` | `int` |
| `string KeyOutput(int aRow, int aIndex, TsgcKeyboardLevel aLevel)` | `string` |
| `void SetRows(string[] aRows, string aDeadKeys)` | `void` |

