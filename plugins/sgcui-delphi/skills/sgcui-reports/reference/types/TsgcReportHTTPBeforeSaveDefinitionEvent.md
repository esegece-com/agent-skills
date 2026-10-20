# TsgcReportHTTPBeforeSaveDefinitionEvent

kind: event handler type
unit: sgcReports_HTTP

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aName: string; const aJSON: string; var aAllow: Boolean) of object
```

