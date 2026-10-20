# TsgcPDFTimestampEvent

kind: event handler type
unit: sgcPDF_Signatures

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const ADigest: TBytes; AHashAlgorithm: TsgcPDFSignatureHashAlgorithm; var AToken: TBytes) of object
```

