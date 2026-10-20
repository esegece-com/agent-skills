# TsgcPDFTextExtractor

kind: class
unit: sgcPDF_TextExtract

## Properties

| Delphi | Type |
| --- | --- |
| `IncludeAnnotations: Boolean` | `Boolean` |

## Methods

```pascal
procedure Extract;
function GetText: TsgcPDFWideString;
function GetTextWithPositions: TsgcPDFWideString;
function GetFragmentCount: Integer;
function GetFragment(AIndex: Integer): TsgcPDFTextFragment;
function FindText(const ASearchText: TsgcPDFWideString; ACaseSensitive: Boolean = False): Boolean;
function GetCharCount: Integer;
function GetChar(AIndex: Integer): TsgcPDFTextChar;
function GetLineCount: Integer;
function GetLine(AIndex: Integer): TsgcPDFTextLine;
function GetWordCount: Integer;
function GetWord(AIndex: Integer): TsgcPDFTextWord;
function GetCharsText: TsgcPDFWideString;
function CharAt(AX, AY: Double; ATolerance: Double = 0): Integer;
```

