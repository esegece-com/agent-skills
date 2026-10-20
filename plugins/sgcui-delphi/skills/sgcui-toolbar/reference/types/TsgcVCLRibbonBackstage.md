# TsgcVCLRibbonBackstage

kind: class
unit: sgcToolbar_Ribbon_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `Ribbon: TsgcVCLRibbon (read-only)` | [TsgcVCLRibbon](./TsgcVCLRibbon.md) |
| `Nav: TsgcVCLRibbonBackstageNav (read-only)` | [TsgcVCLRibbonBackstageNav](./TsgcVCLRibbonBackstageNav.md) |
| `Pages[Index: Integer]: TsgcVCLRibbonBackstagePage (read-only)` | [TsgcVCLRibbonBackstagePage](./TsgcVCLRibbonBackstagePage.md) |
| `PageCount: Integer (read-only)` | `Integer` |
| `ActivePageIndex: Integer` | `Integer` |
| `ActivePage: TsgcVCLRibbonBackstagePage` | [TsgcVCLRibbonBackstagePage](./TsgcVCLRibbonBackstagePage.md) |
| `Color` |  |
| `Font: TFont` | `TFont` |
| `ParentFont: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |

## Methods

```pascal
procedure GetChildren(Proc: TGetChildProc; Root: TComponent);
procedure ExecuteCommand(aIndex: Integer);
```

