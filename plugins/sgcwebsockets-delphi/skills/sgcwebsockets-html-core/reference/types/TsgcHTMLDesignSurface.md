# TsgcHTMLDesignSurface

kind: class
unit: sgcHTMLDesign_Surface

## Properties

| Delphi | Type |
| --- | --- |
| `Nodes: TsgcHTMLDesignNodes` | [TsgcHTMLDesignNodes](./TsgcHTMLDesignNodes.md) |
| `Title: string` | `string` |
| `HtmlLang: string` | `string` |
| `HtmlDir: string` | `string` |
| `IncludeBootstrap: Boolean` | `Boolean` |
| `CustomCSS: string` | `string` |
| `Theme: TsgcHTMLPageTheme` | [TsgcHTMLPageTheme](./TsgcHTMLPageTheme.md) |
| `DesignMode: Boolean` | `Boolean` |
| `CacheEnabled: Boolean` | `Boolean` |
| `MainPadding: string` | `string` |
| `CompactRows: Boolean` | `Boolean` |
| `RowCSSClass: string` | `string` |
| `Actions: TsgcHTMLDesignActions` | [TsgcHTMLDesignActions](./TsgcHTMLDesignActions.md) |
| `ActionBasePath: string` | `string` |
| `ShowSampleData: Boolean` | `Boolean` |
| `CustomJS: string` | `string` |
| `ExternalAssets: Boolean` | `Boolean` |
| `CSSFileName: string` | `string` |
| `JSFileName: string` | `string` |
| `AllowRawHTML: Boolean` | `Boolean` |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnCreateComponent: TsgcHTMLDesignCreateComponentEvent` | [TsgcHTMLDesignCreateComponentEvent](./TsgcHTMLDesignCreateComponentEvent.md) |

## Methods

```pascal
function GetBodyHTML: string;
function GetHTML: string;
function GetComponentsCSS: string;
function GetThemeCSS: string;
function GetCSS: string;
function GetJS: string;
function GetBodyOnly: string;
function GetStandaloneHTML: string;
function GetActionTargetHTML(aAction: TsgcHTMLDesignAction): string;
function SaveTreeJSON: string;
function LoadTreeJSON(const aJSON: string; aErrors: TStrings): Boolean;
procedure Invalidate;
procedure Clear;
procedure ClearSampleData;
function AddSection(const aCaption: string; const aParentID: string = '') : TsgcHTMLDesignNode;
function AddRow(const aParentID: string = ''): TsgcHTMLDesignNode;
function AddColumn(aWidth: TsgcHTMLColWidth; const aParentID: string = '') : TsgcHTMLDesignNode;
function AddHTML(const aHTML: string; const aParentID: string = '') : TsgcHTMLDesignNode;
function AddComponent(aComponent: TsgcHTMLComponent; const aParentID: string = ''; const aSlot: string = '') : TsgcHTMLDesignNode;
```

