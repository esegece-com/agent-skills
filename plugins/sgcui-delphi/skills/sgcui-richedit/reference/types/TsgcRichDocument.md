# TsgcRichDocument

kind: class
unit: sgcRichEdit_Model

## Overview

**Unit:** sgcRichEdit_Model. **Package:** sgcRichEdit (runtime). **.NET:** namespace esegece.sgcRichEdit, package esegece.sgcRichEdit.

The framework neutral document model of sgcRichEdit, a `TPersistent` that depends only on the RTL and sgcUICore. Every rich edit control shows one TsgcRichDocument (its Document property), and you can also create a document without a control to load, convert and save files on a server or in a console application.

The document owns the root block container, the style sheet, the lists, the interned character and paragraph formats, the image pool (original bytes, pixel size and a decoded cache), the link pool (URL, title, target), the document properties and the page settings. The blocks are paragraphs (TsgcRichParagraph), tables (TsgcRichTable) and page breaks (TsgcRichPageBreak). A paragraph holds its Text and the Runs that format it; an image is one inline object in the text of a paragraph. See Document Model.

### Load and save without a control

The unit sgcRichEdit_Formats loads and saves a document through the format registry. The load functions return the format that was read.

| Function | Returns | Description |
| --- | --- | --- |
| sgcRichLoadFromFile(aDocument; const aFileName: string; aFormat = refAuto) | TsgcRichEditFormat | Loads a file. |
| sgcRichLoadFromStream(aDocument; aStream: TStream; aFormat = refAuto) | TsgcRichEditFormat | Loads a stream. |
| sgcRichLoadFromString(aDocument; const aText: TsgcRichString; aFormat = refAuto) | TsgcRichEditFormat | Loads a string. |
| sgcRichSaveToFile(aDocument; const aFileName: string; aFormat = refAuto) | — | Saves to a file; refAuto takes the format from the extension. |
| sgcRichSaveToStream(aDocument; aStream: TStream; aFormat = refJSON) | — | Saves to a stream. |
| sgcRichSaveToString(aDocument; aFormat = refJSON) | TsgcRichString | Saves to a string. |

The formats are refAuto, refJSON, refHTML, refMarkdown, refRTF, refText, refDOCX and refPDF; link the units of the formats you use. See Formats.

### Editing rules

- Inside a control, change the document through the control (commands, Controller.Ops), so the change is one undo step and the layout follows it.
- After you change the Document of a control directly, call DocumentChanged on the control.
- The Clear of a control leaves one empty paragraph; TsgcRichDocument.Clear leaves no blocks.
- In .NET the class has the same name and members; Free becomes Dispose.

### Example

```pascal
uses
  sgcRichEdit_Model, sgcRichEdit_Formats, sgcRichEdit_RTF_Reader,
  sgcRichEdit_HTML_Writer;

procedure ConvertRTFToHTML(const aSource, aTarget: string);
var
  oDoc: TsgcRichDocument;
  oPara: TsgcRichParagraph;
  vCount: Integer;
begin
  oDoc := TsgcRichDocument.Create;
  try
    sgcRichLoadFromFile(oDoc, aSource, refRTF);
    // count the paragraphs that hold text
    vCount := 0;
    oPara := oDoc.FirstParagraph;
    while oPara <> nil do
    begin
      if oPara.Text <> '' then
        Inc(vCount);
      oPara := oDoc.NextParagraph(oPara);
    end;
    WriteLn(vCount, ' paragraphs');
    sgcRichSaveToFile(oDoc, aTarget, refHTML);
  finally
    oDoc.Free;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Blocks: TsgcRichBlockContainer (read-only)` | [TsgcRichBlockContainer](./TsgcRichBlockContainer.md) | The root blocks of the document in order. |
