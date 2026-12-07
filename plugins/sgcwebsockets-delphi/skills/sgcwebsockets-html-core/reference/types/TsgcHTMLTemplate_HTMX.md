# TsgcHTMLTemplate_HTMX

kind: class
unit: sgcHTMX_Template

## Properties

| Delphi | Type |
| --- | --- |
| `SSEEndpoint: string` | `string` |
| `SSEPostEndpoint: string` | `string` |
| `SSEEventName: string` | `string` |
| `HTMXVersion: string` | `string` |
| `WSEndpoint: string` | `string` |
| `ReconnectUI: Boolean` | `Boolean` |
| `Transport: TsgcHTMXTransport` | [TsgcHTMXTransport](./TsgcHTMXTransport.md) |
| `HeadNodes: TsgcHTMLNodeList (read-only)` | [TsgcHTMLNodeList](./TsgcHTMLNodeList.md) |
| `BodyEndNodes: TsgcHTMLNodeList (read-only)` | [TsgcHTMLNodeList](./TsgcHTMLNodeList.md) |
| `WebPushPublicKey: string` | `string` |
| `WebPushSubscribeEndpoint: string` | `string` |
| `WebPushUnsubscribeEndpoint: string` | `string` |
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
| `InlineAssets: Boolean` | `Boolean` |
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
| `ServiceWorkerPath: string` | `string` |
| `WebPushEnabled: Boolean` | `Boolean` |
| `Boost: Boolean` | `Boolean` |
| `PushURL: Boolean` | `Boolean` |
| `DefaultSwap: string` | `string` |
| `ViewTransitions: Boolean` | `Boolean` |
| `LoadingIndicator: Boolean` | `Boolean` |
| `DisableOnSubmit: Boolean` | `Boolean` |
| `ScrollRestoration: Boolean` | `Boolean` |
| `ErrorToast: Boolean` | `Boolean` |
| `Version: String (read-only)` | `String` |

## Methods

```pascal
function GetHTML: string;
function GetBodyInnerHTML: string;
function GetManifestJSON: string;
function GetServiceWorkerJS: string;
```

