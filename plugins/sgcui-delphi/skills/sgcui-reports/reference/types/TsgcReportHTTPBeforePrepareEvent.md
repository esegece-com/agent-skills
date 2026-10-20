# TsgcReportHTTPBeforePrepareEvent

kind: event handler type
unit: sgcReports_HTTP

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aName: string; aEngine: TsgcReportEngine; aParams: TStrings; var aAllow: Boolean) of object
```

