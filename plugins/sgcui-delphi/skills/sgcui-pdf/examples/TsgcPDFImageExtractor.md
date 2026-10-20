# TsgcPDFImageExtractor - Example

Extracted from `frmMain.pas` in the **PDF/Delphi/PDFImageExtract** demo: the interface `uses` clause, the `TsgcPDFImageExtractor` instance declarations and the routines that use them.

API reference: [TsgcPDFImageExtractor](../reference/api/TsgcPDFImageExtractor.md)
Source demo: `PDF/Delphi/PDFImageExtract` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs, StdCtrls,
  ExtCtrls, jpeg,
  // sgc
  sgcPDF_Types, sgcPDF_Document, sgcPDF_Fonts, sgcPDF_ImageExtract;

    FExtractor: TsgcPDFImageExtractor;

procedure TformMain.FormCreate(Sender: TObject);
begin
  dlgOpen.Filter := 'PDF Files|*.pdf|All Files|*.*';
  FExtractor := TsgcPDFImageExtractor.Create;
  if FindCmdLineSwitch('selftest', ['-', '/'], True) then
    RunSelfTest(ParamStr(2));
end;

procedure TformMain.FormDestroy(Sender: TObject);
begin
  FExtractor.Free;
  FDocument.Free;
end;

procedure TformMain.OpenDocument(const aFileName: string);
var
  i: Integer;
  vItem: TsgcPDFImageItem;
begin
  FExtractor.Document := nil;
  FreeAndNil(FDocument);
  FDocument := TsgcPDFDocument.Create;
  FDocument.LoadFromFile(aFileName);
  FExtractor.UniqueOnly := chkUnique.Checked;
  FExtractor.Document := FDocument;
  FExtractor.Scan;
  Log(Format('%s: %d page(s), %d image(s)', [ExtractFileName(aFileName),
    FExtractor.PageCount, FExtractor.Count]));
  for i := 0 to FExtractor.Count - 1 do
  begin
    vItem := FExtractor[i];
    Log(Format('  [%d] page %d, %s, %d x %d, %d bpc, colour space %s, ' +
      'filter %s, object %d', [i, vItem.PageIndex + 1, string(vItem.Name),
      vItem.Width, vItem.Height, vItem.BitsPerComponent,
      string(vItem.ColorSpace), string(vItem.Filters), vItem.ObjectNumber]));
  end;
end;

procedure TformMain.ExtractImage(aIndex: Integer; const aFileName: string);
var
  oStream: TFileStream;
begin
  oStream := TFileStream.Create(aFileName, fmCreate);
  try
    FExtractor.SaveToStream(aIndex, oStream, SelectedFormat);
  finally
    oStream.Free;
  end;
  Log('Image ' + IntToStr(aIndex) + ' saved to ' + aFileName);
end;

procedure TformMain.ExtractAll(const aFolder: string);
var
  i, vCount: Integer;
begin
  vCount := FExtractor.ExtractAll(aFolder, SelectedFormat);
  Log(IntToStr(vCount) + ' image file(s) written to ' + aFolder);
  for i := 0 to FExtractor.Errors.Count - 1 do
    Log('  Error: ' + FExtractor.Errors[i]);
end;

procedure TformMain.btnExtractClick(Sender: TObject);
var
  vIndex: Integer;
begin
  vIndex := StrToIntDef(edtIndex.Text, -1);
  if (vIndex < 0) or (vIndex >= FExtractor.Count) then
  begin
    Log('Open a PDF and enter a valid image index.');
    Exit;
  end;
  if (SelectedFormat = pifJPEG) or
    ((SelectedFormat = pifAuto) and FExtractor.CanSaveAsJPEG(vIndex)) then
  begin
    dlgSave.Filter := 'JPEG Files|*.jpg';
    dlgSave.DefaultExt := 'jpg';
  end
  else
  begin
    dlgSave.Filter := 'PNG Files|*.png';
    dlgSave.DefaultExt := 'png';
  end;
  dlgSave.FileName := 'image' + IntToStr(vIndex);
  if not dlgSave.Execute then
    Exit;
  try
    ExtractImage(vIndex, dlgSave.FileName);
  except
    on E: Exception do
      Log('Error: ' + E.Message);
  end;
end;

procedure TformMain.btnExtractAllClick(Sender: TObject);
begin
  if FExtractor.Count = 0 then
  begin
    Log('Open a PDF with images first.');
    Exit;
  end;
  // the folder of the chosen file receives all the images
  dlgSave.Filter := 'All Files|*.*';
  dlgSave.DefaultExt := '';
  dlgSave.FileName := 'choose-folder';
  if not dlgSave.Execute then
    Exit;
  try
    ExtractAll(ExtractFilePath(dlgSave.FileName));
  except
    on E: Exception do
      Log('Error: ' + E.Message);
  end;
end;

```

