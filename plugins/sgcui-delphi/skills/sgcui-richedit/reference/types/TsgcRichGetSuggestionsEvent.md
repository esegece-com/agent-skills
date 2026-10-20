# TsgcRichGetSuggestionsEvent

kind: event handler type
unit: sgcRichEdit_Commands

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aWord: TsgcRichString; const aLanguage: string; aSuggestions: TStrings) of object
```