| `Styles: TsgcRichStyleSheet (read-only)` | [TsgcRichStyleSheet](./TsgcRichStyleSheet.md) | The paragraph and character styles, with the built in styles. See Styles and Lists. |
| `Lists: TsgcRichLists (read-only)` | [TsgcRichLists](./TsgcRichLists.md) | The list definitions used by numbered and bulleted paragraphs. |
| `CharFormats: TsgcRichCharFormatPool (read-only)` | [TsgcRichCharFormatPool](./TsgcRichCharFormatPool.md) | The interned character formats. Runs hold ids of this pool. |
| `ParaFormats: TsgcRichParaFormatPool (read-only)` | [TsgcRichParaFormatPool](./TsgcRichParaFormatPool.md) | The interned paragraph formats. |
| `Images: TsgcRichImagePool (read-only)` | [TsgcRichImagePool](./TsgcRichImagePool.md) | The images of the document. See Images and Links. |
| `Links: TsgcRichLinkPool (read-only)` | [TsgcRichLinkPool](./TsgcRichLinkPool.md) | The hyperlinks of the document. |
| `Properties: TsgcRichDocumentProperties (read-only)` | [TsgcRichDocumentProperties](./TsgcRichDocumentProperties.md) | Title, Author, Subject, Keywords, Language (BCP 47), Direction (the default direction of the paragraphs) and OnChange. |
| `PageSettings: TsgcUIPageSettings (read-only)` | [TsgcUIPageSettings](./TsgcUIPageSettings.md) | The page settings used by print, preview and the PDF and PNG exports. |
| `Version: Integer (read-only)` | `Integer` | Grows on every change of the document. |
| `StructureVersion: Integer (read-only)` | `Integer` | Grows when blocks are added, removed or moved, or when the lists change. It drives the numbering pass. |

## Methods

```pascal
procedure Clear;
procedure Changed;
procedure StructureChanged;
function EffectiveParaFormat(aParagraph: TsgcRichParagraph): TsgcRichParaFormat;
function EffectiveCharFormat(aParagraph: TsgcRichParagraph; aCharFormat: Integer): TsgcRichCharFormat;
function EffectiveTableBorders(aTable: TsgcRichTable): TsgcRichTableBorders;
function FirstLeaf: TsgcRichBlock;
function LastLeaf: TsgcRichBlock;
function NextLeaf(aBlock: TsgcRichBlock): TsgcRichBlock;
function PrevLeaf(aBlock: TsgcRichBlock): TsgcRichBlock;
function FirstParagraph: TsgcRichParagraph;
function LastParagraph: TsgcRichParagraph;
function NextParagraph(aBlock: TsgcRichBlock): TsgcRichParagraph;
function PrevParagraph(aBlock: TsgcRichBlock): TsgcRichParagraph;
function BlockAtPath(const aPath: TsgcRichPath): TsgcRichBlock;
function PosOf(aBlock: TsgcRichBlock; aOffset: Integer; aAffinity: TsgcRichAffinity = rafDownstream): TsgcRichPos;
function ParagraphAt(const aPos: TsgcRichPos): TsgcRichParagraph;
function StartPos: TsgcRichPos;
function EndPos: TsgcRichPos;
function IsCaretStop(aParagraph: TsgcRichParagraph; aOffset: Integer): Boolean;
function NormalizePos(const aPos: TsgcRichPos): TsgcRichPos;
function NormalizeSelection(const aSelection: TsgcRichSelection): TsgcRichSelection;
procedure UpdateNumbering;
```

