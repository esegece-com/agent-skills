# TsgcRichDocument

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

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

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcRichBlockContainer Blocks { get; }` | [TsgcRichBlockContainer](TsgcRichBlockContainer.md) | The root blocks of the document in order. |
| `TsgcRichCharFormatPool CharFormats { get; }` | [TsgcRichCharFormatPool](TsgcRichCharFormatPool.md) | The interned character formats. Runs hold ids of this pool. |
| `TsgcRichImagePool Images { get; }` | [TsgcRichImagePool](TsgcRichImagePool.md) | The images of the document. See Images and Links. |
| `TsgcRichLinkPool Links { get; }` | [TsgcRichLinkPool](TsgcRichLinkPool.md) | The hyperlinks of the document. |
| `TsgcRichLists Lists { get; }` | [TsgcRichLists](TsgcRichLists.md) | The list definitions used by numbered and bulleted paragraphs. |
| `TsgcUIPageSettings PageSettings { get; }` | [TsgcUIPageSettings](TsgcUIPageSettings.md) | The page settings used by print, preview and the PDF and PNG exports. |
| `TsgcRichParaFormatPool ParaFormats { get; }` | [TsgcRichParaFormatPool](TsgcRichParaFormatPool.md) | The interned paragraph formats. |
| `TsgcRichDocumentProperties Properties { get; }` | [TsgcRichDocumentProperties](TsgcRichDocumentProperties.md) | Title, Author, Subject, Keywords, Language (BCP 47), Direction (the default direction of the paragraphs) and OnChange. |
| `int StructureVersion { get; }` | `int` | Grows when blocks are added, removed or moved, or when the lists change. It drives the numbering pass. |
| `TsgcRichStyleSheet Styles { get; }` | [TsgcRichStyleSheet](TsgcRichStyleSheet.md) | The paragraph and character styles, with the built in styles. See Styles and Lists. |
| `int Version { get; }` | `int` | Grows on every change of the document. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcRichBlock BlockAtPath(int[] aPath)` | [TsgcRichBlock](TsgcRichBlock.md) | The block a path names, nil when the path does not name a block. |
| `void Changed()` | `void` | Increments Version. |
| `void Clear()` | `void` | Empties the document: no blocks, the built in styles, no lists, empty pools and default properties. The page settings are kept. The caller adds the first paragraph. |
| `TsgcRichCharFormat EffectiveCharFormat(TsgcRichParagraph aParagraph, int aCharFormat)` | [TsgcRichCharFormat](TsgcRichCharFormat.md) | The character format that applies to a run of the paragraph. |
| `TsgcRichParaFormat EffectiveParaFormat(TsgcRichParagraph aParagraph)` | [TsgcRichParaFormat](TsgcRichParaFormat.md) | The paragraph format that applies: defaults, style chain, list indents and direct format. |
| `TsgcRichTableBorders EffectiveTableBorders(TsgcRichTable aTable)` | [TsgcRichTableBorders](TsgcRichTableBorders.md) | The borders that apply to a table. |
| `TsgcRichPos EndPos()` | [TsgcRichPos](TsgcRichPos.md) | The first and the last position of the document. |
| `TsgcRichBlock FirstLeaf()` | [TsgcRichBlock](TsgcRichBlock.md) | Walk the leaf blocks (paragraphs and page breaks) in document order, into tables row by row. nil at the ends. |
| `TsgcRichParagraph FirstParagraph()` | [TsgcRichParagraph](TsgcRichParagraph.md) | Walk the paragraphs in document order. |
| `bool IsCaretStop(TsgcRichParagraph aParagraph, int aOffset)` | `bool` | True when the caret can stand at that offset. Caret stops never split a surrogate pair, never sit before a combining mark and never touch a zero width joiner. |
| `TsgcRichBlock LastLeaf()` | [TsgcRichBlock](TsgcRichBlock.md) | Walk the leaf blocks (paragraphs and page breaks) in document order, into tables row by row. nil at the ends. |
| `TsgcRichParagraph LastParagraph()` | [TsgcRichParagraph](TsgcRichParagraph.md) | Walk the paragraphs in document order. |
| `TsgcRichBlock NextLeaf(TsgcRichBlock aBlock)` | [TsgcRichBlock](TsgcRichBlock.md) | Walk the leaf blocks (paragraphs and page breaks) in document order, into tables row by row. nil at the ends. |
| `TsgcRichParagraph NextParagraph(TsgcRichBlock aBlock)` | [TsgcRichParagraph](TsgcRichParagraph.md) | Walk the paragraphs in document order. |
| `TsgcRichPos NormalizePos(TsgcRichPos aPos)` | [TsgcRichPos](TsgcRichPos.md) | The nearest valid caret stop. |
| `TsgcRichSelection NormalizeSelection(TsgcRichSelection aSelection)` | [TsgcRichSelection](TsgcRichSelection.md) | A selection with normalized ends; ends in two cells of one table give a cell rectangle. |
| `TsgcRichParagraph ParagraphAt(TsgcRichPos aPos)` | [TsgcRichParagraph](TsgcRichParagraph.md) | The paragraph of a position, nil when the path names no paragraph. |
| `TsgcRichPos PosOf(TsgcRichBlock aBlock, int aOffset, TsgcRichAffinity aAffinity)` | [TsgcRichPos](TsgcRichPos.md) | A position in a block. |
| `TsgcRichBlock PrevLeaf(TsgcRichBlock aBlock)` | [TsgcRichBlock](TsgcRichBlock.md) | Walk the leaf blocks (paragraphs and page breaks) in document order, into tables row by row. nil at the ends. |
| `TsgcRichParagraph PrevParagraph(TsgcRichBlock aBlock)` | [TsgcRichParagraph](TsgcRichParagraph.md) | Walk the paragraphs in document order. |
| `TsgcRichPos StartPos()` | [TsgcRichPos](TsgcRichPos.md) | The first and the last position of the document. |
| `void StructureChanged()` | `void` | Increments StructureVersion. |
| `void UpdateNumbering()` | `void` | Runs the numbering pass of the lists. It also runs on demand after a structure change. |

