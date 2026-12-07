# TsgcDashboardActivityViewCore

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard

## Properties

| Property | Type |
| --- | --- |
| `bool Animating { get; }` | `bool` |
| `bool AuditMode { get; set; }` | `bool` |
| `bool AutoLoadOlder { get; set; }` | `bool` |
| `TsgcDashboardAuditColumns Columns { get; set; }` | [TsgcDashboardAuditColumns](TsgcDashboardAuditColumns.md) |
| `bool Compact { get; set; }` | `bool` |
| `string DayFormat { get; set; }` | `string` |
| `string EmptyText { get; set; }` | `string` |
| `string FilterActorId { get; set; }` | `string` |
| `string FilterObjectType { get; set; }` | `string` |
| `string FilterText { get; set; }` | `string` |
| `string FilterVerbs { get; set; }` | `string` |
| `bool Focused { get; set; }` | `bool` |
| `bool GroupByDay { get; set; }` | `bool` |
| `double HeaderHeight { get; }` | `double` |
| `double Height { get; }` | `double` |
| `int HotLine { get; set; }` | `int` |
| `int ItemCount { get; }` | `int` |
| `int LineCount { get; }` | `int` |
| `double MaxScroll { get; }` | `double` |
| `TsgcDashboardActivityModel Model { get; set; }` | `TsgcDashboardActivityModel` |
| `int NewItemCount { get; }` | `int` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcDashboardActivityItemEvent OnExpandChange { get; set; }` | [TsgcDashboardActivityItemEvent](TsgcDashboardActivityItemEvent.md) |
| `TsgcDashboardActivityFilterEvent OnFilterItem { get; set; }` | [TsgcDashboardActivityFilterEvent](TsgcDashboardActivityFilterEvent.md) |
| `TsgcDashboardActivityGetIconEvent OnGetIcon { get; set; }` | [TsgcDashboardActivityGetIconEvent](TsgcDashboardActivityGetIconEvent.md) |
| `TsgcDashboardActivityItemEvent OnNewItem { get; set; }` | [TsgcDashboardActivityItemEvent](TsgcDashboardActivityItemEvent.md) |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `int PaintedLineCount { get; }` | `int` |
| `bool ReduceMotion { get; set; }` | `bool` |
| `int RelativeDays { get; set; }` | `int` |
| `bool RightToLeft { get; set; }` | `bool` |
| `double Scale { get; set; }` | `double` |
| `double ScrollOffset { get; set; }` | `double` |
| `TsgcDashboardActivity SelectedItem { get; set; }` | [TsgcDashboardActivity](TsgcDashboardActivity.md) |
| `bool ShowNewItemsHint { get; set; }` | `bool` |
| `bool Striped { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `string TimeFormat { get; set; }` | `string` |
| `TsgcDashboardActivityTimeStyle TimeStyle { get; set; }` | [TsgcDashboardActivityTimeStyle](TsgcDashboardActivityTimeStyle.md) |
| `int TimeZoneMinutes { get; set; }` | `int` |
| `string Title { get; set; }` | `string` |
| `double TotalHeight { get; }` | `double` |
| `bool Transparent { get; set; }` | `bool` |
| `double Width { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `string ChangeText(TsgcDashboardActivity aItem, int aChange)` | `string` |
| `TsgcDashboardActivityHit Click(double aX, double aY)` | [TsgcDashboardActivityHit](TsgcDashboardActivityHit.md) |
| `void CollapseAll()` | `void` |
| `string DayText(int aLocalDay)` | `string` |
| `void Dispose()` | `void` |
| `string EmptyDisplayText()` | `string` |
| `void ExpandAll()` | `void` |
| `bool GetExpanded(TsgcDashboardActivity aItem)` | `bool` |
| `TsgcDashboardActivityHit HitTest(double aX, double aY)` | [TsgcDashboardActivityHit](TsgcDashboardActivityHit.md) |
| `bool ItemPassesFilter(TsgcDashboardActivity aItem)` | `bool` |
| `string ItemText(TsgcDashboardActivity aItem)` | `string` |
| `double ItemTop(TsgcDashboardActivity aItem)` | `double` |
| `int LineAt(double aY)` | `int` |
| `double LineHeight(TsgcDashboardActivityLineKind aKind)` | `double` |
| `int LineOfItem(TsgcDashboardActivity aItem)` | `int` |
| `double LineTop(int aLine)` | `double` |
| `TsgcDashboardActivityLine Lines(int aIndex)` | [TsgcDashboardActivityLine](TsgcDashboardActivityLine.md) |
| `void LoadOlder()` | `void` |
| `int LocalDay(DateTime aUTC)` | `int` |
| `int PageItemCount()` | `int` |
| `void Paint(TsgcUICanvas aCanvas, TsgcUIThemeDef aDef, bool aHighContrast)` | `void` |
| `void Rebuild()` | `void` |
| `void ScrollBy(double aDelta, bool aAnimate)` | `void` |
| `void ScrollTo(double aOffset, bool aAnimate)` | `void` |
| `void ScrollToItem(TsgcDashboardActivity aItem)` | `void` |
| `void ScrollToNewest()` | `void` |
| `void SelectFirst()` | `void` |
| `void SelectLast()` | `void` |
| `void SelectNext(int aDelta)` | `void` |
| `void SetExpanded(TsgcDashboardActivity aItem, bool aValue)` | `void` |
| `void SetSize(double aWidth, double aHeight)` | `void` |
| `bool Tick(uint aNowMs)` | `bool` |
| `string TimeText(TsgcDashboardActivity aItem)` | `string` |
| `string VerbText(TsgcDashboardActivity aItem)` | `string` |

