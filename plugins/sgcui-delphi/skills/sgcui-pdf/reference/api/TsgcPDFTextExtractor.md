# TsgcPDFTextExtractor

unit: sgcPDF_TextExtract

Add `sgcPDF_TextExtract` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `IncludeAnnotations: Boolean` | `Boolean` | `__property bool IncludeAnnotations;` |

## Methods

Delphi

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

C++Builder

```cpp
void __fastcall Extract();
TsgcPDFWideString __fastcall GetText();
TsgcPDFWideString __fastcall GetTextWithPositions();
int __fastcall GetFragmentCount();
TsgcPDFTextFragment __fastcall GetFragment(int AIndex);
bool __fastcall FindText(const TsgcPDFWideString ASearchText, bool ACaseSensitive = False);
int __fastcall GetCharCount();
TsgcPDFTextChar __fastcall GetChar(int AIndex);
int __fastcall GetLineCount();
TsgcPDFTextLine __fastcall GetLine(int AIndex);
int __fastcall GetWordCount();
TsgcPDFTextWord __fastcall GetWord(int AIndex);
TsgcPDFWideString __fastcall GetCharsText();
int __fastcall CharAt(double AX, double AY, double ATolerance = 0);
```

