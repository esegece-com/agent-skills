# TsgcRichCommandImageEvent

kind: event handler type
unit: sgcRichEdit_Commands

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aCommand: TsgcRichEditCommand; var aImage: TsgcUIImage; var aHandled: Boolean) of object
```

