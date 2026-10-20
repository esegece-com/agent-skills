# TsgcPDFViewerControl - Example

Extracted from `frmMain.pas` in the **Dashboard/Delphi/Suite** demo: the interface `uses` clause, the `TsgcPDFViewerControl` instance declarations and the routines that use them.

API reference: [TsgcPDFViewerControl](../reference/api/TsgcPDFViewerControl.md)
Source demo: `Dashboard/Delphi/Suite` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcDashboard_KPI,
  sgcDashboard_KPI_VCL, sgcDashboard_VCL, sgcDashboard_AI, sgcDashboard_AI_VCL,
  sgcUICore_AI_VCL,
  // sgcGrid
  sgcGrid_VCL, sgcGrid_AI,
  // sgcCharts
  sgcCharts_Types, sgcCharts_Chart, sgcCharts_Series, sgcCharts_DataSource,
  sgcCharts_VCL,
  // sgcMaps
  sgcMaps_Classes, sgcMaps_VCL,
  // sgcPDF
  sgcPDF_Types, sgcPDF_Document, sgcPDF_Canvas, sgcPDF_ViewerVCL,
  // sgcReports
  sgcReports_Types, sgcReports_Model, sgcReports_Data, sgcReports_Fluent,
  sgcReports_Preview_VCL;

    FViewer: TsgcPDFViewerControl;

procedure TFormMain.DoCreatePDF;
var
  oDoc: TsgcPDFDocument;
  oCanvas: TsgcPDFCanvas;
  oStream: TMemoryStream;
begin
  // a one page PDF built in memory with sgcPDF, then shown by the viewer
  oStream := TMemoryStream.Create;
  try
    oDoc := TsgcPDFDocument.Create;
    try
      oDoc.Info.Title := 'sgcDashboard Suite';
      oCanvas := TsgcPDFCanvas.Create(oDoc.AddPage(595, 842), pcuMillimeters);
      try
        oCanvas.Font.Name := 'Arial';
        oCanvas.Font.Size := 22;
        oCanvas.Font.Style := [pfsBold];
        oCanvas.Font.Color := sgcPDFCanvasRGB(0, 51, 102);
        oCanvas.TextOut(20, 20, 'Monthly summary');
        oCanvas.Font.Size := 12;
        oCanvas.Font.Style := [];
        oCanvas.Font.Color := sgcPDFCanvasRGB(0, 0, 0);
        oCanvas.TextOut(20, 34, 'Generated at startup with sgcPDF.');
        oCanvas.Brush.Color := sgcPDFCanvasRGB(59, 130, 246);
        oCanvas.Rectangle(20, 50, 60, 120);
        oCanvas.Brush.Color := sgcPDFCanvasRGB(16, 185, 129);
        oCanvas.Rectangle(70, 70, 110, 120);
        oCanvas.Brush.Color := sgcPDFCanvasRGB(245, 158, 11);
        oCanvas.Rectangle(120, 40, 160, 120);
        oCanvas.TextOut(20, 130, 'Q1          Q2          Q3');
      finally
        oCanvas.Free;
      end;
      oDoc.SaveToStream(oStream);
    finally
      oDoc.Free;
    end;
    FViewer := TsgcPDFViewerControl.Create(Self);
    FViewer.Parent := tilePDF;
    FViewer.Align := alClient;
    oStream.Position := 0;
    FViewer.LoadFromStream(oStream);
  finally
    oStream.Free;
  end;
end;

```

