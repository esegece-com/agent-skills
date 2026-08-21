# TsgcHTMLDesignSurface

unit: sgcHTMLDesign_Surface
Edition: All-Access

Add `sgcHTMLDesign_Surface` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Nodes: TsgcHTMLDesignNodes` | [TsgcHTMLDesignNodes](../types/TsgcHTMLDesignNodes.md) | `__property TsgcHTMLDesignNodes * Nodes;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `HtmlLang: string` | `string` | `__property UnicodeString HtmlLang;` |
| `IncludeBootstrap: Boolean` | `Boolean` | `__property bool IncludeBootstrap;` |
| `CustomCSS: string` | `string` | `__property UnicodeString CustomCSS;` |
| `Theme: TsgcHTMLPageTheme` | [TsgcHTMLPageTheme](../types/TsgcHTMLPageTheme.md) | `__property TsgcHTMLPageTheme * Theme;` |
| `DesignMode: Boolean` | `Boolean` | `__property bool DesignMode;` |
| `CacheEnabled: Boolean` | `Boolean` | `__property bool CacheEnabled;` |
| `MainPadding: string` | `string` | `__property UnicodeString MainPadding;` |
| `CompactRows: Boolean` | `Boolean` | `__property bool CompactRows;` |
| `RowCSSClass: string` | `string` | `__property UnicodeString RowCSSClass;` |
| `Actions: TsgcHTMLDesignActions` | [TsgcHTMLDesignActions](../types/TsgcHTMLDesignActions.md) | `__property TsgcHTMLDesignActions * Actions;` |
| `ActionBasePath: string` | `string` | `__property UnicodeString ActionBasePath;` |
| `ShowSampleData: Boolean` | `Boolean` | `__property bool ShowSampleData;` |
| `CustomJS: string` | `string` | `__property UnicodeString CustomJS;` |
| `ExternalAssets: Boolean` | `Boolean` | `__property bool ExternalAssets;` |
| `CSSFileName: string` | `string` | `__property UnicodeString CSSFileName;` |
| `JSFileName: string` | `string` | `__property UnicodeString JSFileName;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Methods

Delphi

```pascal
function GetBodyHTML: string;
function GetHTML: string;
function GetComponentsCSS: string;
function GetThemeCSS: string;
function GetCSS: string;
function GetJS: string;
function GetBodyOnly: string;
function GetStandaloneHTML: string;
procedure Invalidate;
procedure Clear;
procedure ClearSampleData;
function AddSection(const aCaption: string; const aParentID: string = '') : TsgcHTMLDesignNode;
function AddRow(const aParentID: string = ''): TsgcHTMLDesignNode;
function AddColumn(aWidth: TsgcHTMLColWidth; const aParentID: string = '') : TsgcHTMLDesignNode;
function AddHTML(const aHTML: string; const aParentID: string = '') : TsgcHTMLDesignNode;
function AddComponent(AComponent: TsgcHTMLComponent; const aParentID: string = ''; const aSlot: string = '') : TsgcHTMLDesignNode;
```

C++Builder

```cpp
UnicodeString __fastcall GetBodyHTML();
UnicodeString __fastcall GetHTML();
UnicodeString __fastcall GetComponentsCSS();
UnicodeString __fastcall GetThemeCSS();
UnicodeString __fastcall GetCSS();
UnicodeString __fastcall GetJS();
UnicodeString __fastcall GetBodyOnly();
UnicodeString __fastcall GetStandaloneHTML();
void __fastcall Invalidate();
void __fastcall Clear();
void __fastcall ClearSampleData();
TsgcHTMLDesignNode * __fastcall AddSection(const UnicodeString aCaption, const UnicodeString aParentID = '');
TsgcHTMLDesignNode * __fastcall AddRow(const UnicodeString aParentID = '');
TsgcHTMLDesignNode * __fastcall AddColumn(TsgcHTMLColWidth * aWidth, const UnicodeString aParentID = '');
TsgcHTMLDesignNode * __fastcall AddHTML(const UnicodeString aHTML, const UnicodeString aParentID = '');
TsgcHTMLDesignNode * __fastcall AddComponent(TsgcHTMLComponent * AComponent, const UnicodeString aParentID = '', const UnicodeString aSlot = '');
```

