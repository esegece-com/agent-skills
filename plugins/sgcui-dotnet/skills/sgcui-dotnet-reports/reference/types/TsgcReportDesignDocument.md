# TsgcReportDesignDocument

namespace: esegece.sgcReports
assembly: esegece.sgcReports

## Properties

| Property | Type |
| --- | --- |
| `bool AlignToPrimary { get; set; }` | `bool` |
| `int LockedCount { get; }` | `int` |
| `TsgcReportDesignChangeEvent OnChange { get; set; }` | [TsgcReportDesignChangeEvent](TsgcReportDesignChangeEvent.md) |
| `EventHandler OnSelectionChange { get; set; }` | `EventHandler` |
| `TCollectionItem Primary { get; }` | [TCollectionItem](TCollectionItem.md) |
| `TsgcReport Report { get; }` | `TsgcReport` |
| `int SelectionCount { get; }` | `int` |
| `TsgcReportDesignUndo UndoStack { get; }` | [TsgcReportDesignUndo](TsgcReportDesignUndo.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcReportBand AddGroupPair(TsgcReportPage aPage, string aExpression, out TsgcReportBand aFooter)` | [TsgcReportBand](TsgcReportBand.md) |
| `TsgcReportItem AddItem(TsgcReportBand aBand, TsgcReportItemKind aKind, TsgcReportDesignRect aRect)` | [TsgcReportItem](TsgcReportItem.md) |
| `TsgcReportPage AddPage()` | [TsgcReportPage](TsgcReportPage.md) |
| `void AddToSelection(TCollectionItem aObject)` | `void` |
| `void AlignSelection(TsgcReportDesignAlign aAlign)` | `void` |
| `void Backward()` | `void` |
| `void BeginUpdate(string aCaption)` | `void` |
| `void BringToFront()` | `void` |
| `bool CanRedo()` | `bool` |
| `bool CanUndo()` | `bool` |
| `void Changed(TsgcReportDesignChangeKind aKind, object aObject)` | `void` |
| `void ClearSelection()` | `void` |
| `string CopyToText()` | `string` |
| `void DeleteBand(TsgcReportBand aBand)` | `void` |
| `void DeletePage(TsgcReportPage aPage)` | `void` |
| `void DeleteSelection()` | `void` |
| `void DistributeSelection(TsgcReportDesignDistribute aDirection)` | `void` |
| `void EndUpdate()` | `void` |
| `TsgcReportBand FindBandByName(string aName)` | [TsgcReportBand](TsgcReportBand.md) |
| `TsgcReportItem FindItemByName(string aName)` | [TsgcReportItem](TsgcReportItem.md) |
| `void Forward()` | `void` |
| `void GetSelectionNames(List<string> aNames)` | `void` |
| `bool InUpdate()` | `bool` |
| `TsgcReportBand InsertBand(TsgcReportPage aPage, TsgcReportBandType aType, int aIndex)` | [TsgcReportBand](TsgcReportBand.md) |
| `bool IsLocked(TsgcReportItem aItem)` | `bool` |
| `bool IsSelected(TCollectionItem aObject)` | `bool` |
| `void Lock(TsgcReportItem aItem)` | `void` |
| `void MakeSameSize(bool aWidth, bool aHeight)` | `void` |
| `void MoveBand(TsgcReportBand aBand, int aNewIndex)` | `void` |
| `void MoveSelection(double aDX, double aDY)` | `void` |
| `bool MoveSelectionToBand(TsgcReportBand aBand)` | `bool` |
| `bool PasteFromText(TsgcReportBand aBand, string aText)` | `bool` |
| `bool Redo()` | `bool` |
| `void ResizeItem(TsgcReportItem aItem, TsgcReportDesignRect aRect)` | `void` |
| `void Select(TCollectionItem aObject)` | `void` |
| `void SelectAll(TsgcReportBand aBand)` | `void` |
| `void SelectByNames(IList<string> aNames)` | `void` |
| `TCollectionItem Selection(int aIndex)` | [TCollectionItem](TCollectionItem.md) |
| `string SelectionName(TCollectionItem aObject)` | `string` |
| `void SendToBack()` | `void` |
| `void SetBandHeight(TsgcReportBand aBand, double aHeight)` | `void` |
| `void SetProperty(object aObject, string aPropName, string aValue)` | `void` |
| `void Toggle(TCollectionItem aObject)` | `void` |
| `bool Undo()` | `bool` |
| `string UniqueBandName(string aBase)` | `string` |
| `string UniqueItemName(string aBase)` | `string` |
| `void Unlock(TsgcReportItem aItem)` | `void` |

