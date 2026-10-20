# TsgcCommandPaletteFilterEvent

kind: event handler type
unit: sgcNavigation_Palette

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aInfo: TsgcUICommandInfo; const aQuery: string; var aScore: Integer; var aAccept: Boolean) of object
```

