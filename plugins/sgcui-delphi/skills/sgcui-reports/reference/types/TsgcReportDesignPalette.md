# TsgcReportDesignPalette

kind: class
unit: sgcReportDesign_Palette

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Entries[aIndex: Integer]: TsgcReportDesignPaletteEntry (read-only)` | [TsgcReportDesignPaletteEntry](./TsgcReportDesignPaletteEntry.md) |

## Methods

```pascal
procedure Rebuild;
function FindByPayload(const aPayload: string) : TsgcReportDesignPaletteEntry;
procedure GetCategories(aList: TStrings);
class function ParsePayload(const aPayload: string; out aKind: TsgcReportItemKind; out aDetail: string): Boolean;
class procedure InitItem(aDocument: TsgcReportDesignDocument; aItem: TsgcReportItem; const aPayload: string);
```

