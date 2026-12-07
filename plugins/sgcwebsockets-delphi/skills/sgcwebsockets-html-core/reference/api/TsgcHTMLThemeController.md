# TsgcHTMLThemeController

unit: sgcHTML_Component
Edition: All-Access

Add `sgcHTML_Component` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Theme: TsgcHTMLPageTheme` | [TsgcHTMLPageTheme](../types/TsgcHTMLPageTheme.md) | `__property TsgcHTMLPageTheme Theme;` |
| `CustomCSS: string` | `string` | `__property UnicodeString CustomCSS;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Methods

Delphi

```pascal
function GetCSS: string;
class function GetSharedCSS: string;
```

C++Builder

```cpp
UnicodeString __fastcall GetCSS();
static UnicodeString __fastcall GetSharedCSS();
```

