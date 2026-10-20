# TsgcPDFEditor - Example

Extracted from `frmMain.pas` in the **PDF/Delphi/MigrateFromQuickPDF** demo: the interface `uses` clause, the `TsgcPDFEditor` instance declarations and the routines that use them.

API reference: [TsgcPDFEditor](../reference/api/TsgcPDFEditor.md)
Source demo: `PDF/Delphi/MigrateFromQuickPDF` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ShellAPI,
  // sgc
  sgcPDF_Types, sgcPDF_Fonts, sgcPDF_Document, sgcPDF_Encryption,
  sgcPDF_Editor, sgcPDF_Renderer_GDI;

  oEditor: TsgcPDFEditor;

procedure TformMain.btnWatermarkClick(Sender: TObject);
var
  oEditor: TsgcPDFEditor;
  vOptions: TsgcPDFWatermarkOptions;
  i: Integer;
begin
  { Replaces Quick PDF Library: LoadFromFile, then for every page SelectPage
    + SetTransparency + SetTextColor + DrawText (the watermark and the
    stamp), SaveToFile }
  try
    NeedInputs;
    oEditor := TsgcPDFEditor.Create;
    try
      oEditor.LoadFromFile(OutFile('input_a.pdf'));
      vOptions.Text := 'CONFIDENTIAL';
      vOptions.Font := sfHelveticaBold;
      vOptions.FontSize := 72;
      vOptions.Rotation := 45;
      vOptions.Opacity := 0.3;
      vOptions.R := 0.8;
      vOptions.G := 0.1;
      vOptions.B := 0.1;
      oEditor.AddWatermarkAllPages(vOptions);
      // a stamp in the top right corner of every page
      for i := 0 to oEditor.Document.PageCount - 1 do
        oEditor.AddTextColor(i, 'APPROVED', 440, 800, sfHelveticaBold, 16,
          0.0, 0.5, 0.0);
      oEditor.SaveToFile(OutFile('watermarked.pdf'));
    finally
      oEditor.Free;
    end;
    Log('Watermark: watermarked.pdf');
    Check(sgcPDFGetPageCount(OutFile('watermarked.pdf')) = 2,
      'watermarked.pdf has 2 pages');
  except
    on E: Exception do
      LogError('Watermark', E);
  end;
end;

```

