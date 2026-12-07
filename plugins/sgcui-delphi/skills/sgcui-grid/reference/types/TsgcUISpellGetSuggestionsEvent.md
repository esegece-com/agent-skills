# TsgcUISpellGetSuggestionsEvent

kind: event handler type
unit: sgcUICore_Spell

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aWord: TsgcUISpellString; const aLanguage: string; var aSuggestions: TsgcUISpellWords) of object
```

