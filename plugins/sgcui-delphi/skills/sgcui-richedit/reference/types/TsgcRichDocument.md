# TsgcRichDocument

kind: class
unit: sgcRichEdit_Model

## Properties

| Delphi | Type |
| --- | --- |
| `Blocks: TsgcRichBlockContainer (read-only)` | [TsgcRichBlockContainer](./TsgcRichBlockContainer.md) |
| `Styles: TsgcRichStyleSheet (read-only)` | [TsgcRichStyleSheet](./TsgcRichStyleSheet.md) |
| `Lists: TsgcRichLists (read-only)` | [TsgcRichLists](./TsgcRichLists.md) |
| `CharFormats: TsgcRichCharFormatPool (read-only)` | [TsgcRichCharFormatPool](./TsgcRichCharFormatPool.md) |
| `ParaFormats: TsgcRichParaFormatPool (read-only)` | [TsgcRichParaFormatPool](./TsgcRichParaFormatPool.md) |
| `Images: TsgcRichImagePool (read-only)` | [TsgcRichImagePool](./TsgcRichImagePool.md) |
| `Links: TsgcRichLinkPool (read-only)` | [TsgcRichLinkPool](./TsgcRichLinkPool.md) |
| `Properties: TsgcRichDocumentProperties (read-only)` | [TsgcRichDocumentProperties](./TsgcRichDocumentProperties.md) |
| `PageSettings: TsgcUIPageSettings (read-only)` | [TsgcUIPageSettings](./TsgcUIPageSettings.md) |
| `Version: Integer (read-only)` | `Integer` |
| `StructureVersion: Integer (read-only)` | `Integer` |

## Methods

```pascal
procedure Clear;
procedure Changed;
procedure StructureChanged;
function EffectiveParaFormat(aParagraph: TsgcRichParagraph) : TsgcRichParaFormat;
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
function NormalizeSelection(const aSelection: TsgcRichSelection) : TsgcRichSelection;
procedure UpdateNumbering;
```

