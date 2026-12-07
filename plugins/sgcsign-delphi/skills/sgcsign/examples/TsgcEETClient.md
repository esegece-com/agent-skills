# TsgcEETClient - Example

Extracted from `frmMain.pas` in the **EET** demo: the interface `uses` clause, the `TsgcEETClient` instance declarations and the routines that use them.

API reference: [TsgcEETClient](../reference/api/TsgcEETClient.md)
Source demo: `EET` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ComCtrls,
  // sgcSign
  sgcSign_Types, sgcSign_Interfaces, sgcSign_Classes,
  sgcSign_KeyProvider_PFX, sgcSign_EET, sgcSign_EET_Client;

    FClient: TsgcEETClient;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  FKeyProvider := TsgcPFXKeyProvider.Create(Self);
  FClient := TsgcEETClient.Create(Self);
  FClient.OnWarning := DoWarning;
  FClient.OnError := DoError;

  // Read out of the unit rather than typed in, so the demo cannot drift away
  // from the address the WSDL publishes. There is no production address in
  // the specification, in the WSDL or in the schema, which is why
  // EET_ENDPOINT_PRODUCTION is an empty string.
  edEndpoint.Text := EET_ENDPOINT_PLAYGROUND;

  // Defaults that pass every check the service makes, so the first click
  // succeeds. eic_popl is the common name of one of the three test
  // certificates the tax administration publishes.
  edEIC.Text := 'CZ00000019';
  edUnitID.Text := '11';
  edPosID.Text := '1';
  edReceiptNumber.Text := '0/6460/ZQ42';
  edTotalAmount.Text := '349.00';
  edSaleDateTime.Text := EETDemoFormatStamp(Now);

  FHasStoredSale := False;
  sgcEETInitSale(FStoredSale);
  UpdateTrustUI;

  Log('EET 2.0 playground demo ready.');
  Log('Obtain the test certificates from eet.gov.cz, browse to the .p12 ' +
    'file, type its password and press Load.');
  Log('Verification mode is on. The specification tells taxpayers to check ' +
    'the connection that way first, and nothing is filed.');
end;

procedure TFormMain.FormDestroy(Sender: TObject);
begin
  // The interface reference goes first: it points at a component this form
  // owns and is about to free.
  if FClient <> nil then
    FClient.KeyProvider := nil;
  FProviderIntf := nil;
end;

procedure TFormMain.btnLoadCertClick(Sender: TObject);
var
  vFileName: string;
  vCN: string;
  vNotAfter: TDateTime;
begin
  vFileName := Trim(edCertFile.Text);
  if vFileName = '' then
  begin
    Log('ERROR: choose the .p12 certificate file first.');
    Exit;
  end;
  if not FileExists(vFileName) then
  begin
    Log('ERROR: certificate file not found: ' + vFileName);
    Exit;
  end;

  FClient.KeyProvider := nil;
  FProviderIntf := nil;
  lblCertSubject.Caption := 'Certificate: not loaded.';

  FKeyProvider.FileName := vFileName;
  FKeyProvider.Password := edPassword.Text;
  try
    // THE SHARP EDGE. TsgcPFXKeyProvider does not load on its own. Setting
    // FileName and Password only records them, and until LoadFromFile has
    // run Certificate is empty, GetCertificateData returns nothing and the
    // message would carry no wsse:BinarySecurityToken for the tax authority
    // to verify the signature against.
    FKeyProvider.LoadFromFile;
  except
    on E: Exception do
    begin
      Log('ERROR: ' + E.Message);
      Exit;
    end;
  end;

  FProviderIntf := FKeyProvider as IsgcKeyProvider;
  FClient.KeyProvider := FProviderIntf;

  lblCertSubject.Caption := 'Certificate: ' + FKeyProvider.Certificate.Subject;
  Log('Certificate loaded. Subject: ' + FKeyProvider.Certificate.Subject);
  vNotAfter := FKeyProvider.Certificate.NotAfterLocal;
  Log('Valid until ' + EETDemoFormatStamp(vNotAfter) + '.');

  // The common name of an EET certificate IS the taxpayer identifier, and
  // eic_popl has to be the same string or the service answers with warning
  // 1, "the taxpayer identification codes in the message and in the
  // certificate differ".
  vCN := FKeyProvider.Certificate.SubjectCN;
  if vCN <> '' then
  begin
    edEIC.Text := vCN;
    Log('eic_popl set to the certificate common name, ' + vCN +
      '. A different value earns warning 1.');
  end;
