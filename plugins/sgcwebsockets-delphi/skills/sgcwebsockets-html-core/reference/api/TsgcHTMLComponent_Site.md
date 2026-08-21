# TsgcHTMLComponent_Site

unit: sgcHTML_Component_Site
Edition: All-Access

Add `sgcHTML_Component_Site` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Layout: TsgcHTMLSiteLayout` | [TsgcHTMLSiteLayout](../types/TsgcHTMLSiteLayout.md) | `__property TsgcHTMLSiteLayout * Layout;` |
| `Preset: TsgcHTMLSitePreset` | [TsgcHTMLSitePreset](../types/TsgcHTMLSitePreset.md) | `__property TsgcHTMLSitePreset * Preset;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `Lang: string` | `string` | `__property UnicodeString Lang;` |
| `SidebarWidth: string` | `string` | `__property UnicodeString SidebarWidth;` |
| `ContentFluid: Boolean` | `Boolean` | `__property bool ContentFluid;` |
| `Responsive: Boolean` | `Boolean` | `__property bool Responsive;` |
| `Brand: TsgcHTMLSiteBrand (read-only)` | [TsgcHTMLSiteBrand](../types/TsgcHTMLSiteBrand.md) | `__property TsgcHTMLSiteBrand * Brand /* read-only */;` |
| `Theme: TsgcHTMLSiteTheme (read-only)` | [TsgcHTMLSiteTheme](../types/TsgcHTMLSiteTheme.md) | `__property TsgcHTMLSiteTheme * Theme /* read-only */;` |
| `Header: TsgcHTMLSiteHeader (read-only)` | [TsgcHTMLSiteHeader](../types/TsgcHTMLSiteHeader.md) | `__property TsgcHTMLSiteHeader * Header /* read-only */;` |
| `Footer: TsgcHTMLSiteFooter (read-only)` | [TsgcHTMLSiteFooter](../types/TsgcHTMLSiteFooter.md) | `__property TsgcHTMLSiteFooter * Footer /* read-only */;` |
| `Menu: TsgcHTMLSidebarItems (read-only)` | [TsgcHTMLSidebarItems](../types/TsgcHTMLSidebarItems.md) | `__property TsgcHTMLSidebarItems * Menu /* read-only */;` |
| `CustomCSS: string` | `string` | `__property UnicodeString CustomCSS;` |
| `CustomHead: string` | `string` | `__property UnicodeString CustomHead;` |
| `BodyEndHTML: string` | `string` | `__property UnicodeString BodyEndHTML;` |
| `HTML: string (read-only)` | `string` | `__property UnicodeString HTML /* read-only */;` |
| `PageBuilder: TsgcHTMLPageBuilder` | [TsgcHTMLPageBuilder](../types/TsgcHTMLPageBuilder.md) | `__property TsgcHTMLPageBuilder * PageBuilder;` |
| `Section: string` | `string` | `__property UnicodeString Section;` |
| `SectionTitle: string` | `string` | `__property UnicodeString SectionTitle;` |
| `SectionOrder: Integer` | `Integer` | `__property int SectionOrder;` |
| `ColumnWidth: TsgcHTMLColWidth` | [TsgcHTMLColWidth](../types/TsgcHTMLColWidth.md) | `__property TsgcHTMLColWidth * ColumnWidth;` |
| `RowGroup: Integer` | `Integer` | `__property int RowGroup;` |
| `ComponentVisible: Boolean` | `Boolean` | `__property bool ComponentVisible;` |
| `DataSource: TDataSource` | `TDataSource` | `__property TDataSource * DataSource;` |
| `DataAutoRefresh: Boolean` | `Boolean` | `__property bool DataAutoRefresh;` |
| `HTMXEngine: TComponent` | `TComponent` | `__property TComponent * HTMXEngine;` |
| `ElementID: string` | `string` | `__property UnicodeString ElementID;` |
| `CSSClass: string` | `string` | `__property UnicodeString CSSClass;` |
| `Style: string` | `string` | `__property UnicodeString Style;` |
| `Attributes: string` | `string` | `__property UnicodeString Attributes;` |
| `Slot: string` | `string` | `__property UnicodeString Slot;` |
| `Left` |  | `__property Left;` |
| `Top` |  | `__property Top;` |
| `Width` |  | `__property Width;` |
| `Height` |  | `__property Height;` |
| `Align` |  | `__property Align;` |
| `Anchors` |  | `__property Anchors;` |
| `Constraints` |  | `__property Constraints;` |
| `Hint` |  | `__property Hint;` |
| `ShowHint` |  | `__property ShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: string` | `string` | `__property UnicodeString OnClick;` |
| `OnDblClick` |  | `__property OnDblClick;` |

## Methods

Delphi

```pascal
procedure AddContent(const aHTML: string);
procedure AddSection(const aTitle, aHTML: string; const aID: string = '');
procedure ClearContent;
function AddMenu(const aText, aHref: string; const aIcon: string = '') : TsgcHTMLSidebarItem;
```

C++Builder

```cpp
void __fastcall AddContent(const UnicodeString aHTML);
void __fastcall AddSection(const UnicodeString aTitle, const UnicodeString aHTML, const UnicodeString aID = '');
void __fastcall ClearContent();
TsgcHTMLSidebarItem * __fastcall AddMenu(const UnicodeString aText, const UnicodeString aHref, const UnicodeString aIcon = '');
```

