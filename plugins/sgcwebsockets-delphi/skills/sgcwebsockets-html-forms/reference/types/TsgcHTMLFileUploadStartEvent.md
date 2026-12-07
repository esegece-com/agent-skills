# TsgcHTMLFileUploadStartEvent

kind: event handler type
unit: sgcHTML_Component_FileUpload

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aFileName, aContentType: string; aSize: Int64; var aAccept: Boolean; var aError: string) of object
```