end;

procedure TFormMain.ApplyClientOptions;
var
  vURL: string;
begin
  vURL := Trim(edEndpoint.Text);
  if (vURL = '') or (vURL = EET_ENDPOINT_PLAYGROUND) then
    FClient.Environment := eetPlayground
  else
  begin
    // eetProduction resolves to an empty address on purpose, so any other
    // endpoint has to travel as eetCustom.
    FClient.Environment := eetCustom;
    FClient.URL := vURL;
  end;

  FClient.VerificationMode := chkVerification.Checked;
  FClient.VerifyResponseSignature := chkVerifySignature.Checked;
  FClient.RequireTrustedChain := chkVerifySignature.Checked and
    chkRequireChain.Checked;
  FClient.TrustedCertificates.Clear;
  if Trim(edTrusted.Text) <> '' then
    FClient.TrustedCertificates.Add(Trim(edTrusted.Text));
end;

procedure TFormMain.ShowTransport;
begin
  memoRequest.Lines.Text := FClient.LastRequestXML;
  memoResponse.Lines.Text := FClient.LastResponseXML;
  if FClient.LastTransactionId <> '' then
    lblTransactionId.Caption := 'X-Global-Transaction-Id: ' +
      FClient.LastTransactionId +
      '   (this is the value EET support asks for)'
  else
    lblTransactionId.Caption :=
      'X-Global-Transaction-Id: the answer carried none.';

  // The client generated this one, the sale carried none, so this property
  // is the only place it exists: the caller's record was never written to.
  if FClient.LastMessageUUID <> '' then
    Log('uuid_zpravy sent: ' + FClient.LastMessageUUID);

  // Only filled once a response signature has actually been checked, and
  // worth reading when it fails: an acknowledgement is signed under the
  // commercial I.CA hierarchy, so the playground certificates that sign a
  // sale are NOT trust anchors for checking the answer.
  if FClient.LastVerificationDetails <> '' then
  begin
    Log('Response signature check, step by step:');
    memoLog.Lines.Add(FClient.LastVerificationDetails);
  end;
end;

procedure TFormMain.btnBuildClick(Sender: TObject);
var
  oSale: TsgcEETSale;
begin
  if not CertificateLoaded then
    Exit;
  if not ReadSaleFromUI(oSale) then
    Exit;
  ApplyClientOptions;

  try
    // Nothing leaves the machine here. BuildMessage validates the sale,
    // builds the SOAP envelope, signs it and measures it against the 12 kB
    // ceiling, and this is exactly what an offline queue writes to disk
    // while the line is down.
    FStoredEnvelope := FClient.BuildMessage(oSale);
    FStoredSale := oSale;
    FHasStoredSale := True;

    memoRequest.Lines.Text := FStoredEnvelope;
    memoResponse.Lines.Clear;
    memoOutcome.Lines.Clear;
    pcDetail.ActivePage := tabRequest;

    Log('Message built and stored, ' + IntToStr(Length(FStoredEnvelope)) +
      ' characters. Nothing was sent.');
    Log('uuid_zpravy = ' + FClient.LastMessageUUID +
      ', generated by the client because the sale carried none.');
    // Informational, and never part of the data message: the tax authority
    // treats two messages with the same plaintext as the same transaction,
    // so a point of sale can use it to recognise a duplicate of its own.
    Log('Unique plaintext (never sent): ' + sgcEETUniquePlaintext(oSale));
  except
    on E: Exception do
      Log('BUILD ERROR: ' + E.Message);
  end;
end;

{ ... truncated, see the full demo at EET/frmMain.pas }
```

