# TsgcPDFLoadProgressEvent

kind: event handler type
unit: sgcPDF_Document

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; AStage: TsgcPDFLoadStage; APosition, ATotal: Integer; var ACancel: Boolean) of object
```

