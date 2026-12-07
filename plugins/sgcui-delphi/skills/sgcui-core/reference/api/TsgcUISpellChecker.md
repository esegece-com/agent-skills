# TsgcUISpellChecker

unit: sgcUICore_Spell

Add `sgcUICore_Spell` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Version: Integer (read-only)` | `Integer` | `__property int Version /* read-only */;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Dictionaries: TsgcUISpellDictionaries` | [TsgcUISpellDictionaries](../types/TsgcUISpellDictionaries.md) | `__property TsgcUISpellDictionaries * Dictionaries;` |
| `DefaultLanguage: string` | `string` | `__property UnicodeString DefaultLanguage;` |
| `Options: TsgcUISpellOptions` | `TsgcUISpellOptions` | `__property TsgcUISpellOptions Options;` |
| `MaxSuggestions: Integer` | `Integer` | `__property int MaxSuggestions;` |
| `UserDictionaryFile: string` | `string` | `__property UnicodeString UserDictionaryFile;` |
| `AutoSaveUserDictionary: Boolean` | `Boolean` | `__property bool AutoSaveUserDictionary;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnCheckWord: TsgcUISpellCheckWordEvent` | [TsgcUISpellCheckWordEvent](../types/TsgcUISpellCheckWordEvent.md) | `__property TsgcUISpellCheckWordEvent OnCheckWord;` |
| `OnGetSuggestions: TsgcUISpellGetSuggestionsEvent` | [TsgcUISpellGetSuggestionsEvent](../types/TsgcUISpellGetSuggestionsEvent.md) | `__property TsgcUISpellGetSuggestionsEvent OnGetSuggestions;` |
| `OnAddWord: TsgcUISpellWordEvent` | [TsgcUISpellWordEvent](../types/TsgcUISpellWordEvent.md) | `__property TsgcUISpellWordEvent OnAddWord;` |
| `OnIgnoreWord: TsgcUISpellWordEvent` | [TsgcUISpellWordEvent](../types/TsgcUISpellWordEvent.md) | `__property TsgcUISpellWordEvent OnIgnoreWord;` |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` |

## Methods

Delphi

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

C++Builder

```cpp
void __fastcall Loaded();
bool __fastcall CheckWord(const TsgcUISpellString aWord, const UnicodeString aLanguage = '');
void __fastcall CheckText(const TsgcUISpellString aText, const UnicodeString aLanguage, TsgcUISpellRanges &aRanges, TsgcUISpellIgnoreOnce * aIgnoreOnce = nil, TObject * aOwner = nil, int aSkipAt = -1);
int __fastcall GetSuggestions(const TsgcUISpellString aWord, const UnicodeString aLanguage, TsgcUISpellWords &aSuggestions);
bool __fastcall NextWord(const TsgcUISpellString aText, int &aOffset, int &aStart, int &aLength);
bool __fastcall WordAt(const TsgcUISpellString aText, int aOffset, int &aStart, int &aLength);
void __fastcall BuildMenu(const TsgcUISpellString aWord, const UnicodeString aLanguage, TsgcUISpellMenuItems &aItems);
void __fastcall AddWord(const TsgcUISpellString aWord);
void __fastcall RemoveWord(const TsgcUISpellString aWord);
bool __fastcall HasUserWord(const TsgcUISpellString aWord);
int __fastcall UserWordCount();
TsgcUISpellString __fastcall UserWord(int aIndex);
void __fastcall ClearUserWords();
void __fastcall LoadUserDictionary(const UnicodeString aFileName);
void __fastcall LoadUserDictionaryFromStream(TStream * aStream);
void __fastcall SaveUserDictionary(const UnicodeString aFileName);
void __fastcall SaveUserDictionaryToStream(TStream * aStream);
void __fastcall IgnoreWord(const TsgcUISpellString aWord);
bool __fastcall IsIgnored(const TsgcUISpellString aWord);
void __fastcall ClearIgnored();
void __fastcall AddChangeListener(TNotifyEvent aEvent);
void __fastcall RemoveChangeListener(TNotifyEvent aEvent);
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
```

