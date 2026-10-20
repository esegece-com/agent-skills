# TsgcPDFSignatureHandler - Example

Extracted from `frmMain.pas` in the **PDF/Delphi/PDFSignature** demo: the interface `uses` clause, the `TsgcPDFSignatureHandler` instance declarations and the routines that use them.

API reference: [TsgcPDFSignatureHandler](../reference/api/TsgcPDFSignatureHandler.md)
Source demo: `PDF/Delphi/PDFSignature` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs, StdCtrls,
  ExtCtrls,
  // sgc
  sgcPDF_Types, sgcPDF_Document, sgcPDF_Fonts, sgcPDF_Signatures;

  vHandler: TsgcPDFSignatureHandler;
  vHandler: TsgcPDFSignatureHandler;

procedure TformMain.btnListCertsClick(Sender: TObject);
var
  vHandler: TsgcPDFSignatureHandler;
  vCerts: TStringList;
  I: Integer;
begin
  memoLog.Clear;
  Log('Listing certificates from Windows certificate store...');
  lstCerts.Clear;

  vHandler := TsgcPDFSignatureHandler.Create;
  try
    vCerts := vHandler.ListCertificates;
    try
      if vCerts.Count = 0 then
      begin
        Log('No certificates found in the personal store.');
        Log('Install a certificate to use digital signing.');
      end
      else
      begin
        for I := 0 to vCerts.Count - 1 do
        begin
          lstCerts.Items.Add(vCerts[I]);
          Log('  [' + IntToStr(I) + '] ' + vCerts[I]);
        end;
        Log('');
        Log('Found ' + IntToStr(vCerts.Count) + ' certificate(s).');
        Log('Select one and click "Sign PDF".');
      end;
    finally
      vCerts.Free;
    end;
  finally
    vHandler.Free;
  end;
end;

procedure TformMain.btnSignClick(Sender: TObject);
var
  vHandler: TsgcPDFSignatureHandler;
  vCertName: string;
  vCertInfo: TsgcPDFCertificateInfo;
begin
  if lstCerts.ItemIndex < 0 then
  begin
    ShowMessage('Please list certificates and select one first.');
    Exit;
  end;

  if not dlgOpen.Execute then
    Exit;

  memoLog.Clear;
  vCertName := lstCerts.Items[lstCerts.ItemIndex];
  Log('Signing PDF: ' + ExtractFileName(dlgOpen.FileName));
  Log('Certificate: ' + vCertName);

  vHandler := TsgcPDFSignatureHandler.Create;
  try
    try
      { Load certificate }
      vHandler.LoadCertificateFromStore(WideString(vCertName));
      vCertInfo := vHandler.GetCertificateInfo;
      Log('Certificate loaded:');
      Log('  Subject: ' + string(vCertInfo.SubjectName));
      Log('  Issuer: ' + string(vCertInfo.IssuerName));
      Log('  Valid: ' + DateToStr(vCertInfo.NotBefore) + ' - ' +
        DateToStr(vCertInfo.NotAfter));

      { Set signature properties }
      vHandler.Reason := WideString(edtReason.Text);
      vHandler.Location := WideString(edtLocation.Text);
      vHandler.SignerName := WideString(vCertName);
      vHandler.HashAlgorithm := shaSHA256;

      { Set visible signature field }
      vHandler.SetField('Signature1', 0, 50, 50, 250, 100);

      { Sign and save }
      if dlgSave.Execute then
      begin
        vHandler.SignDocument(dlgOpen.FileName, dlgSave.FileName);
        Log('');
        Log('PDF signed successfully!');
        Log('Saved to: ' + dlgSave.FileName);
        Log('Done!');
      end;
    except
      on E: Exception do
      begin
        Log('');
        Log('ERROR: ' + E.Message);
      end;
    end;
  finally
    vHandler.Free;
  end;
end;

```

