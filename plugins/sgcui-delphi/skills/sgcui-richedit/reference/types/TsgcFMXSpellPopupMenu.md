# TsgcFMXSpellPopupMenu

kind: class
unit: sgcUICore_Spell_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `MenuWord: TsgcUISpellString (read-only)` | `TsgcUISpellString` |
| `MenuStart: Integer (read-only)` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnExecute: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function Prepare(aChecker: TsgcUISpellChecker; const aWord: TsgcUISpellString; const aLanguage: string; aIgnoreOnce: TsgcUISpellIgnoreOnce; aIgnoreOwner: TObject; aStart: Integer; aOnReplace: TsgcUISpellReplaceEvent): Boolean;
```

