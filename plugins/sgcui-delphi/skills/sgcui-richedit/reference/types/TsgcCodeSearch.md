# TsgcCodeSearch

kind: class
unit: sgcRichEdit_Code_Search

## Properties

| Delphi | Type |
| --- | --- |
| `Buffer: TsgcCodeBuffer (read-only)` | `TsgcCodeBuffer` |
| `Pattern: TsgcCodeString (read-only)` | `TsgcCodeString` |
| `Options: TsgcCodeFindOptions (read-only)` | `TsgcCodeFindOptions` |
| `ErrorText: string (read-only)` | `string` |
| `Scope: TsgcCodeRange` | `TsgcCodeRange` |
| `WordChars: TsgcCodeHighlighter` | `TsgcCodeHighlighter` |
| `Wrapped: Boolean (read-only)` | `Boolean` |

## Methods

```pascal
function SetPattern(const aText: TsgcCodeString; aOptions: TsgcCodeFindOptions): Boolean;
function FindFrom(const aPos: TsgcCodePos; aBackward: Boolean; out aMatch: TsgcCodeMatch): Boolean;
function MatchesInLine(aLine: Integer; var aMatches: TsgcCodeMatchArray): Integer;
function CountAll(aBudgetMs: Integer; out aDone: Boolean): Integer;
function IndexOfMatch(const aMatch: TsgcCodeMatch): Integer;
function ReplaceAll(const aReplace: TsgcCodeString; const aSelBefore: TsgcCodeSelection): Integer;
```

