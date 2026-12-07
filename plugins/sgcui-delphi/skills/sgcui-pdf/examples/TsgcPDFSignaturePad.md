# TsgcPDFSignaturePad - Example

Extracted from `frmMain.pas` in the **PDF/Delphi/SignaturePad** demo: the interface `uses` clause, the `TsgcPDFSignaturePad` instance declarations and the routines that use them.

API reference: [TsgcPDFSignaturePad](../reference/api/TsgcPDFSignaturePad.md)
Source demo: `PDF/Delphi/SignaturePad` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
  // sgc
  sgcPDF_Types, sgcPDF_Signatures, sgcPDF_SignaturePad_VCL;

    FPad: TsgcPDFSignaturePad;

procedure TformMain.FormCreate(Sender: TObject);
var
  vPFX: string;
begin
  FPad := TsgcPDFSignaturePad.Create(Self);
  FPad.Parent := pnlPad;
  FPad.Align := alClient;
  FPad.GuideText := 'Sign here';
  FPad.OnChange := DoPadChange;

  cboPenColor.ItemIndex := 0;
  cboPenWidth.ItemIndex := 1;
  FPad.PenColor := CS_PEN_COLORS[0];
  FPad.PenWidth := CS_PEN_WIDTHS[1];
  chkPressure.Checked := FPad.PressureSensitive;
  chkVelocity.Checked := FPad.VelocitySensitive;

  dlgOpenPDF.Filter := 'PDF files (*.pdf)|*.pdf';
  dlgOpenPFX.Filter := 'PFX certificates (*.pfx;*.p12)|*.pfx;*.p12';

  // the QA certificate is the default when the demo runs from the source
  // tree; any PFX and its password can be used instead
  vPFX := DoFindFixturePFX;
  if vPFX <> '' then
  begin
    edtPFX.Text := vPFX;
    edtPassword.Text := CS_FIXTURE_PASSWORD;
  end;
  edtReason.Text := 'Document approval';
  edtLocation.Text := 'Office';

  DoUpdateState;
  ActiveControl := FPad;
end;

procedure TformMain.DoUpdateState;
begin
  btnUndo.Enabled := FPad.CanUndo;
  btnRedo.Enabled := FPad.CanRedo;
  btnClear.Enabled := not FPad.IsEmpty;
  btnSavePNG.Enabled := not FPad.IsEmpty;
  btnSaveSVG.Enabled := not FPad.IsEmpty;
  btnSignPDF.Enabled := not FPad.IsEmpty;
  if FPad.IsEmpty then
    lblStatus.Caption :=
      'Sign with the mouse, a pen or a finger. Ctrl+Z undoes a stroke.'
  else
    lblStatus.Caption := 'Strokes: ' + IntToStr(FPad.Model.StrokeCount) + '.';
end;

procedure TformMain.cboPenColorChange(Sender: TObject);
begin
  if cboPenColor.ItemIndex >= 0 then
    FPad.PenColor := CS_PEN_COLORS[cboPenColor.ItemIndex];
end;

procedure TformMain.cboPenWidthChange(Sender: TObject);
begin
  if cboPenWidth.ItemIndex >= 0 then
    FPad.PenWidth := CS_PEN_WIDTHS[cboPenWidth.ItemIndex];
end;

procedure TformMain.chkPressureClick(Sender: TObject);
begin
  FPad.PressureSensitive := chkPressure.Checked;
end;

procedure TformMain.chkVelocityClick(Sender: TObject);
begin
  FPad.VelocitySensitive := chkVelocity.Checked;
end;

procedure TformMain.btnClearClick(Sender: TObject);
begin
  // Clear can be undone too
  FPad.Clear;
end;

procedure TformMain.btnUndoClick(Sender: TObject);
begin
  FPad.Undo;
end;

procedure TformMain.btnRedoClick(Sender: TObject);
begin
  FPad.Redo;
end;

procedure TformMain.btnSavePNGClick(Sender: TObject);
begin
  dlgSave.Filter := 'PNG images (*.png)|*.png';
  dlgSave.DefaultExt := 'png';
  dlgSave.FileName := 'signature.png';
  if not dlgSave.Execute then
    Exit;
  // two image pixels per pad pixel, cropped to the ink, transparent
  FPad.SaveToPNG(dlgSave.FileName, 2);
  lblStatus.Caption := 'Saved ' + ExtractFileName(dlgSave.FileName) + '.';
end;

procedure TformMain.btnSaveSVGClick(Sender: TObject);
begin
  dlgSave.Filter := 'SVG images (*.svg)|*.svg';
  dlgSave.DefaultExt := 'svg';
  dlgSave.FileName := 'signature.svg';
  if not dlgSave.Execute then
    Exit;
  FPad.SaveToSVG(dlgSave.FileName, True);
  lblStatus.Caption := 'Saved ' + ExtractFileName(dlgSave.FileName) + '.';
end;

procedure TformMain.btnSignPDFClick(Sender: TObject);
var
  oHandler: TsgcPDFSignatureHandler;
  vInfo: TsgcPDFCertificateInfo;
  vInput, vOutput, vPFX: string;
begin
  if FPad.IsEmpty then
  begin
    ShowMessage('Draw a signature on the pad first.');
    Exit;
  end;
  vPFX := Trim(edtPFX.Text);
  if (vPFX = '') or not FileExists(vPFX) then
  begin
    if not dlgOpenPFX.Execute then
      Exit;
    vPFX := dlgOpenPFX.FileName;
    edtPFX.Text := vPFX;
  end;
  if not dlgOpenPDF.Execute then
    Exit;
  vInput := dlgOpenPDF.FileName;

  dlgSave.Filter := 'PDF files (*.pdf)|*.pdf';
  dlgSave.DefaultExt := 'pdf';
  dlgSave.InitialDir := ExtractFilePath(vInput);
  dlgSave.FileName := ChangeFileExt(ExtractFileName(vInput), '') +
    '_signed.pdf';
  if not dlgSave.Execute then
    Exit;
  vOutput := dlgSave.FileName;
  if SameText(ExpandFileName(vOutput), ExpandFileName(vInput)) then
  begin
    ShowMessage('Choose a new file for the signed PDF.');
    Exit;
  end;

  memoLog.Clear;
  DoLog('Signing ' + ExtractFileName(vInput));
  oHandler := TsgcPDFSignatureHandler.Create;
  try
    try
      oHandler.LoadCertificateFromPFX(vPFX,
        TsgcPDFAnsiString(edtPassword.Text));
      vInfo := oHandler.GetCertificateInfo;
      DoLog('Certificate: ' + string(vInfo.SubjectName));
      DoLog('Issuer: ' + string(vInfo.IssuerName));

      oHandler.SignerName := vInfo.SubjectName;
      oHandler.Reason := TsgcPDFWideString(edtReason.Text);
      oHandler.Location := TsgcPDFWideString(edtLocation.Text);
      oHandler.HashAlgorithm := shaSHA256;
      // a visible field on the first page, 200 x 80 points at the bottom
      // left; the ink is fitted in it keeping its aspect
      oHandler.SetField('Signature1', 0, 50, 50, 250, 130);
      // the signature image and the vector ink of the appearance
      FPad.ApplyToSignature(oHandler);

      oHandler.SignDocument(vInput, vOutput);
      DoLog('Signed: ' + vOutput);
      lblStatus.Caption := 'Signed ' + ExtractFileName(vOutput) + '.';
    except
      on E: Exception do
      begin
        DoLog('ERROR: ' + E.Message);
        lblStatus.Caption := 'The PDF was not signed.';
      end;
    end;
  finally
    oHandler.Free;
  end;
end;

```

