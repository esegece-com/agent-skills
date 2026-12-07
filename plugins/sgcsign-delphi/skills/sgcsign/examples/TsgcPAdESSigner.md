# TsgcPAdESSigner - Example

Extracted from `frmMain.pas` in the **PAdES** demo: the interface `uses` clause, the `TsgcPAdESSigner` instance declarations and the routines that use them.

API reference: [TsgcPAdESSigner](../reference/api/TsgcPAdESSigner.md)
Source demo: `PAdES` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ComCtrls,
  // sgcSign
  sgcSign_Types, sgcSign_Interfaces, sgcSign_Classes,
  sgcSign_PAdES, sgcSign_KeyProvider_WinCertStore,
  sgcSign_KeyProvider_PEM, sgcSign_KeyProvider_PFX;

  vSigner: TsgcPAdESSigner;

procedure TFormMain.ApplyVisibleSignature(aSigner: TsgcPAdESSigner);
var
  oVisible: TsgcPAdESVisibleSignature;
  vPages: string;
  vPage: Integer;
begin
  if Trim(edFieldName.Text) <> '' then
    aSigner.SignatureFieldName := Trim(edFieldName.Text);

  oVisible := aSigner.VisibleSignature;
  oVisible.Enabled := chkVisible.Checked;

  vPages := Trim(edPages.Text);
  if TryStrToInt(vPages, vPage) then
  begin
    oVisible.Page := vPage;
    oVisible.Pages := '';
  end
  else
    oVisible.Pages := vPages;

  oVisible.Anchor := TsgcPAdESSignatureAnchor(cbAnchor.ItemIndex);
  oVisible.MarginX := StrToInt(Trim(edMarginX.Text));
  oVisible.MarginY := StrToInt(Trim(edMarginY.Text));
  oVisible.Left := StrToInt(Trim(edLeft.Text));
  oVisible.Bottom := StrToInt(Trim(edBottom.Text));
  oVisible.Right := StrToInt(Trim(edRight.Text));
  oVisible.Top := StrToInt(Trim(edTop.Text));

  oVisible.Reason := edReason.Text;
  oVisible.Location := edLocation.Text;
  oVisible.Text.Assign(memoText.Lines);
  if Trim(edDateFormat.Text) <> '' then
    oVisible.DateFormat := edDateFormat.Text;
  oVisible.TimeZone := TsgcPAdESDateTimeZone(cbTimeZone.ItemIndex);
  oVisible.Transparent := chkTransparent.Checked;
  oVisible.WordWrap := chkWordWrap.Checked;
  if Trim(edImageFile.Text) <> '' then
    oVisible.ImageFile := Trim(edImageFile.Text);
  oVisible.ImagePosition := TsgcPAdESImagePosition(cbImagePosition.ItemIndex);
  oVisible.QRCode := edQRCode.Text;
  oVisible.QRCodePosition := TsgcPAdESQRCodePosition
    (cbQRCodePosition.ItemIndex);

  if not oVisible.Enabled then
  begin
    Log('Visible signature: disabled, field "' + aSigner.SignatureFieldName +
      '"');
    Exit;
  end;

  if oVisible.Pages <> '' then
    vPages := oVisible.Pages
  else
    vPages := IntToStr(oVisible.Page);
  Log('Visible signature: pages ' + vPages + ', anchor ' + cbAnchor.Text +
    ', margins ' + IntToStr(oVisible.MarginX) + '/' +
    IntToStr(oVisible.MarginY) + ', rect ' + IntToStr(oVisible.Left) + ',' +
    IntToStr(oVisible.Bottom) + ',' + IntToStr(oVisible.Right) + ',' +
    IntToStr(oVisible.Top) + ', field "' + aSigner.SignatureFieldName + '"');
  Log('  date "' + oVisible.DateFormat + '" (' + cbTimeZone.Text +
    '), transparent ' + BoolToStr(oVisible.Transparent, True) +
    ', word wrap ' + BoolToStr(oVisible.WordWrap, True) + ', image "' +
    oVisible.ImageFile + '", QR code "' + oVisible.QRCode + '"');
end;

procedure TFormMain.btnSignClick(Sender: TObject);
var
  vSigner: TsgcPAdESSigner;
  vKeyProvider: TComponent;
  vProviderIntf: IsgcKeyProvider;
  vOutputFile: string;
  vCertFile: string;
  vKeyFile: string;
  vUsePFX: Boolean;
  oWin: TsgcWindowsCertStoreProvider;
  oPFX: TsgcPFXKeyProvider;
  oPEM: TsgcPEMKeyProvider;
begin
  if Trim(edInputFile.Text) = '' then
  begin
    Log('ERROR: Please select an input PDF file');
    Exit;
  end;

  if not FileExists(edInputFile.Text) then
  begin
    Log('ERROR: File not found: ' + edInputFile.Text);
    Exit;
  end;

  if not ValidateVisibleSignature then
    Exit;

  if rgCertSource.ItemIndex = 0 then
  begin
    if Trim(edCertFilter.Text) = '' then
    begin
      Log('ERROR: Please enter a certificate filter (CN or NIF)');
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

  Log('Signing PDF with PAdES profile...');

  vSigner := TsgcPAdESSigner.Create(nil);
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
      vSigner.Reason := 'Demo signature';
      vSigner.Location := 'Spain';
      vSigner.SignerName := 'sgcSign Demo';
      ApplyVisibleSignature(vSigner);

      vOutputFile := ChangeFileExt(edInputFile.Text, '_signed.pdf');
      vSigner.SignPDFFile(edInputFile.Text, vOutputFile);

      Log('SUCCESS: PDF signed with PAdES profile');
      Log('Output file: ' + vOutputFile);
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

