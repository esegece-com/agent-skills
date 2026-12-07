# TsgcPDFTextExtractor

unit: sgcPDF_TextExtract

Add `sgcPDF_TextExtract` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPDF_TextExtract

Extracts the text of one page, keeping the position, font name, font size and width of each text fragment. It decodes standard encodings, font Differences, ToUnicode maps and CID fonts, so text written with TrueType and CJK fonts is returned as Unicode.

### Constructors

| Constructor | Description |
| --- | --- |
| Create(AParser: TsgcPDFParser; APageDict: TsgcPDFDictionary) | Prepares extraction of one page. Pass TsgcPDFDocument.Parser and TsgcPDFPage.PageDict of a loaded document. |
| Create(AOwner: TComponent) | Component constructor, used by the IDE. Use the constructor above to extract text in code. |

### Helper Functions

| Function | Description |
| --- | --- |
| sgcPDFExtractPageText(AParser: TsgcPDFParser; APageIndex: Integer): WideString | Text of one page. |
| sgcPDFExtractAllText(AParser: TsgcPDFParser): WideString | Text of all pages. |
| sgcPDFFindText(AParser: TsgcPDFParser; APageIndex: Integer; const AText: WideString): Boolean | Searches one page. |

A TsgcPDFParser used directly must be loaded and then parsed: call `LoadFromFile` and then `Parse`.

**Events**

TsgcPDFTextExtractor has no events.

### Example

```pascal
procedure PrintTextPositions(const AFileName: string);
var
  oPDF: TsgcPDFDocument;
  oExtractor: TsgcPDFTextExtractor;
  oFragment: TsgcPDFTextFragment;
  i: Integer;
begin
  oPDF := TsgcPDFDocument.Create;
  try
    oPDF.LoadFromFile(AFileName);
    oExtractor := TsgcPDFTextExtractor.Create(oPDF.Parser,
      oPDF.Pages[0].PageDict);
    try
      oExtractor.Extract;
      for i := 0 to oExtractor.GetFragmentCount - 1 do
      begin
        oFragment := oExtractor.GetFragment(i);
        WriteLn(Format('%.1f, %.1f  %s  (%s %.1f pt)', [oFragment.X, oFragment.Y,
          string(oFragment.Text), string(oFragment.FontName), oFragment.FontSize]));
      end;
    finally
      oExtractor.Free;
    end;
  finally
    oPDF.Free;
  end;
end;
```

```cpp
void PrintTextPositions(const String AFileName)
{
  TsgcPDFDocument *oPDF = new TsgcPDFDocument();
  try
  {
    oPDF->LoadFromFile(AFileName);
    TsgcPDFTextExtractor *oExtractor = new TsgcPDFTextExtractor(oPDF->Parser,
      oPDF->Pages[0]->PageDict);
    try
    {
      oExtractor->Extract();
      for (int i = 0; i < oExtractor->GetFragmentCount(); i++)
      {
        TsgcPDFTextFragment oFragment = oExtractor->GetFragment(i);
        std::wcout << String().sprintf(L"%.1f, %.1f  %s  (%s %.1f pt)", oFragment.X,
          oFragment.Y, String(oFragment.Text).c_str(), String(oFragment.FontName).c_str(),
          oFragment.FontSize).c_str() << std::endl;
      }
    }
    __finally
    {
      delete oExtractor;
    }
  }
  __finally
  {
    delete oPDF;
  }
}
```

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

| Methods | Description |
| --- | --- |
| `Extract` | Parses the page content. Call it before the other methods. |
| `GetText` | The page text in reading order, one line per text line. |
| `GetTextWithPositions` | The text with the coordinates of every fragment. |
| `GetFragmentCount` | Number of fragments. |
| `GetFragment` | A fragment: Text, X, Y, FontSize, FontName and Width. |
| `FindText` | Searches the page text. |

## Method details

### Extract

Parses the page content. Call it before the other methods.

```pascal
procedure Extract;
```

```cpp
void __fastcall Extract();
```

### GetText

The page text in reading order, one line per text line.

```pascal
function GetText: TsgcPDFWideString;
```

```cpp
TsgcPDFWideString __fastcall GetText();
```

### GetTextWithPositions

The text with the coordinates of every fragment.

```pascal
function GetTextWithPositions: TsgcPDFWideString;
```

```cpp
TsgcPDFWideString __fastcall GetTextWithPositions();
```

### GetFragmentCount

Number of fragments.

```pascal
function GetFragmentCount: Integer;
```

```cpp
int __fastcall GetFragmentCount();
```

### GetFragment

A fragment: Text, X, Y, FontSize, FontName and Width.

```pascal
function GetFragment(AIndex: Integer): TsgcPDFTextFragment;
```

```cpp
TsgcPDFTextFragment __fastcall GetFragment(int AIndex);
```

### FindText

Searches the page text.

```pascal
function FindText(const ASearchText: TsgcPDFWideString; ACaseSensitive: Boolean = False): Boolean;
```

```cpp
bool __fastcall FindText(const TsgcPDFWideString ASearchText, bool ACaseSensitive = False);
```

