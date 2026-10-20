# TsgcPDFRedactor - Example

Extracted from `frmMain.pas` in the **PDF/Delphi/PDFRedaction** demo: the interface `uses` clause, the `TsgcPDFRedactor` instance declarations and the routines that use them.

API reference: [TsgcPDFRedactor](../reference/api/TsgcPDFRedactor.md)
Source demo: `PDF/Delphi/PDFRedaction` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs, StdCtrls,
  ExtCtrls,
  // sgc
  sgcPDF_Types, sgcPDF_Document, sgcPDF_Fonts, sgcPDF_Redaction;

  oRedactor: TsgcPDFRedactor;

procedure TformMain.Redact(const aFileName: string);
var
  oRedactor: TsgcPDFRedactor;
  vOptions: TsgcPDFRedactionOptions;
  oParts: TStringList;
  i: Integer;
begin
  oRedactor := TsgcPDFRedactor.Create;
  try
    // redact every occurrence of a text, on all the pages
    if edtSearch.Text <> '' then
      oRedactor.AddText(WideString(edtSearch.Text), chkCase.Checked,
        chkWholeWord.Checked);
    // redact an area given in PDF coordinates
    if Trim(edtArea.Text) <> '' then
    begin
      oParts := TStringList.Create;
      try
        oParts.CommaText := edtArea.Text;
        if oParts.Count <> 5 then
          raise Exception.Create('The area needs 5 values: page, left, bottom, '
            + 'right, top');
        oRedactor.AddArea(StrToInt(oParts[0]), StrToFloat(oParts[1]),
          StrToFloat(oParts[2]), StrToFloat(oParts[3]), StrToFloat(oParts[4]));
      finally
        oParts.Free;
      end;
    end;
    // options: fill color, overlay text and metadata removal
    vOptions := oRedactor.Options;
    case cboColor.ItemIndex of
      1:
        begin
          vOptions.FillColorR := 1;
          vOptions.FillColorG := 1;
          vOptions.FillColorB := 1;
        end;
      2:
        begin
          vOptions.FillColorR := 0.8;
          vOptions.FillColorG := 0;
          vOptions.FillColorB := 0;
        end;
    else
      begin
        vOptions.FillColorR := 0;
        vOptions.FillColorG := 0;
        vOptions.FillColorB := 0;
      end;
    end;
    vOptions.OverlayText := AnsiString(edtOverlay.Text);
    vOptions.OverlayFontSize := 8;
    vOptions.RemoveMetadata := chkMetadata.Checked;
    oRedactor.Options := vOptions;
    // removes the content under the areas and writes a new file
    oRedactor.Apply(FInputFile, aFileName);
    Log('Redacted PDF saved to ' + aFileName);
    Log(Format('  text matches %d, removed glyphs %d, removed paths %d, ' +
      'redacted images %d, removed annotations %d', [oRedactor.TextMatches,
      oRedactor.RemovedGlyphs, oRedactor.RemovedPaths, oRedactor.RedactedImages,
      oRedactor.RemovedAnnotations]));
    for i := 0 to oRedactor.GetLog.Count - 1 do
      Log('  ' + oRedactor.GetLog[i]);
  finally
    oRedactor.Free;
  end;
end;

```

