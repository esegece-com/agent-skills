# TsgcPDFSignatureVerifier - Example

Extracted from `frmMain.pas` in the **PDF/Delphi/PDFSignature** demo: the interface `uses` clause, the `TsgcPDFSignatureVerifier` instance declarations and the routines that use them.

API reference: [TsgcPDFSignatureVerifier](../reference/api/TsgcPDFSignatureVerifier.md)
Source demo: `PDF/Delphi/PDFSignature` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs, StdCtrls,
  ExtCtrls,
  // sgc
  sgcPDF_Types, sgcPDF_Document, sgcPDF_Fonts, sgcPDF_Signatures;

  vVerifier: TsgcPDFSignatureVerifier;

procedure TformMain.btnVerifyClick(Sender: TObject);
var
  vVerifier: TsgcPDFSignatureVerifier;
  vCount: Integer;
  vInfo: TsgcPDFCertificateInfo;
  vValid: Boolean;
  I: Integer;
begin
  if not dlgOpen.Execute then
    Exit;

  memoLog.Clear;
  Log('Verifying signatures in: ' + ExtractFileName(dlgOpen.FileName));

  vVerifier := TsgcPDFSignatureVerifier.Create;
  try
    try
      vVerifier.LoadDocument(dlgOpen.FileName);
      vCount := vVerifier.GetSignatureCount;

      if vCount = 0 then
      begin
        Log('No digital signatures found in this PDF.');
        Exit;
      end;

      Log('Found ' + IntToStr(vCount) + ' signature(s):');
      Log('');

      for I := 0 to vCount - 1 do
      begin
        Log('Signature ' + IntToStr(I + 1) + ':');
        vInfo := vVerifier.GetSignatureInfo(I);
        Log('  Signer: ' + string(vInfo.SubjectName));
        Log('  Issuer: ' + string(vInfo.IssuerName));
        Log('  Serial: ' + string(vInfo.SerialNumber));

        vValid := vVerifier.VerifySignature(I);
        if vValid then
          Log('  Status: VALID')
        else
          Log('  Status: INVALID or could not verify');
        Log('');
      end;

      Log('Verification complete.');
    except
      on E: Exception do
      begin
        Log('');
        Log('ERROR: ' + E.Message);
      end;
    end;
  finally
    vVerifier.Free;
  end;
end;

```

