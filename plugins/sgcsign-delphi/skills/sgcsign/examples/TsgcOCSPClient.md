# TsgcOCSPClient - Example

Extracted from `frmMain.pas` in the **CertificateInfo** demo: the interface `uses` clause, the `TsgcOCSPClient` instance declarations and the routines that use them.

API reference: [TsgcOCSPClient](../reference/api/TsgcOCSPClient.md)
Source demo: `CertificateInfo` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ComCtrls, WinInet,
  // sgcSign
  sgcSign_Types, sgcSign_X509, sgcSign_OCSP;

  oOCSP: TsgcOCSPClient;

procedure TFormMain.btnOCSPClick(Sender: TObject);
var
  oCert, oIssuer: TsgcX509Certificate;
  oOCSP: TsgcOCSPClient;
  vStatus: TsgcVerificationStatus;
  vResult: string;
  i: Integer;
  vURL: string;
  vData: TBytes;
begin
  oCert := nil;
  oIssuer := nil;
  oOCSP := nil;
  try
    try
      oCert := LoadCert(memoCert.Lines.Text);

      // No issuer pasted: try to auto-load it from the AIA caIssuers URL.
      if Trim(memoIssuer.Lines.Text) = '' then
      begin
        if oCert.CAIssuersURL = '' then
        begin
          lblOCSPResult.Caption :=
            'No CA Issuers URL in AIA - paste the issuing CA certificate ' +
            'in the Issuer box';
          memoOutput.Lines.Add('');
          memoOutput.Lines.Add('[OCSP] ' + lblOCSPResult.Caption);
          Exit;
        end;

        memoOutput.Lines.Add('');
        memoOutput.Lines.Add('[OCSP] Downloading issuer from CA Issuers URL: ' +
          oCert.CAIssuersURL);
        if not DownloadBytes(oCert.CAIssuersURL, vData) or (Length(vData) = 0)
        then
        begin
          lblOCSPResult.Caption :=
            'Failed to download issuer - paste the issuing CA certificate ' +
            'in the Issuer box';
          memoOutput.Lines.Add('[OCSP] ' + lblOCSPResult.Caption);
          Exit;
        end;

        oIssuer := TsgcX509Certificate.Create;
        try
          oIssuer.LoadFromDER(vData);
        except
          on E: Exception do
          begin
            FreeAndNil(oIssuer);
            lblOCSPResult.Caption :=
              'Downloaded issuer is not a raw DER certificate (maybe PKCS#7) ' +
              '- paste the issuing CA certificate in the Issuer box';
            memoOutput.Lines.Add('[OCSP] ' + lblOCSPResult.Caption);
            Exit;
          end;
        end;
        memoIssuer.Lines.Text := oIssuer.ToPEM;
        memoOutput.Lines.Add('[OCSP] Issuer downloaded and loaded.');
      end
      else
        oIssuer := LoadCert(memoIssuer.Lines.Text);

      // verify the issuer relationship before querying OCSP
      if oCert.MatchesIssuer(oIssuer, True) then
        memoOutput.Lines.Add('[OCSP] Issuer verified (MatchesIssuer = True).')
      else
        memoOutput.Lines.Add('[OCSP] WARNING: issuer does NOT match this ' +
          'certificate (MatchesIssuer = False).');

      memoOutput.Lines.Add('[OCSP] Responder URLs from AIA:');
      for i := 0 to oCert.GetAIAURLCount - 1 do
      begin
        vURL := oCert.GetAIAURL(i);
        if Pos('ocsp', LowerCase(vURL)) > 0 then
          memoOutput.Lines.Add('     - ' + vURL);
      end;

      oOCSP := TsgcOCSPClient.Create(nil);
      vStatus := oOCSP.CheckCertificateAuto(oCert.RawData, oIssuer.RawData);

      case vStatus of
        vsValid:
          vResult := 'GOOD - certificate is NOT revoked';
        vsCertificateRevoked:
          vResult := 'REVOKED';
        vsCertificateExpired:
          vResult := 'EXPIRED';
        vsIndeterminate:
          vResult := 'UNKNOWN (responder could not determine status)';
      else
        vResult := 'INDETERMINATE / error';
      end;

      lblOCSPResult.Caption := 'OCSP: ' + vResult;
      memoOutput.Lines.Add('[OCSP] Result: ' + vResult);
    except
      on E: Exception do
      begin
        lblOCSPResult.Caption := 'OCSP error: ' + E.Message;
        memoOutput.Lines.Add('[OCSP] ERROR: ' + E.Message);
      end;
    end;
  finally
    oCert.Free;
    oIssuer.Free;
    oOCSP.Free;
  end;
end;

```

