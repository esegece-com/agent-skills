# TsgcReportProgressEvent

kind: event handler type
unit: sgcReports_Engine

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aPageCount, aRecordCount: Integer; var aCancel: Boolean) of object
```

