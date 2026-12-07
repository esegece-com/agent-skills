# TsgcUISpellDictionaryItem

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `string AffFile { get; set; }` | `string` |
| `string DicFile { get; set; }` | `string` |
| `TsgcUISpellDictionary Dictionary { get; }` | `TsgcUISpellDictionary` |
| `string Language { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `bool Loaded { get; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void LoadFromFiles(string aAffFile, string aDicFile)` | `void` |
| `void LoadFromStreams(Stream aAff, Stream aDic)` | `void` |
| `void Unload()` | `void` |