| Methods | Description |
| --- | --- |
| `Clear` | Empties the document: no blocks, the built in styles, no lists, empty pools and default properties. The page settings are kept. The caller adds the first paragraph. |
| `Changed` | Increments Version. |
| `StructureChanged` | Increments StructureVersion. |
| `EffectiveParaFormat` | The paragraph format that applies: defaults, style chain, list indents and direct format. |
| `EffectiveCharFormat` | The character format that applies to a run of the paragraph. |
| `EffectiveTableBorders` | The borders that apply to a table. |
| `FirstLeaf` | Walk the leaf blocks (paragraphs and page breaks) in document order, into tables row by row. nil at the ends. |
| `LastLeaf` | Walk the leaf blocks (paragraphs and page breaks) in document order, into tables row by row. nil at the ends. |
| `NextLeaf` | Walk the leaf blocks (paragraphs and page breaks) in document order, into tables row by row. nil at the ends. |
| `PrevLeaf` | Walk the leaf blocks (paragraphs and page breaks) in document order, into tables row by row. nil at the ends. |
| `FirstParagraph` | Walk the paragraphs in document order. |
| `LastParagraph` | Walk the paragraphs in document order. |
| `NextParagraph` | Walk the paragraphs in document order. |
| `PrevParagraph` | Walk the paragraphs in document order. |
| `BlockAtPath` | The block a path names, nil when the path does not name a block. |
| `PosOf` | A position in a block. |
| `ParagraphAt` | The paragraph of a position, nil when the path names no paragraph. |
| `StartPos` | The first and the last position of the document. |
| `EndPos` | The first and the last position of the document. |
| `IsCaretStop` | True when the caret can stand at that offset. Caret stops never split a surrogate pair, never sit before a combining mark and never touch a zero width joiner. |
| `NormalizePos` | The nearest valid caret stop. |
| `NormalizeSelection` | A selection with normalized ends; ends in two cells of one table give a cell rectangle. |
| `UpdateNumbering` | Runs the numbering pass of the lists. It also runs on demand after a structure change. |

## Method details

### Clear

Empties the document: no blocks, the built in styles, no lists, empty pools and default properties. The page settings are kept. The caller adds the first paragraph.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### Changed

Increments Version.

```pascal
procedure Changed;
```

```cpp
void __fastcall Changed();
```

### StructureChanged

Increments StructureVersion.

```pascal
procedure StructureChanged;
```

```cpp
void __fastcall StructureChanged();
```

### EffectiveParaFormat

The paragraph format that applies: defaults, style chain, list indents and direct format.

```pascal
function EffectiveParaFormat(aParagraph: TsgcRichParagraph): TsgcRichParaFormat;
```

```cpp
TsgcRichParaFormat __fastcall EffectiveParaFormat(TsgcRichParagraph * aParagraph);
```

**Returns:** TsgcRichParaFormat

### EffectiveCharFormat

The character format that applies to a run of the paragraph.

```pascal
function EffectiveCharFormat(aParagraph: TsgcRichParagraph; aCharFormat: Integer): TsgcRichCharFormat;
```

```cpp
TsgcRichCharFormat __fastcall EffectiveCharFormat(TsgcRichParagraph * aParagraph, int aCharFormat);
```

**Returns:** TsgcRichCharFormat

### EffectiveTableBorders

The borders that apply to a table.

```pascal
function EffectiveTableBorders(aTable: TsgcRichTable): TsgcRichTableBorders;
```

```cpp
TsgcRichTableBorders __fastcall EffectiveTableBorders(TsgcRichTable * aTable);
```

**Returns:** TsgcRichTableBorders

### FirstLeaf

Walk the leaf blocks (paragraphs and page breaks) in document order, into tables row by row. nil at the ends.

```pascal
function FirstLeaf: TsgcRichBlock;
```

```cpp
TsgcRichBlock * __fastcall FirstLeaf();
```

**Returns:** TsgcRichBlock

### LastLeaf

Walk the leaf blocks (paragraphs and page breaks) in document order, into tables row by row. nil at the ends.

```pascal
function LastLeaf: TsgcRichBlock;
```

```cpp
TsgcRichBlock * __fastcall LastLeaf();
```

**Returns:** TsgcRichBlock

### NextLeaf

Walk the leaf blocks (paragraphs and page breaks) in document order, into tables row by row. nil at the ends.

```pascal
function NextLeaf(aBlock: TsgcRichBlock): TsgcRichBlock;
```

```cpp
TsgcRichBlock * __fastcall NextLeaf(TsgcRichBlock * aBlock);
```

**Returns:** TsgcRichBlock

### PrevLeaf

Walk the leaf blocks (paragraphs and page breaks) in document order, into tables row by row. nil at the ends.

```pascal
function PrevLeaf(aBlock: TsgcRichBlock): TsgcRichBlock;
```

