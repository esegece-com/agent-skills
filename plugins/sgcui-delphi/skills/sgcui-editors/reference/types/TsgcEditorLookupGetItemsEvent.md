# TsgcEditorLookupGetItemsEvent

kind: event handler type
unit: sgcEditors_Lookup

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aFilter: string; aItems: TStrings; var aFiltered: Boolean) of object
```

