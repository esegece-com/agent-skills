# TsgcReportDesignDocument

kind: class
unit: sgcReportDesign_Document

## Properties

| Delphi | Type |
| --- | --- |
| `Report: TsgcReport (read-only)` | [TsgcReport](./TsgcReport.md) |
| `UndoStack: TsgcReportDesignUndo (read-only)` | [TsgcReportDesignUndo](./TsgcReportDesignUndo.md) |
| `SelectionCount: Integer (read-only)` | `Integer` |
| `Selection[aIndex: Integer]: TCollectionItem (read-only)` | `TCollectionItem` |
| `Primary: TCollectionItem (read-only)` | `TCollectionItem` |
| `LockedCount: Integer (read-only)` | `Integer` |
| `AlignToPrimary: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TsgcReportDesignChangeEvent` | [TsgcReportDesignChangeEvent](./TsgcReportDesignChangeEvent.md) |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
class function BandOfItem(aItem: TsgcReportItem): TsgcReportBand;
class function PageOfBand(aBand: TsgcReportBand): TsgcReportPage;
function FindItemByName(const aName: string): TsgcReportItem;
function FindBandByName(const aName: string): TsgcReportBand;
function UniqueItemName(const aBase: string): string;
function UniqueBandName(const aBase: string): string;
function IsSelected(aObject: TCollectionItem): Boolean;
procedure Select(aObject: TCollectionItem);
procedure AddToSelection(aObject: TCollectionItem);
procedure Toggle(aObject: TCollectionItem);
procedure ClearSelection;
procedure SelectAll(aBand: TsgcReportBand);
procedure SelectByNames(aNames: TStrings);
procedure GetSelectionNames(aNames: TStrings);
function SelectionName(aObject: TCollectionItem): string;
function CopyToText: string;
function PasteFromText(aBand: TsgcReportBand; const aText: string): Boolean;
procedure BeginUpdate(const aCaption: string = '');
procedure EndUpdate;
function InUpdate: Boolean;
procedure Changed(aKind: TsgcReportDesignChangeKind; aObject: TObject);
function AddItem(aBand: TsgcReportBand; aKind: TsgcReportItemKind; const aRect: TsgcReportDesignRect): TsgcReportItem;
procedure DeleteSelection;
procedure MoveSelection(aDX, aDY: Double);
function MoveSelectionToBand(aBand: TsgcReportBand): Boolean;
procedure ResizeItem(aItem: TsgcReportItem; const aRect: TsgcReportDesignRect);
procedure AlignSelection(aAlign: TsgcReportDesignAlign);
procedure DistributeSelection(aDirection: TsgcReportDesignDistribute);
procedure MakeSameSize(aWidth, aHeight: Boolean);
procedure BringToFront;
procedure SendToBack;
procedure Forward;
procedure Backward;
function InsertBand(aPage: TsgcReportPage; aType: TsgcReportBandType; aIndex: Integer): TsgcReportBand;
procedure DeleteBand(aBand: TsgcReportBand);
procedure MoveBand(aBand: TsgcReportBand; aNewIndex: Integer);
procedure SetBandHeight(aBand: TsgcReportBand; aHeight: Double);
function AddGroupPair(aPage: TsgcReportPage; const aExpression: string; out aFooter: TsgcReportBand): TsgcReportBand;
function AddPage: TsgcReportPage;
procedure DeletePage(aPage: TsgcReportPage);
procedure Lock(aItem: TsgcReportItem);
procedure Unlock(aItem: TsgcReportItem);
function IsLocked(aItem: TsgcReportItem): Boolean;
procedure SetProperty(aObject: TPersistent; const aPropName, aValue: string);
function Undo: Boolean;
function Redo: Boolean;
function CanUndo: Boolean;
function CanRedo: Boolean;
```

