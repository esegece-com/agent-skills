# TsgcCodeBuffer

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcCodeEncoding Encoding { get; set; }` | [TsgcCodeEncoding](TsgcCodeEncoding.md) |
| `string this[int aIndex] { get; set; }` | `string` |
| `TsgcCodeLineEnding LineEnding { get; set; }` | [TsgcCodeLineEnding](TsgcCodeLineEnding.md) |
| `bool Modified { get; }` | `bool` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcCodeLinesChangeEvent OnLinesChange { get; set; }` | `TsgcCodeLinesChangeEvent` |
| `TsgcCodeUndo Undo { get; }` | `TsgcCodeUndo` |
| `uint Version { get; }` | `uint` |

## Methods

| Method | Returns |
| --- | --- |
| `void BeginUpdate()` | `void` |
| `TsgcCodePos ClampPos(TsgcCodePos aPos)` | [TsgcCodePos](TsgcCodePos.md) |
| `void Clear()` | `void` |
| `void Dispose()` | `void` |
| `void EndUpdate()` | `void` |
| `string GetRangeText(TsgcCodeRange aRange)` | `string` |
| `string GetText()` | `string` |
| `TsgcCodeLine LineData(int aIndex)` | `TsgcCodeLine` |
| `int LineLength(int aIndex)` | `int` |
| `void LoadFromFile(string aFileName)` | `void` |
| `void LoadFromStream(Stream aStream)` | `void` |
| `TsgcCodePos OffsetToPos(int aOffset)` | [TsgcCodePos](TsgcCodePos.md) |
| `int PosToOffset(TsgcCodePos aPos)` | `int` |
| `TsgcCodePos Replace(TsgcCodeRange aRange, string aText)` | [TsgcCodePos](TsgcCodePos.md) |
| `void ReplaceLineTexts(int[] aIndexes, string[] aTexts)` | `void` |
| `void SaveToFile(string aFileName)` | `void` |
| `void SaveToStream(Stream aStream)` | `void` |
| `void SetSavePoint()` | `void` |
| `void SetText(string aText)` | `void` |
| `int TextLength()` | `int` |

