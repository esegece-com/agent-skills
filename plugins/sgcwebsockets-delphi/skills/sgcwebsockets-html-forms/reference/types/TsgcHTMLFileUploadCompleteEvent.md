# TsgcHTMLFileUploadCompleteEvent

kind: event handler type
unit: sgcHTML_Component_FileUpload

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aUploadID, aFileName, aContentType: string; aSize: Int64; const aFilePath: string; var aURL, aResponse: string) of object
```

