# TsgcPDFTextExtractor

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF
host: none (model, shared by every host)
delphi: TsgcPDFTextExtractor (unit sgcPDF_TextExtract)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

### Example

```csharp
static void PrintTextPositions(string AFileName)
{
  using (TsgcPDFDocument oPDF = new TsgcPDFDocument())
  {
    oPDF.LoadFromFile(AFileName);
    using (TsgcPDFTextExtractor oExtractor = new TsgcPDFTextExtractor(oPDF.Parser,
      oPDF.GetPage(0).PageDict))
    {
      oExtractor.Extract();
      for (int i = 0; i < oExtractor.GetFragmentCount(); i++)
      {
        TsgcPDFTextFragment oFragment = oExtractor.GetFragment(i);
        Console.WriteLine(string.Format("{0:0.0}, {1:0.0}  {2}  ({3} {4:0.0} pt)", oFragment.X,
          oFragment.Y, oFragment.Text, oFragment.FontName, oFragment.FontSize));
      }
    }
  }
}
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool IncludeAnnotations { get; set; }` | `bool` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `int CharAt(double AX, double AY, double ATolerance)` | `int` | |
| `void Extract()` | `void` | Parses the page content. Call it before the other methods. |
| `bool FindText(string ASearchText, bool ACaseSensitive)` | `bool` | Searches the page text. |
| `TsgcPDFTextChar GetChar(int AIndex)` | [TsgcPDFTextChar](../types/TsgcPDFTextChar.md) | |
| `int GetCharCount()` | `int` | |
| `string GetCharsText()` | `string` | |
| `TsgcPDFTextFragment GetFragment(int AIndex)` | [TsgcPDFTextFragment](../types/TsgcPDFTextFragment.md) | A fragment: Text, X, Y, FontSize, FontName and Width. |
| `int GetFragmentCount()` | `int` | Number of fragments. |
| `TsgcPDFTextRange GetLine(int AIndex)` | [TsgcPDFTextRange](../types/TsgcPDFTextRange.md) | |
| `int GetLineCount()` | `int` | |
| `string GetText()` | `string` | The page text in reading order, one line per text line. |
| `string GetTextWithPositions()` | `string` | The text with the coordinates of every fragment. |
| `TsgcPDFTextRange GetWord(int AIndex)` | [TsgcPDFTextRange](../types/TsgcPDFTextRange.md) | |
| `int GetWordCount()` | `int` | |

