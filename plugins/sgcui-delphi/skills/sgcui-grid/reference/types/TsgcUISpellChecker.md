# TsgcUISpellChecker

kind: class
unit: sgcUICore_Spell

## Properties

| Delphi | Type |
| --- | --- |
| `Version: Integer (read-only)` | `Integer` |
| `Active: Boolean` | `Boolean` |
| `Dictionaries: TsgcUISpellDictionaries` | [TsgcUISpellDictionaries](./TsgcUISpellDictionaries.md) |
| `DefaultLanguage: string` | `string` |
| `Options: TsgcUISpellOptions` | `TsgcUISpellOptions` |
| `MaxSuggestions: Integer` | `Integer` |
| `UserDictionaryFile: string` | `string` |
| `AutoSaveUserDictionary: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnCheckWord: TsgcUISpellCheckWordEvent` | [TsgcUISpellCheckWordEvent](./TsgcUISpellCheckWordEvent.md) |
| `OnGetSuggestions: TsgcUISpellGetSuggestionsEvent` | [TsgcUISpellGetSuggestionsEvent](./TsgcUISpellGetSuggestionsEvent.md) |
| `OnAddWord: TsgcUISpellWordEvent` | [TsgcUISpellWordEvent](./TsgcUISpellWordEvent.md) |
| `OnIgnoreWord: TsgcUISpellWordEvent` | [TsgcUISpellWordEvent](./TsgcUISpellWordEvent.md) |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Loaded;
function CheckWord(const aWord: TsgcUISpellString; const aLanguage: string = ''): Boolean;
procedure CheckText(const aText: TsgcUISpellString; const aLanguage: string; var aRanges: TsgcUISpellRanges; aIgnoreOnce: TsgcUISpellIgnoreOnce = nil; aOwner: TObject = nil; aSkipAt: Integer = -1);
function GetSuggestions(const aWord: TsgcUISpellString; const aLanguage: string; var aSuggestions: TsgcUISpellWords): Integer;
function NextWord(const aText: TsgcUISpellString; var aOffset: Integer; out aStart, aLength: Integer): Boolean;
function WordAt(const aText: TsgcUISpellString; aOffset: Integer; out aStart, aLength: Integer): Boolean;
procedure BuildMenu(const aWord: TsgcUISpellString; const aLanguage: string; var aItems: TsgcUISpellMenuItems);
procedure AddWord(const aWord: TsgcUISpellString);
procedure RemoveWord(const aWord: TsgcUISpellString);
function HasUserWord(const aWord: TsgcUISpellString): Boolean;
function UserWordCount: Integer;
function UserWord(aIndex: Integer): TsgcUISpellString;
procedure ClearUserWords;
procedure LoadUserDictionary(const aFileName: string);
procedure LoadUserDictionaryFromStream(aStream: TStream);
procedure SaveUserDictionary(const aFileName: string);
procedure SaveUserDictionaryToStream(aStream: TStream);
procedure IgnoreWord(const aWord: TsgcUISpellString);
function IsIgnored(const aWord: TsgcUISpellString): Boolean;
procedure ClearIgnored;
procedure AddChangeListener(aEvent: TNotifyEvent);
procedure RemoveChangeListener(aEvent: TNotifyEvent);
procedure BeginUpdate;
procedure EndUpdate;
```

