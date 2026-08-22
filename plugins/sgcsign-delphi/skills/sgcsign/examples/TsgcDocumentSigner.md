# TsgcDocumentSigner - Example

Extracted from `frmMain.pas` in the **EFactura** demo: the interface `uses` clause, the `TsgcDocumentSigner` instance declarations and the routines that use them.

API reference: [TsgcDocumentSigner](../reference/api/TsgcDocumentSigner.md)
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

  vSigner: TsgcDocumentSigner;

procedure TFormMain.btnSignClick(Sender: TObject);
var
  vSigner: TsgcDocumentSigner;
  vKeyProvider: TComponent;
  vProviderIntf: IsgcKeyProvider;
  vSignedXML: string;
  vCertFile: string;
  vKeyFile: string;
  vUsePFX: Boolean;
  oWin: TsgcWindowsCertStoreProvider;
  oPFX: TsgcPFXKeyProvider;
  oPEM: TsgcPEMKeyProvider;
begin
  if rgCertSource.ItemIndex = 0 then
  begin
    if Trim(edCertFilter.Text) = '' then
    begin
      Log('ERROR: Please enter a certificate filter');
      Exit;
    end;
    oWin := TsgcWindowsCertStoreProvider.Create(nil);
    oWin.SelectCertificateBySubject(edCertFilter.Text);
    vKeyProvider := oWin;
  end
  else
  begin
    vCertFile := Trim(edCertFile.Text);
    if vCertFile = '' then
    begin
      Log('ERROR: Please select a certificate file');
      Exit;
    end;
    if not FileExists(vCertFile) then
    begin
      Log('ERROR: Certificate file not found: ' + vCertFile);
      Exit;
    end;
    vUsePFX := IsPFXExt(vCertFile);
    if vUsePFX then
    begin
      oPFX := TsgcPFXKeyProvider.Create(nil);
      oPFX.FileName := vCertFile;
      oPFX.Password := edKeyPassword.Text;
      vKeyProvider := oPFX;
    end
    else
    begin
      vKeyFile := Trim(edKeyFile.Text);
      if vKeyFile = '' then
      begin
        Log('ERROR: Please select a private key file');
        Exit;
      end;
      if not FileExists(vKeyFile) then
      begin
        Log('ERROR: Private key file not found: ' + vKeyFile);
        Exit;
      end;
      oPEM := TsgcPEMKeyProvider.Create(nil);
      oPEM.CertificateFile := vCertFile;
      oPEM.PrivateKeyFile := vKeyFile;
      oPEM.PrivateKeyPassword := edKeyPassword.Text;
      vKeyProvider := oPEM;
    end;
  end;

  Log('Signing XML with e-Factura profile...');

  vSigner := TsgcDocumentSigner.Create(nil);
  try
    try
      if vKeyProvider is TsgcPFXKeyProvider then
      begin
        TsgcPFXKeyProvider(vKeyProvider).LoadFromFile;
        Log('Certificate loaded (PFX): ' + TsgcPFXKeyProvider(vKeyProvider)
          .Certificate.Subject);
      end
      else if vKeyProvider is TsgcPEMKeyProvider then
      begin
        TsgcPEMKeyProvider(vKeyProvider).LoadFromFile;
        Log('Certificate loaded (PEM): ' + TsgcPEMKeyProvider(vKeyProvider)
          .Certificate.Subject);
      end
      else if vKeyProvider is TsgcWindowsCertStoreProvider then
        Log('Certificate found: ' + TsgcWindowsCertStoreProvider(vKeyProvider)
          .Certificate.Subject);

      // Hold the interface in an explicit local: an inline "as" cast
      // would leave a compiler-generated interface temporary alive in
      // this stack frame until the routine returns, i.e. past
      // vKeyProvider.Free, and releasing it would touch freed memory.
      vProviderIntf := vKeyProvider as IsgcKeyProvider;
      vSigner.KeyProvider := vProviderIntf;
      vSigner.Profile := spEFactura;
      vSignedXML := vSigner.SignXML(memoXML.Lines.Text);

      memoResult.Lines.Text := vSignedXML;
      Log('SUCCESS: XML signed with e-Factura profile');
      Log('Signed XML length: ' + IntToStr(Length(vSignedXML)) + ' bytes');
    except
      on E: Exception do
        Log('ERROR: ' + E.Message);
    end;
  finally
    vSigner.Free;
    vProviderIntf := nil;
    vKeyProvider.Free;
  end;
end;

```

