# TsgcRichEditOps

kind: class
unit: sgcRichEdit_Ops

## Properties

| Delphi | Type |
| --- | --- |
| `Document: TsgcRichDocument (read-only)` | `TsgcRichDocument` |
| `UndoStack: TsgcRichUndoStack (read-only)` | `TsgcRichUndoStack` |
| `CanUndo: Boolean (read-only)` | `Boolean` |
| `CanRedo: Boolean (read-only)` | `Boolean` |
| `Selection: TsgcRichSelection` | `TsgcRichSelection` |
| `Modified: Boolean` | `Boolean` |
| `ChangeCount: Integer (read-only)` | `Integer` |
| `UpdateCount: Integer (read-only)` | `Integer` |
| `CoalesceInterval: Integer` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TsgcRichChangeEvent` | `TsgcRichChangeEvent` |

## Methods

```pascal
procedure BeginUpdate(const aCaption: string = '');
procedure EndUpdate;
procedure Execute(aOp: TsgcRichOp);
procedure Undo;
procedure Redo;
procedure ClearUndo;
procedure BeginLoad;
procedure EndLoad;
procedure AddObserver(aEvent: TsgcRichChangeEvent);
procedure RemoveObserver(aEvent: TsgcRichChangeEvent);
function ParagraphRanges(const aSelection: TsgcRichSelection) : TsgcRichParaRanges;
procedure InsertText(const aPos: TsgcRichPos; const aText: TsgcRichString; aTyping: Boolean = False);
procedure InsertFormattedText(const aPos: TsgcRichPos; const aText: TsgcRichString; aCharFormat: Integer; aLink: Integer = 0);
procedure DeleteRange(const aSelection: TsgcRichSelection);
procedure SplitParagraph(const aPos: TsgcRichPos);
procedure JoinParagraphs(const aPath: TsgcRichPath);
procedure InsertPageBreak(const aPos: TsgcRichPos);
procedure InsertImage(const aPos: TsgcRichPos; aImageId: Integer; aWidth, aHeight: Double; const aAlt: TsgcRichString = '');
procedure SetInlineProps(const aPos: TsgcRichPos; const aProps: TsgcRichInlineProps);
procedure SetCharFormat(const aSelection: TsgcRichSelection; const aFormat: TsgcRichCharFormat; aClear: TsgcRichCharFields = []);
procedure SetParaFormat(const aSelection: TsgcRichSelection; const aFormat: TsgcRichParaFormat; aClear: TsgcRichParaFields = []);
procedure SetStyle(const aSelection: TsgcRichSelection; const aStyle: TsgcRichString);
procedure SetList(const aSelection: TsgcRichSelection; aListId, aLevel: Integer);
procedure ChangeListLevel(const aSelection: TsgcRichSelection; aDelta: Integer);
function AddList(aNumbered: Boolean): Integer;
procedure SetLink(const aSelection: TsgcRichSelection; const aURL: TsgcRichString; const aTitle: TsgcRichString = ''; const aTarget: string = '');
procedure SetLinkData(aLinkId: Integer; const aURL, aTitle: TsgcRichString; const aTarget: string);
function InsertTable(const aPos: TsgcRichPos; aRows, aCols: Integer) : TsgcRichPath;
procedure DeleteTable(const aTablePath: TsgcRichPath);
procedure InsertRows(const aTablePath: TsgcRichPath; aIndex: Integer; aCount: Integer = 1);
procedure DeleteRows(const aTablePath: TsgcRichPath; aIndex: Integer; aCount: Integer = 1);
procedure InsertColumns(const aTablePath: TsgcRichPath; aIndex: Integer; aCount: Integer = 1);
procedure DeleteColumns(const aTablePath: TsgcRichPath; aIndex: Integer; aCount: Integer = 1);
procedure MergeCells(const aTablePath: TsgcRichPath; aRow1, aCol1, aRow2, aCol2: Integer);
procedure SplitCell(const aTablePath: TsgcRichPath; aRow, aCol: Integer);
procedure SetColumnWidth(const aTablePath: TsgcRichPath; aIndex: Integer; aKind: TsgcRichWidthKind; aWidth: Double);
procedure SetRowProps(const aTablePath: TsgcRichPath; aRow: Integer; const aProps: TsgcRichRowProps);
procedure SetCellProps(const aTablePath: TsgcRichPath; aRow1, aCol1, aRow2, aCol2: Integer; const aProps: TsgcRichCellProps);
procedure SetTableProps(const aTablePath: TsgcRichPath; const aProps: TsgcRichTableProps);
procedure InsertFragment(const aPos: TsgcRichPos; aFragment: TsgcRichFragment);
procedure SetProperties(aProperties: TsgcRichDocumentProperties);
```

