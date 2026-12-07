# TsgcCodeFindController

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `TsgcCodeEditController Editor { get; }` | [TsgcCodeEditController](TsgcCodeEditController.md) |
| `string FindText { get; set; }` | `string` |
| `List<string> History { get; }` | `List<string>` |
| `int MatchCount { get; }` | `int` |
| `int MatchIndex { get; }` | `int` |
| `TsgcCodeFindBarMode Mode { get; }` | [TsgcCodeFindBarMode](TsgcCodeFindBarMode.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcCodeFindOptions Options { get; set; }` | [TsgcCodeFindOptions](TsgcCodeFindOptions.md) |
| `string ReplaceText { get; set; }` | `string` |
| `bool Visible { get; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void Close()` | `void` |
| `bool FindNext()` | `bool` |
| `bool FindPrevious()` | `bool` |
| `bool GoToLine(string aText)` | `bool` |
| `int ReplaceAll()` | `int` |
| `bool ReplaceCurrent()` | `bool` |
| `void Show(TsgcCodeFindBarMode aMode)` | `void` |
| `string StatusText()` | `string` |
| `bool Tick(uint aNowMs)` | `bool` |

