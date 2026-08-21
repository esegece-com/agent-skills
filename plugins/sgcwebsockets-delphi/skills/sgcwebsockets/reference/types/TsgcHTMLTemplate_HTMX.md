# TsgcHTMLTemplate_HTMX

kind: class
unit: sgcHTMX_Template

## Properties

| Delphi | Type |
| --- | --- |
| `HTMXVersion: string` | `string` |
| `WSEndpoint: string` | `string` |
| `HeadNodes: TsgcHTMLNodeList (read-only)` | [TsgcHTMLNodeList](./TsgcHTMLNodeList.md) |
| `BodyEndNodes: TsgcHTMLNodeList (read-only)` | [TsgcHTMLNodeList](./TsgcHTMLNodeList.md) |
| `Title: string` | `string` |
| `IncludeCSS: Boolean` | `Boolean` |
| `IncludeJS: Boolean` | `Boolean` |
| `Charset: string` | `string` |
| `Viewport: string` | `string` |
| `CustomCSS: string` | `string` |
| `CustomHead: string` | `string` |
| `BodyContent: string` | `string` |
| `BodyClass: string` | `string` |
| `DarkMode: Boolean` | `Boolean` |
| `Page: TsgcHTMLPage` | [TsgcHTMLPage](./TsgcHTMLPage.md) |
| `HtmlLang: string` | `string` |
| `HtmlTheme: string` | `string` |
| `HtmlDir: string` | `string` |
| `BootstrapCSSPath: string` | `string` |
| `BootstrapJSPath: string` | `string` |
| `ThemeCSS: string` | `string` |
| `ThemeBuilder: TsgcHTMLThemeBuilder` | [TsgcHTMLThemeBuilder](./TsgcHTMLThemeBuilder.md) |
| `PWAEnabled: Boolean` | `Boolean` |
| `PWAAppName: string` | `string` |
| `PWAShortName: string` | `string` |
| `PWAThemeColor: string` | `string` |
| `PWABackgroundColor: string` | `string` |
| `PWAIcon192: string` | `string` |
| `PWAIcon512: string` | `string` |
| `Version: String (read-only)` | `String` |

## Methods

```pascal
function GetHTML: string;
function GetManifestJSON: string;
function GetServiceWorkerJS: string;
```

