# TsgcPDFViewerRenderProgressEvent

kind: event handler type
unit: sgcPDF_Types

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; APageIndex, APosition, ATotal: Integer; var ACancel: Boolean) of object
```

