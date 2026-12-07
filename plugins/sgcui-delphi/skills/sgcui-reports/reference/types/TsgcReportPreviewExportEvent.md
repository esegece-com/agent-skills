# TsgcReportPreviewExportEvent

kind: event handler type
unit: sgcReports_Preview_VCL

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aFormat: TsgcReportPreviewExportFormat; aExport: TComponent; var aFileName: string; var aCancel: Boolean) of object
```

