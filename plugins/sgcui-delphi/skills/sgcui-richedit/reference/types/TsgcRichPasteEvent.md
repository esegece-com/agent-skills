# TsgcRichPasteEvent

kind: event handler type
unit: sgcRichEdit_Commands

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aFragment: TsgcRichFragment; aPlainText: Boolean; var aText: TsgcRichString) of object
```

