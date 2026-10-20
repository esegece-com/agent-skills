# TsgcDashboardLayout

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard

## Properties

| Property | Type |
| --- | --- |
| `bool AutoFlow { get; set; }` | `bool` |
| `int Columns { get; set; }` | `int` |
| `int Count { get; }` | `int` |
| `int Gap { get; set; }` | `int` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `int Padding { get; set; }` | `int` |
| `int RowHeight { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `int AddItem(object aKey, TsgcDashboardCell aCell)` | `int` |
| `void Arrange(double aWidth, double aScale)` | `void` |
| `TsgcDashboardCell Cell(int Index)` | [TsgcDashboardCell](TsgcDashboardCell.md) |
| `TsgcDashboardCell CellFromPoint(double X, double Y, double aWidth, double aScale)` | [TsgcDashboardCell](TsgcDashboardCell.md) |
| `void Clear()` | `void` |
| `double ContentHeight(double aScale)` | `double` |
| `int HitTest(double X, double Y)` | `int` |
| `int IndexOf(object aKey)` | `int` |
| `object Keys(int Index)` | `object` |
| `void LoadFromJSON(string aJSON, IList<TsgcDashboardLayoutTile> aTiles)` | `void` |
| `TsgcDashboardCell PlacedCell(int Index)` | [TsgcDashboardCell](TsgcDashboardCell.md) |
| `TsgcUIRect Rect(int Index)` | [TsgcUIRect](TsgcUIRect.md) |
| `bool RemoveItem(object aKey)` | `bool` |
| `string SaveToJSON(IList<TsgcDashboardLayoutTile> aTiles)` | `string` |
| `TsgcDashboardCell SnapMove(int Index, double dX, double dY, double aWidth, double aScale)` | [TsgcDashboardCell](TsgcDashboardCell.md) |
| `TsgcDashboardCell SnapResize(int Index, double dW, double dH, double aWidth, double aScale)` | [TsgcDashboardCell](TsgcDashboardCell.md) |
| `bool UpdateItem(object aKey, TsgcDashboardCell aCell)` | `bool` |

