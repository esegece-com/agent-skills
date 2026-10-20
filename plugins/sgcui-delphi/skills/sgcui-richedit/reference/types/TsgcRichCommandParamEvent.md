# TsgcRichCommandParamEvent

kind: event handler type
unit: sgcRichEdit_Commands

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aCommand: TsgcRichEditCommand; var aParam: TsgcRichCommandParam; var aAccept: Boolean) of object
```

