# TsgcCodeHighlightEngine

kind: class
unit: sgcRichEdit_Code_Highlighter

## Properties

| Delphi | Type |
| --- | --- |
| `Buffer: TsgcCodeBuffer (read-only)` | [TsgcCodeBuffer](./TsgcCodeBuffer.md) |
| `Highlighter: TsgcCodeHighlighter` | [TsgcCodeHighlighter](./TsgcCodeHighlighter.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnStatesChanged: TsgcCodeLinesChangeEvent` | [TsgcCodeLinesChangeEvent](./TsgcCodeLinesChangeEvent.md) |

## Methods

```pascal
procedure LinesChanged(aFirst, aOldCount, aNewCount: Integer);
function RescanFrom(aLine, aMaxLines: Integer): Integer;
function ScanSlice(aBudgetMs: Integer): Boolean;
procedure EnsureState(aLine: Integer);
procedure TokenizeLine(aLine: Integer; aTokens: TsgcCodeTokenList);
function ValidLines: Integer;
function Complete: Boolean;
```

