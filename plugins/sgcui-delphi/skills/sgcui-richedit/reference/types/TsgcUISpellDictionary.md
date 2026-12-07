# TsgcUISpellDictionary

kind: class
unit: sgcUICore_Spell_Hunspell

## Properties

| Delphi | Type |
| --- | --- |
| `WordCount: Integer (read-only)` | `Integer` |
| `Encoding: string (read-only)` | `string` |
| `FlagMode: TsgcUISpellFlagMode (read-only)` | `TsgcUISpellFlagMode` |
| `TryChars: TsgcUISpellString (read-only)` | `TsgcUISpellString` |
| `KeyRows: TsgcUISpellString (read-only)` | `TsgcUISpellString` |
| `WordChars: TsgcUISpellString (read-only)` | `TsgcUISpellString` |
| `LanguageTag: string (read-only)` | `string` |

## Methods

```pascal
procedure Clear;
procedure LoadFromStreams(aAff, aDic: TStream);
procedure LoadFromFiles(const aAffFile, aDicFile: string);
function Check(const aWord: TsgcUISpellString): Boolean;
function Lookup(const aWord: TsgcUISpellString): TsgcUISpellLookupResult;
function CanSuggest(const aWord: TsgcUISpellString): Boolean;
function IsKeepCase(const aWord: TsgcUISpellString): Boolean;
function InputConvert(const aWord: TsgcUISpellString): TsgcUISpellString;
function OutputConvert(const aWord: TsgcUISpellString): TsgcUISpellString;
function IsWordChar(aChar: WideChar): Boolean;
function RepCount: Integer;
function RepFrom(aIndex: Integer): TsgcUISpellString;
function RepTo(aIndex: Integer): TsgcUISpellString;
function MapCount: Integer;
function MapGroup(aIndex: Integer): TsgcUISpellWords;
```

