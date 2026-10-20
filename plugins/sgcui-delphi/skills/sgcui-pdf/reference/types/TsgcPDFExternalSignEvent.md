# TsgcPDFExternalSignEvent

kind: event handler type
unit: sgcPDF_Signatures

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const AData: TBytes; const ADigest: TBytes; var ASignature: TBytes) of object
```

