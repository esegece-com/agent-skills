# TsgcFMXRibbonBackstage

kind: class
unit: sgcToolbar_Ribbon_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `Ribbon: TsgcFMXRibbon (read-only)` | [TsgcFMXRibbon](./TsgcFMXRibbon.md) |
| `Nav: TsgcFMXRibbonBackstageNav (read-only)` | [TsgcFMXRibbonBackstageNav](./TsgcFMXRibbonBackstageNav.md) |
| `Pages[Index: Integer]: TsgcFMXRibbonBackstagePage (read-only)` | [TsgcFMXRibbonBackstagePage](./TsgcFMXRibbonBackstagePage.md) |
| `PageCount: Integer (read-only)` | `Integer` |
| `ActivePageIndex: Integer` | `Integer` |
| `ActivePage: TsgcFMXRibbonBackstagePage` | [TsgcFMXRibbonBackstagePage](./TsgcFMXRibbonBackstagePage.md) |
| `Color: TAlphaColor` | `TAlphaColor` |
| `Visible: Boolean` | `Boolean` |

## Methods

```pascal
procedure ExecuteCommand(aIndex: Integer);
function HandleKey(var Key: Word; var KeyChar: WideChar; Shift: TShiftState): Boolean;
```

