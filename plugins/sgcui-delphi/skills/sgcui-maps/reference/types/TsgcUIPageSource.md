# TsgcUIPageSource

kind: class
unit: sgcUICore_Print

## Properties

| Delphi | Type |
| --- | --- |
| `Active: Boolean (read-only)` | `Boolean` |
| `PageCount: Integer (read-only)` | `Integer` |
| `Settings: TsgcUIPageSettings (read-only)` | [TsgcUIPageSettings](./TsgcUIPageSettings.md) |
| `Title: string (read-only)` | `string` |
| `Description: string (read-only)` | `string` |

## Methods

```pascal
procedure BeginDocument(aSettings: TsgcUIPageSettings);
procedure EndDocument;
procedure RenderPage(aIndex: Integer; aCanvas: TsgcUICanvas; aScale: Double);
function RenderPageToImage(aIndex: Integer; aDPI: Double): TsgcUIImage;
function LayoutScale(aNaturalWidth, aNaturalHeight: Double): Double;
```

