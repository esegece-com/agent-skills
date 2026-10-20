# TsgcVCLRibbonBackstage

unit: sgcToolbar_Ribbon_VCL

Add `sgcToolbar_Ribbon_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Ribbon: TsgcVCLRibbon (read-only)` | [TsgcVCLRibbon](../types/TsgcVCLRibbon.md) | `__property TsgcVCLRibbon * Ribbon /* read-only */;` |
| `Nav: TsgcVCLRibbonBackstageNav (read-only)` | [TsgcVCLRibbonBackstageNav](../types/TsgcVCLRibbonBackstageNav.md) | `__property TsgcVCLRibbonBackstageNav * Nav /* read-only */;` |
| `Pages[Index: Integer]: TsgcVCLRibbonBackstagePage (read-only)` | [TsgcVCLRibbonBackstagePage](../types/TsgcVCLRibbonBackstagePage.md) | `__property TsgcVCLRibbonBackstagePage * Pages[Index: Integer] /* read-only */;` |
| `PageCount: Integer (read-only)` | `Integer` | `__property int PageCount /* read-only */;` |
| `ActivePageIndex: Integer` | `Integer` | `__property int ActivePageIndex;` |
| `ActivePage: TsgcVCLRibbonBackstagePage` | [TsgcVCLRibbonBackstagePage](../types/TsgcVCLRibbonBackstagePage.md) | `__property TsgcVCLRibbonBackstagePage * ActivePage;` |
| `Color` |  | `__property Color;` |
| `Font: TFont` | `TFont` | `__property TFont * Font;` |
| `ParentFont: Boolean` | `Boolean` | `__property bool ParentFont;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |

## Methods

Delphi

```pascal
procedure GetChildren(Proc: TGetChildProc; Root: TComponent);
procedure ExecuteCommand(aIndex: Integer);
```

C++Builder

```cpp
void __fastcall GetChildren(TGetChildProc Proc, TComponent * Root);
void __fastcall ExecuteCommand(int aIndex);
```

