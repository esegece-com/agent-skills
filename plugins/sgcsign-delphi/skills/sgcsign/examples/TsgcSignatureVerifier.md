# TsgcSignatureVerifier - Example

Extracted from `frmMain.pas` in the **EFactura** demo: the interface `uses` clause, the `TsgcSignatureVerifier` instance declarations and the routines that use them.

API reference: [TsgcSignatureVerifier](../reference/api/TsgcSignatureVerifier.md)
Source demo: `EFactura` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
  // sgcSign
  sgcSign_Types, sgcSign_Interfaces, sgcSign_Classes,
  sgcSign_DocumentSigner, sgcSign_KeyProvider_WinCertStore,
  sgcSign_KeyProvider_PEM, sgcSign_KeyProvider_PFX,
  sgcSign_Verifier;

  vVerifier: TsgcSignatureVerifier;

procedure TFormMain.btnVerifyClick(Sender: TObject);
var
  vVerifier: TsgcSignatureVerifier;
  vStatus: TsgcVerificationStatus;
begin
  if Trim(memoResult.Lines.Text) = '' then
  begin
    Log('ERROR: No signed XML to verify. Sign first.');
    Exit;
  end;

  Log('Verifying signature...');

  vVerifier := TsgcSignatureVerifier.Create(nil);
  try
    vStatus := vVerifier.Verify(memoResult.Lines.Text);
    case vStatus of
      vsValid:
        Log('VERIFICATION: VALID - Signature is correct');
      vsInvalid:
        Log('VERIFICATION: INVALID - Signature verification failed');
      vsIndeterminate:
        Log('VERIFICATION: INDETERMINATE');
      vsCertificateExpired:
        Log('VERIFICATION: Certificate has expired');
      vsCertificateRevoked:
        Log('VERIFICATION: Certificate has been revoked');
      vsTimestampInvalid:
        Log('VERIFICATION: Timestamp is invalid');
    end;
    Log(vVerifier.GetVerificationDetails);
  except
    on E: Exception do
      Log('VERIFY ERROR: ' + E.Message);
  end;
  vVerifier.Free;
end;

```

