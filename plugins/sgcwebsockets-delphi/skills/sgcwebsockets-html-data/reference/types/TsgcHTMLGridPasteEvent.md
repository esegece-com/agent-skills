# TsgcHTMLGridPasteEvent

kind: event handler type
unit: sgcHTML_Component_Grid

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aRowIndex: Integer; const aColumnName: string; const aText: string; var aAccept: Boolean; var aResponse: string) of object
```

