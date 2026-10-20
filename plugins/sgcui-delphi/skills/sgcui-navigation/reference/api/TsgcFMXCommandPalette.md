# TsgcFMXCommandPalette

unit: sgcNavigation_Palette_FMX

Add `sgcNavigation_Palette_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Visible: Boolean (read-only)` | `Boolean` | `__property bool Visible /* read-only */;` |
| `Model: TsgcCommandPaletteModel (read-only)` | [TsgcCommandPaletteModel](../types/TsgcCommandPaletteModel.md) | `__property TsgcCommandPaletteModel * Model /* read-only */;` |
| `Controller: TsgcCommandPaletteController (read-only)` | [TsgcCommandPaletteController](../types/TsgcCommandPaletteController.md) | `__property TsgcCommandPaletteController * Controller /* read-only */;` |
| `Popup: TsgcFMXCommandPalettePopup (read-only)` | [TsgcFMXCommandPalettePopup](../types/TsgcFMXCommandPalettePopup.md) | `__property TsgcFMXCommandPalettePopup * Popup /* read-only */;` |
| `Recent: TStrings` | `TStrings` | `__property TStrings * Recent;` |
| `Commands: TsgcCommandPaletteCommands` | [TsgcCommandPaletteCommands](../types/TsgcCommandPaletteCommands.md) | `__property TsgcCommandPaletteCommands * Commands;` |
| `Sources: TsgcCommandPaletteSources` | [TsgcCommandPaletteSources](../types/TsgcCommandPaletteSources.md) | `__property TsgcCommandPaletteSources * Sources;` |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` |
| `MaxRecent: Integer` | `Integer` | `__property int MaxRecent;` |
| `ShowDisabled: Boolean` | `Boolean` | `__property bool ShowDisabled;` |
| `ShowCategory: Boolean` | `Boolean` | `__property bool ShowCategory;` |
| `ShowIcons: Boolean` | `Boolean` | `__property bool ShowIcons;` |
| `Placeholder: string` | `string` | `__property UnicodeString Placeholder;` |
| `ShortCut: TShortCut` | `TShortCut` | `__property TShortCut ShortCut;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Width: Integer` | `Integer` | `__property int Width;` |
| `MaxVisibleRows: Integer` | `Integer` | `__property int MaxVisibleRows;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnExecute: TsgcCommandPaletteExecuteEvent` | [TsgcCommandPaletteExecuteEvent](../types/TsgcCommandPaletteExecuteEvent.md) | `__property TsgcCommandPaletteExecuteEvent OnExecute;` |
| `OnFilter: TsgcCommandPaletteFilterEvent` | [TsgcCommandPaletteFilterEvent](../types/TsgcCommandPaletteFilterEvent.md) | `__property TsgcCommandPaletteFilterEvent OnFilter;` |
| `OnShow: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnShow;` |
| `OnClose: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClose;` |

## Methods

Delphi

```pascal
procedure Show;
procedure Close;
function HandleFormKey(var Key: Word; var KeyChar: System.WideChar; Shift: TShiftState): Boolean;
function SaveRecent: string;
function LoadRecent(const aJSON: string): Boolean;
```

C++Builder

```cpp
void __fastcall Show();
void __fastcall Close();
bool __fastcall HandleFormKey(unsigned short &Key, System.WideChar &KeyChar, TShiftState Shift);
UnicodeString __fastcall SaveRecent();
bool __fastcall LoadRecent(const UnicodeString aJSON);
```

