# TsgcGridLineView

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `TsgcGridData Data { get; }` | [TsgcGridData](TsgcGridData.md) |
| `TsgcGridDetailSet Detail { get; }` | [TsgcGridDetailSet](TsgcGridDetailSet.md) |
| `TsgcGridDetailOptions DetailOptions { get; set; }` | [TsgcGridDetailOptions](TsgcGridDetailOptions.md) |
| `bool GroupsExpanded { get; set; }` | `bool` |
| `TsgcGridServerGroups ServerGroupTree { get; }` | [TsgcGridServerGroups](TsgcGridServerGroups.md) |
| `TsgcGridTreeBuilder Tree { get; }` | [TsgcGridTreeBuilder](TsgcGridTreeBuilder.md) |
| `TsgcGridTreeOptions TreeOptions { get; set; }` | [TsgcGridTreeOptions](TsgcGridTreeOptions.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ClearGrouping()` | `void` |
| `void ClearPins()` | `void` |
| `void CollapseAll()` | `void` |
| `int Count()` | `int` |
| `bool DetailExpandable(int aRow)` | `bool` |
| `bool DetailExpanded(int aRow)` | `bool` |
| `int DetailIndex(int aLine)` | `int` |
| `TsgcGridDetailView DetailView(int aRow)` | [TsgcGridDetailView](TsgcGridDetailView.md) |
| `void ExpandAll()` | `void` |
| `bool Expandable(int aLine)` | `bool` |
| `bool Expanded(int aLine)` | `bool` |
| `TsgcGridFlatLines FlattenAll()` | [TsgcGridFlatLines](TsgcGridFlatLines.md) |
| `void GetPinnedKeys(TsgcGridPinPosition aPosition, IList<string> aKeys)` | `void` |
| `int Group(int aLine)` | `int` |
| `void GroupBy(string[] aFieldNames)` | `void` |
| `int GroupCount()` | `int` |
| `TsgcGridGroupInfo GroupInfo(int aGroup)` | [TsgcGridGroupInfo](TsgcGridGroupInfo.md) |
| `int GroupLevels()` | `int` |
| `object GroupSummary(int aGroup, int aCol)` | `object` |
| `bool Identity()` | `bool` |
| `void Invalidate()` | `void` |
| `TsgcGridLineKind Kind(int aLine)` | [TsgcGridLineKind](TsgcGridLineKind.md) |
| `int Level(int aLine)` | `int` |
| `int LineOfRow(int aRow)` | `int` |
| `bool NodeExpanded(int aRow)` | `bool` |
| `TsgcGridPinPosition PinOf(string aKey)` | [TsgcGridPinPosition](TsgcGridPinPosition.md) |
| `void PinRow(string aKey, TsgcGridPinPosition aPosition)` | `void` |
| `int PinnedBottomCount()` | `int` |
| `int PinnedTopCount()` | `int` |
| `bool PinsApplied()` | `bool` |
| `int Row(int aLine)` | `int` |
| `void SetDetailExpanded(int aRow, bool aExpanded)` | `void` |
| `void SetGroupExpanded(int aGroup, bool aExpanded)` | `void` |
| `void SetNodeExpanded(int aRow, bool aExpanded)` | `void` |
| `void SetPinnedKeys(TsgcGridPinPosition aPosition, IEnumerable<string> aKeys)` | `void` |
| `bool ToggleDetail(int aLine)` | `bool` |
| `bool ToggleLine(int aLine)` | `bool` |
| `bool TreeMode()` | `bool` |
| `void UnpinRow(string aKey)` | `void` |
| `void Update()` | `void` |

