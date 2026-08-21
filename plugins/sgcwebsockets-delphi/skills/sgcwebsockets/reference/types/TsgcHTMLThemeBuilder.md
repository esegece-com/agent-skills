# TsgcHTMLThemeBuilder

kind: class
unit: sgcHTML_ThemeBuilder

## Properties

| Delphi | Type |
| --- | --- |
| `PrimaryColor: string` | `string` |
| `SecondaryColor: string` | `string` |
| `SuccessColor: string` | `string` |
| `DangerColor: string` | `string` |
| `WarningColor: string` | `string` |
| `InfoColor: string` | `string` |
| `BodyBackground: string` | `string` |
| `BodyColor: string` | `string` |
| `CardBackground: string` | `string` |
| `BorderColor: string` | `string` |
| `FontFamily: string` | `string` |
| `BorderRadius: string` | `string` |
| `Mode: TsgcHTMLThemeMode` | `TsgcHTMLThemeMode` |
| `Version: String (read-only)` | `String` |

## Methods

```pascal
function GetCSS: string;
function GetScript: string;
function GetHTML: string;
procedure SetDarkDefaults;
procedure SetLightDefaults;
procedure SetSystemDefaults;
```

