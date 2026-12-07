# TsgcUISpellDictionaryItem

kind: class
unit: sgcUICore_Spell

## Properties

| Delphi | Type |
| --- | --- |
| `Dictionary: TsgcUISpellDictionary (read-only)` | [TsgcUISpellDictionary](./TsgcUISpellDictionary.md) |
| `Loaded: Boolean (read-only)` | `Boolean` |
| `LastError: string (read-only)` | `string` |
| `Language: string` | `string` |
| `AffFile: string` | `string` |
| `DicFile: string` | `string` |
| `Active: Boolean` | `Boolean` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure LoadFromFiles(const aAffFile, aDicFile: string);
procedure LoadFromStreams(aAff, aDic: TStream);
procedure Unload;
```

