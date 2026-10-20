# TsgcRichDocument

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `TsgcRichBlockContainer Blocks { get; }` | [TsgcRichBlockContainer](TsgcRichBlockContainer.md) |
| `TsgcRichCharFormatPool CharFormats { get; }` | [TsgcRichCharFormatPool](TsgcRichCharFormatPool.md) |
| `TsgcRichImagePool Images { get; }` | [TsgcRichImagePool](TsgcRichImagePool.md) |
| `TsgcRichLinkPool Links { get; }` | [TsgcRichLinkPool](TsgcRichLinkPool.md) |
| `TsgcRichLists Lists { get; }` | [TsgcRichLists](TsgcRichLists.md) |
| `TsgcUIPageSettings PageSettings { get; }` | [TsgcUIPageSettings](TsgcUIPageSettings.md) |
| `TsgcRichParaFormatPool ParaFormats { get; }` | [TsgcRichParaFormatPool](TsgcRichParaFormatPool.md) |
| `TsgcRichDocumentProperties Properties { get; }` | [TsgcRichDocumentProperties](TsgcRichDocumentProperties.md) |
| `int StructureVersion { get; }` | `int` |
| `TsgcRichStyleSheet Styles { get; }` | [TsgcRichStyleSheet](TsgcRichStyleSheet.md) |
| `int Version { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcRichBlock BlockAtPath(int[] aPath)` | [TsgcRichBlock](TsgcRichBlock.md) |
| `void Changed()` | `void` |
| `void Clear()` | `void` |
| `TsgcRichCharFormat EffectiveCharFormat(TsgcRichParagraph aParagraph, int aCharFormat)` | [TsgcRichCharFormat](TsgcRichCharFormat.md) |
| `TsgcRichParaFormat EffectiveParaFormat(TsgcRichParagraph aParagraph)` | [TsgcRichParaFormat](TsgcRichParaFormat.md) |
| `TsgcRichTableBorders EffectiveTableBorders(TsgcRichTable aTable)` | [TsgcRichTableBorders](TsgcRichTableBorders.md) |
| `TsgcRichPos EndPos()` | [TsgcRichPos](TsgcRichPos.md) |
| `TsgcRichBlock FirstLeaf()` | [TsgcRichBlock](TsgcRichBlock.md) |
| `TsgcRichParagraph FirstParagraph()` | [TsgcRichParagraph](TsgcRichParagraph.md) |
| `bool IsCaretStop(TsgcRichParagraph aParagraph, int aOffset)` | `bool` |
| `TsgcRichBlock LastLeaf()` | [TsgcRichBlock](TsgcRichBlock.md) |
| `TsgcRichParagraph LastParagraph()` | [TsgcRichParagraph](TsgcRichParagraph.md) |
| `TsgcRichBlock NextLeaf(TsgcRichBlock aBlock)` | [TsgcRichBlock](TsgcRichBlock.md) |
| `TsgcRichParagraph NextParagraph(TsgcRichBlock aBlock)` | [TsgcRichParagraph](TsgcRichParagraph.md) |
| `TsgcRichPos NormalizePos(TsgcRichPos aPos)` | [TsgcRichPos](TsgcRichPos.md) |
| `TsgcRichSelection NormalizeSelection(TsgcRichSelection aSelection)` | [TsgcRichSelection](TsgcRichSelection.md) |
| `TsgcRichParagraph ParagraphAt(TsgcRichPos aPos)` | [TsgcRichParagraph](TsgcRichParagraph.md) |
| `TsgcRichPos PosOf(TsgcRichBlock aBlock, int aOffset, TsgcRichAffinity aAffinity)` | [TsgcRichPos](TsgcRichPos.md) |
| `TsgcRichBlock PrevLeaf(TsgcRichBlock aBlock)` | [TsgcRichBlock](TsgcRichBlock.md) |
| `TsgcRichParagraph PrevParagraph(TsgcRichBlock aBlock)` | [TsgcRichParagraph](TsgcRichParagraph.md) |
| `TsgcRichPos StartPos()` | [TsgcRichPos](TsgcRichPos.md) |
| `void StructureChanged()` | `void` |
| `void UpdateNumbering()` | `void` |

