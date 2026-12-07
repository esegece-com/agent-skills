# TsgcUISpellChecker

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `bool AutoSaveUserDictionary { get; set; }` | `bool` |
| `string DefaultLanguage { get; set; }` | `string` |
| `TsgcUISpellDictionaries Dictionaries { get; }` | [TsgcUISpellDictionaries](TsgcUISpellDictionaries.md) |
| `int MaxSuggestions { get; set; }` | `int` |
| `TsgcUISpellWordEvent OnAddWord { get; set; }` | [TsgcUISpellWordEvent](TsgcUISpellWordEvent.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUISpellCheckWordEvent OnCheckWord { get; set; }` | [TsgcUISpellCheckWordEvent](TsgcUISpellCheckWordEvent.md) |
| `TsgcUISpellGetSuggestionsEvent OnGetSuggestions { get; set; }` | [TsgcUISpellGetSuggestionsEvent](TsgcUISpellGetSuggestionsEvent.md) |
| `TsgcUISpellWordEvent OnIgnoreWord { get; set; }` | [TsgcUISpellWordEvent](TsgcUISpellWordEvent.md) |
| `TsgcUISpellOptions Options { get; set; }` | [TsgcUISpellOptions](TsgcUISpellOptions.md) |
| `string UserDictionaryFile { get; set; }` | `string` |
| `int UserWordCount { get; }` | `int` |
| `int Version { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddChangeListener(TsgcUINotifyEvent aEvent)` | `void` |
| `void AddWord(string aWord)` | `void` |
| `void BeginInit()` | `void` |
| `void BeginUpdate()` | `void` |
| `void BuildMenu(string aWord, string aLanguage, ref TsgcUISpellMenuItem[] aItems)` | `void` |
| `void CheckText(string aText, string aLanguage, ref TsgcUISpellRange[] aRanges, TsgcUISpellIgnoreOnce aIgnoreOnce, object aOwner, int aSkipAt)` | `void` |
| `bool CheckWord(string aWord, string aLanguage)` | `bool` |
| `void ClearIgnored()` | `void` |
| `void ClearUserWords()` | `void` |
| `void EndInit()` | `void` |
| `void EndUpdate()` | `void` |
| `int GetSuggestions(string aWord, string aLanguage, IList<string> aSuggestions)` | `int` |
| `bool HasUserWord(string aWord)` | `bool` |
| `void IgnoreWord(string aWord)` | `void` |
| `bool IsIgnored(string aWord)` | `bool` |
| `void LoadUserDictionary(string aFileName)` | `void` |
| `void LoadUserDictionaryFromStream(Stream aStream)` | `void` |
| `void Loaded()` | `void` |
| `bool NextWord(string aText, ref int aOffset, out int aStart, out int aLength)` | `bool` |
| `void RemoveChangeListener(TsgcUINotifyEvent aEvent)` | `void` |
| `void RemoveWord(string aWord)` | `void` |
| `void SaveUserDictionary(string aFileName)` | `void` |
| `void SaveUserDictionaryToStream(Stream aStream)` | `void` |
| `string UserWord(int aIndex)` | `string` |
| `bool WordAt(string aText, int aOffset, out int aStart, out int aLength)` | `bool` |

