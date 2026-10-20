# TsgcPDFTextOutliner - Example

Extracted from `frmMain.pas` in the **PDF/Delphi/PDFTextOutlines** demo: the interface `uses` clause, the `TsgcPDFTextOutliner` instance declarations and the routines that use them.

API reference: [TsgcPDFTextOutliner](../reference/api/TsgcPDFTextOutliner.md)
Source demo: `PDF/Delphi/PDFTextOutlines` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs, StdCtrls,
  ExtCtrls,
  // sgc
  sgcPDF_Types, sgcPDF_Document, sgcPDF_Fonts, sgcPDF_TextOutlines,
  sgcPDF_ViewerVCL;

  oOutliner: TsgcPDFTextOutliner;

procedure TformMain.ConvertToOutlines(const aFileName: string);
var
  oOutliner: TsgcPDFTextOutliner;
  i: Integer;
begin
  FViewerOutlined.Close;
  oOutliner := TsgcPDFTextOutliner.Create;
  try
    // replaces every glyph by its outline and writes a new file
    oOutliner.Apply(FInputFile, aFileName);
    Log('Outlined PDF saved to ' + aFileName);
    Log(Format('  converted glyphs %d, substituted glyphs %d, ' +
      'skipped glyphs %d', [oOutliner.ConvertedGlyphs,
      oOutliner.SubstitutedGlyphs, oOutliner.SkippedGlyphs]));
    Log(Format('  removed glyphs %d, removed fonts %d',
      [oOutliner.RemovedGlyphs, oOutliner.RemovedFonts]));
    for i := 0 to oOutliner.GetLog.Count - 1 do
      Log('  ' + oOutliner.GetLog[i]);
  finally
    oOutliner.Free;
  end;
  Log(Format('  file size: input %d bytes, output %d bytes',
    [GetPDFSize(FInputFile), GetPDFSize(aFileName)]));
  FViewerOutlined.LoadFromFile(aFileName);
  if chkExtract.Checked then
    ExtractTextCheck(aFileName);
end;

```