```cpp
TsgcRichBlock * __fastcall PrevLeaf(TsgcRichBlock * aBlock);
```

**Returns:** TsgcRichBlock

### FirstParagraph

Walk the paragraphs in document order.

```pascal
function FirstParagraph: TsgcRichParagraph;
```

```cpp
TsgcRichParagraph * __fastcall FirstParagraph();
```

**Returns:** TsgcRichParagraph

### LastParagraph

Walk the paragraphs in document order.

```pascal
function LastParagraph: TsgcRichParagraph;
```

```cpp
TsgcRichParagraph * __fastcall LastParagraph();
```

**Returns:** TsgcRichParagraph

### NextParagraph

Walk the paragraphs in document order.

```pascal
function NextParagraph(aBlock: TsgcRichBlock): TsgcRichParagraph;
```

```cpp
TsgcRichParagraph * __fastcall NextParagraph(TsgcRichBlock * aBlock);
```

**Returns:** TsgcRichParagraph

### PrevParagraph

Walk the paragraphs in document order.

```pascal
function PrevParagraph(aBlock: TsgcRichBlock): TsgcRichParagraph;
```

```cpp
TsgcRichParagraph * __fastcall PrevParagraph(TsgcRichBlock * aBlock);
```

**Returns:** TsgcRichParagraph

### BlockAtPath

The block a path names, nil when the path does not name a block.

```pascal
function BlockAtPath(const aPath: TsgcRichPath): TsgcRichBlock;
```

```cpp
TsgcRichBlock * __fastcall BlockAtPath(const TsgcRichPath aPath);
```

**Returns:** TsgcRichBlock

### PosOf

A position in a block.

```pascal
function PosOf(aBlock: TsgcRichBlock; aOffset: Integer; aAffinity: TsgcRichAffinity = rafDownstream): TsgcRichPos;
```

```cpp
TsgcRichPos __fastcall PosOf(TsgcRichBlock * aBlock, int aOffset, TsgcRichAffinity aAffinity = rafDownstream);
```

**Returns:** TsgcRichPos

### ParagraphAt

The paragraph of a position, nil when the path names no paragraph.

```pascal
function ParagraphAt(const aPos: TsgcRichPos): TsgcRichParagraph;
```

```cpp
TsgcRichParagraph * __fastcall ParagraphAt(const TsgcRichPos &aPos);
```

**Returns:** TsgcRichParagraph

### StartPos

The first and the last position of the document.

```pascal
function StartPos: TsgcRichPos;
```

```cpp
TsgcRichPos __fastcall StartPos();
```

**Returns:** TsgcRichPos

### EndPos

The first and the last position of the document.

```pascal
function EndPos: TsgcRichPos;
```

```cpp
TsgcRichPos __fastcall EndPos();
```

**Returns:** TsgcRichPos

### IsCaretStop

True when the caret can stand at that offset. Caret stops never split a surrogate pair, never sit before a combining mark and never touch a zero width joiner.

```pascal
function IsCaretStop(aParagraph: TsgcRichParagraph; aOffset: Integer): Boolean;
```

```cpp
bool __fastcall IsCaretStop(TsgcRichParagraph * aParagraph, int aOffset);
```

**Returns:** Boolean

### NormalizePos

The nearest valid caret stop.

```pascal
function NormalizePos(const aPos: TsgcRichPos): TsgcRichPos;
```

```cpp
TsgcRichPos __fastcall NormalizePos(const TsgcRichPos &aPos);
```

**Returns:** TsgcRichPos

### NormalizeSelection

A selection with normalized ends; ends in two cells of one table give a cell rectangle.

```pascal
function NormalizeSelection(const aSelection: TsgcRichSelection): TsgcRichSelection;
```

```cpp
TsgcRichSelection __fastcall NormalizeSelection(const TsgcRichSelection &aSelection);
```

**Returns:** TsgcRichSelection

### UpdateNumbering

Runs the numbering pass of the lists. It also runs on demand after a structure change.

```pascal
procedure UpdateNumbering;
```

```cpp
void __fastcall UpdateNumbering();
```

