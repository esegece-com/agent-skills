# TsgcReportPreviewFMXExportEvent

kind: event handler type
unit: sgcReports_Preview_FMX

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aFormat: TsgcReportPreviewFMXExportFormat; aExport: TComponent; var aFileName: string; var aCancel: Boolean) of object
```

