# TsgcFMXRibbonBackstage

unit: sgcToolbar_Ribbon_FMX

Add `sgcToolbar_Ribbon_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Ribbon: TsgcFMXRibbon (read-only)` | [TsgcFMXRibbon](../types/TsgcFMXRibbon.md) | `__property TsgcFMXRibbon * Ribbon /* read-only */;` |
| `Nav: TsgcFMXRibbonBackstageNav (read-only)` | [TsgcFMXRibbonBackstageNav](../types/TsgcFMXRibbonBackstageNav.md) | `__property TsgcFMXRibbonBackstageNav * Nav /* read-only */;` |
| `Pages[Index: Integer]: TsgcFMXRibbonBackstagePage (read-only)` | [TsgcFMXRibbonBackstagePage](../types/TsgcFMXRibbonBackstagePage.md) | `__property TsgcFMXRibbonBackstagePage * Pages[Index: Integer] /* read-only */;` |
| `PageCount: Integer (read-only)` | `Integer` | `__property int PageCount /* read-only */;` |
| `ActivePageIndex: Integer` | `Integer` | `__property int ActivePageIndex;` |
| `ActivePage: TsgcFMXRibbonBackstagePage` | [TsgcFMXRibbonBackstagePage](../types/TsgcFMXRibbonBackstagePage.md) | `__property TsgcFMXRibbonBackstagePage * ActivePage;` |
| `Color: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor Color;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |

## Methods

Delphi

```pascal
procedure ExecuteCommand(aIndex: Integer);
function HandleKey(var Key: Word; var KeyChar: WideChar; Shift: TShiftState): Boolean;
```

C++Builder

```cpp
void __fastcall ExecuteCommand(int aIndex);
bool __fastcall HandleKey(unsigned short &Key, wchar_t &KeyChar, TShiftState Shift);
```

