# TsgcHTMLComponent_Site

unit: sgcHTML_Component_Site
Edition: All-Access

Add `sgcHTML_Component_Site` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Layout: TsgcHTMLSiteLayout` | [TsgcHTMLSiteLayout](../types/TsgcHTMLSiteLayout.md) | `__property TsgcHTMLSiteLayout Layout;` |
| `Preset: TsgcHTMLSitePreset` | [TsgcHTMLSitePreset](../types/TsgcHTMLSitePreset.md) | `__property TsgcHTMLSitePreset Preset;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `Lang: string` | `string` | `__property UnicodeString Lang;` |
| `Dir: string` | `string` | `__property UnicodeString Dir;` |
| `SidebarWidth: string` | `string` | `__property UnicodeString SidebarWidth;` |
| `ContentFluid: Boolean` | `Boolean` | `__property bool ContentFluid;` |
| `Responsive: Boolean` | `Boolean` | `__property bool Responsive;` |
| `Brand: TsgcHTMLSiteBrand` | [TsgcHTMLSiteBrand](../types/TsgcHTMLSiteBrand.md) | `__property TsgcHTMLSiteBrand * Brand;` |
| `Theme: TsgcHTMLSiteTheme` | [TsgcHTMLSiteTheme](../types/TsgcHTMLSiteTheme.md) | `__property TsgcHTMLSiteTheme * Theme;` |
| `Header: TsgcHTMLSiteHeader` | [TsgcHTMLSiteHeader](../types/TsgcHTMLSiteHeader.md) | `__property TsgcHTMLSiteHeader * Header;` |
| `Footer: TsgcHTMLSiteFooter` | [TsgcHTMLSiteFooter](../types/TsgcHTMLSiteFooter.md) | `__property TsgcHTMLSiteFooter * Footer;` |
| `Menu: TsgcHTMLSidebarItems` | [TsgcHTMLSidebarItems](../types/TsgcHTMLSidebarItems.md) | `__property TsgcHTMLSidebarItems * Menu;` |
| `CustomCSS: string` | `string` | `__property UnicodeString CustomCSS;` |
| `CustomHead: string` | `string` | `__property UnicodeString CustomHead;` |
| `BodyEndHTML: string` | `string` | `__property UnicodeString BodyEndHTML;` |
| `HTML: string (read-only)` | `string` | `__property UnicodeString HTML /* read-only */;` |
| `ColumnWidthSet: Boolean (read-only)` | `Boolean` | `__property bool ColumnWidthSet /* read-only */;` |
| `PageBuilder: TsgcHTMLPageBuilder` | [TsgcHTMLPageBuilder](../types/TsgcHTMLPageBuilder.md) | `__property TsgcHTMLPageBuilder * PageBuilder;` |
| `Section: string` | `string` | `__property UnicodeString Section;` |
| `SectionTitle: string` | `string` | `__property UnicodeString SectionTitle;` |
| `SectionOrder: Integer` | `Integer` | `__property int SectionOrder;` |
| `ColumnWidth: TsgcHTMLColWidth` | [TsgcHTMLColWidth](../types/TsgcHTMLColWidth.md) | `__property TsgcHTMLColWidth ColumnWidth;` |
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
| `AriaLabel: string` | `string` | `__property UnicodeString AriaLabel;` |
| `AriaRole: string` | `string` | `__property UnicodeString AriaRole;` |
| `AriaDescribedBy: string` | `string` | `__property UnicodeString AriaDescribedBy;` |
| `Left` |  | `__property Left;` |
| `Top` |  | `__property Top;` |
| `Width` |  | `__property Width;` |
| `Height` |  | `__property Height;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnPrepareTemplate: TsgcHTMLSitePrepareTemplateEvent` | [TsgcHTMLSitePrepareTemplateEvent](../types/TsgcHTMLSitePrepareTemplateEvent.md) | `__property TsgcHTMLSitePrepareTemplateEvent OnPrepareTemplate;` |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |

## Methods

Delphi

```pascal
procedure AddContent(const aHTML: string);
procedure AddSection(const aTitle, aHTML: string; const aID: string = '');
procedure ClearContent;
function AddMenu(const aText, aHref: string; const aIcon: string = '') : TsgcHTMLSidebarItem;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
void __fastcall AddContent(const UnicodeString aHTML);
void __fastcall AddSection(const UnicodeString aTitle, const UnicodeString aHTML, const UnicodeString aID = '');
void __fastcall ClearContent();
TsgcHTMLSidebarItem * __fastcall AddMenu(const UnicodeString aText, const UnicodeString aHref, const UnicodeString aIcon = '');
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

