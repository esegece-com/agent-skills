# TsgcReportPreviewFMX - Example

Extracted from `frmMainFMX.pas` in the **Reports/Delphi/ReportMobileFMX** demo: the interface `uses` clause, the `TsgcReportPreviewFMX` instance declarations and the routines that use them.

API reference: [TsgcReportPreviewFMX](../reference/api/TsgcReportPreviewFMX.md)
Source demo: `Reports/Delphi/ReportMobileFMX` (file `frmMainFMX.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.IOUtils,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.StdCtrls,
  FMX.Controls.Presentation,
  // sgc
  sgcReports_Types, sgcReports_Model, sgcReports_Data, sgcReports_Fonts,
  sgcReports_Fluent, sgcReports_Preview_FMX;

    FPreview: TsgcReportPreviewFMX;

procedure TformMainFMX.FormCreate(Sender: TObject);
begin
  LoadFonts;
  BuildReport;
  // the preview renders the report through the engine of the builder
  FPreview := TsgcReportPreviewFMX.Create(Self);
  FPreview.Parent := Self;
  FPreview.Align := TAlignLayout.Client;
  FPreview.FontManager := FFonts;
  FPreview.Engine := FBuilder.Engine;
  FPreview.Prepare;
end;

procedure TformMainFMX.FormDestroy(Sender: TObject);
begin
  if Assigned(FPreview) then
    FPreview.Engine := nil;
  FreeAndNil(FBuilder);
  FreeAndNil(FFonts);
end;

```

