# TsgcSAMLServiceProvider - Example

Extracted from `FSAML_SP.pas` in the **26.Authentication/03.SAML_ServiceProvider** demo: the interface `uses` clause, the `TsgcSAMLServiceProvider` instance declarations and the routines that use them.

API reference: [TsgcSAMLServiceProvider](../reference/api/TsgcSAMLServiceProvider.md)
Source demo: `26.Authentication/03.SAML_ServiceProvider` (file `FSAML_SP.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, SyncObjs,
{$IFDEF SGC_INDY}sgcIdContext{$ELSE}IdContext{$ENDIF},
{$IFDEF SGC_INDY}sgcIdCustomHTTPServer{$ELSE}IdCustomHTTPServer{$ENDIF},
  // sgc
  sgcBase_Classes, sgcTCP_Classes, sgcSocket_Classes, sgcWebSocket_Types,
  sgcWebSocket_Classes, sgcWebSocket_Server, sgcWebSocket, sgcAuth_SAML_SP;

    SAML: TsgcSAMLServiceProvider;

procedure TFRMSAML_SP.btnStartClick(Sender: TObject);
var
  vPort: Integer;
begin
  vPort := StrToInt(txtPort.Text);

  // ... service provider identity, published by /metadata
  SAML.EntityID := txtEntityID.Text;
  SAML.AssertionConsumerServiceURL := txtACS.Text;
  // ... the XML signature of the IdP response is verified with OpenSSL
  SAML.OpenSSL_Options.APIVersion := oslAPI_3_0;

  // ... plain http on the loopback interface is enough for a demo, use
  // ... https (Server.SSL) when the service provider is published
  Server.Port := vPort;
  Server.Bindings.Clear;
  with Server.Bindings.Add do
  begin
    Port := Word(vPort);
    IP := '127.0.0.1';
  end;
  Server.Active := True;
  btnStart.Enabled := False;
  btnStop.Enabled := True;
end;

procedure TFRMSAML_SP.btnLoadMetadataClick(Sender: TObject);
var
  vSource, vXML: string;
  oFile: TStringList;
begin
  vSource := Trim(txtIdPMetadata.Text);
  Try
    if (Pos('https://', LowerCase(vSource)) = 1) or
      (Pos('http://', LowerCase(vSource)) = 1) then
      vXML := DoDownload(vSource)
    else
    begin
      oFile := TStringList.Create;
      Try
        oFile.LoadFromFile(vSource);
        vXML := oFile.Text;
      Finally
        oFile.Free;
      End;
    end;
    // ... reads the IdP entityID, the SingleSignOnService URL and binding
    // ... and the signing certificates used to verify the responses
    SAML.OpenSSL_Options.APIVersion := oslAPI_3_0;
    SAML.LoadIdPMetadata(vXML);
    DoLog('#IdP metadata loaded: ' + SAML.IdPEntityID);
  Except
    On E: Exception do
      DoLog('#IdP metadata error: ' + E.Message);
  End;
  DoShowIdP;
end;

procedure TFRMSAML_SP.DoShowIdP;
var
  vBinding: string;
begin
  if SAML.IdPSSOURL = '' then
  begin
    lblIdPEntityID.Caption := 'IdP entity ID: (load the IdP metadata)';
    lblIdPSSOURL.Caption := 'IdP SSO URL:';
    lblIdPCertificates.Caption := 'IdP signing certificates: 0';
    Exit;
  end;
  if SAML.IdPSSOBinding = samlbHTTPPost then
    vBinding := 'HTTP-POST'
  else
    vBinding := 'HTTP-Redirect';
  lblIdPEntityID.Caption := 'IdP entity ID: ' + SAML.IdPEntityID;
  lblIdPSSOURL.Caption := 'IdP SSO URL: ' + SAML.IdPSSOURL + ' (' +
    vBinding + ')';
  lblIdPCertificates.Caption := 'IdP signing certificates: ' +
    IntToStr(SAML.IdPCertificates.Count);
end;

procedure TFRMSAML_SP.DoLogin(AResponseInfo: TIdHTTPResponseInfo);
var
  vRelayState, vRequestID: string;
begin
  vRelayState := DoNewRelayState;
  if SAML.IdPSSOBinding = samlbHTTPPost then
  begin
    // ... auto-submitted form that posts the AuthnRequest to the IdP
    AResponseInfo.ContentText := SAML.GetAuthnRequestPostForm(vRelayState,
      vRequestID);
    AResponseInfo.ContentType := 'text/html; charset=utf-8';
    AResponseInfo.ResponseNo := 200;
  end
  else
    // ... 302 to the IdP SSO URL with the deflated AuthnRequest
    AResponseInfo.Redirect(SAML.GetAuthnRequestRedirectURL(vRelayState,
      vRequestID));
  DoAddRequest(vRelayState, vRequestID);
  DoLog('AuthnRequest ' + vRequestID + ' sent to ' + SAML.IdPSSOURL);
end;

procedure TFRMSAML_SP.DoACS(ARequestInfo: TIdHTTPRequestInfo;
  AResponseInfo: TIdHTTPResponseInfo);
var
  i: Integer;
  vRelayState, vRequestID, vName, vFriendlyName, vValue, vBody: string;
  oResult: TsgcSAMLResult;
begin
  if not SameText(ARequestInfo.Command, 'POST') then
  begin
    AResponseInfo.ResponseNo := 405;
    Exit;
  end;
  // ... HTTP-POST binding: the browser posts the SAMLResponse form field
  vRelayState := ARequestInfo.Params.Values['RelayState'];
  vRequestID := DoTakeRequest(vRelayState);
  oResult := TsgcSAMLResult.Create;
  Try
    // ... checks the XML signature, issuer, audience, destination,
    // ... InResponseTo, validity window and the assertion replay cache
    if SAML.ProcessResponse(ARequestInfo.Params.Values['SAMLResponse'],
      vRelayState, vRequestID, oResult) then
    begin
      DoLog('#signed in: ' + oResult.NameID);
      DoLog('  NameID format: ' + oResult.NameIDFormat);
      DoLog('  SessionIndex: ' + oResult.SessionIndex);
      vBody := '<h1 class="ok">Signed in</h1><table>' +
        HTMLRow('NameID', oResult.NameID) + HTMLRow('NameID format',
        oResult.NameIDFormat) + HTMLRow('SessionIndex', oResult.SessionIndex)
        + HTMLRow('Issuer', oResult.Issuer) + HTMLRow('AuthnInstant',
        oResult.AuthnInstant) + HTMLRow('InResponseTo', oResult.InResponseTo);
      for i := 0 to oResult.Attributes.Count - 1 do
      begin
        vName := oResult.Attributes.Names[i];
        vValue := Copy(oResult.Attributes[i], Length(vName) + 2, MaxInt);
        vFriendlyName := oResult.AttributeFriendlyNames.Values[vName];
        if vFriendlyName <> '' then
          vName := vFriendlyName + ' (' + vName + ')';
        vBody := vBody + HTMLRow(vName, vValue);
        DoLog('  ' + vName + ': ' + vValue);
      end;
      vBody := vBody + '</table><p><a href="/login">Sign in again</a></p>';
    end
    else
      // ... OnSAMLError has already logged the reason
      vBody := '<h1 class="err">Sign in failed</h1><p>' +
        HTMLEncode(oResult.ErrorMessage) +
        '</p><p><a href="/login">Try again</a></p>';
  Finally
    oResult.Free;
  End;
  DoPage(AResponseInfo, vBody);
end;

procedure TFRMSAML_SP.ServerCommandGet(AContext: TIdContext;
  ARequestInfo: TIdHTTPRequestInfo; AResponseInfo: TIdHTTPResponseInfo);
begin
  Try
    if ARequestInfo.Document = '/metadata' then
    begin
      // ... service provider metadata, import it in the identity provider
      AResponseInfo.ContentText := SAML.GetMetadata;
      AResponseInfo.ContentType := 'application/xml; charset=utf-8';
      AResponseInfo.ResponseNo := 200;
    end
    else if ARequestInfo.Document = '/login' then
      DoLogin(AResponseInfo)
    else if ARequestInfo.Document = '/acs' then
      DoACS(ARequestInfo, AResponseInfo)
    else if (ARequestInfo.Document = '/') or
      (ARequestInfo.Document = '/index.html') then
      DoPage(AResponseInfo, '<h1>SAML Service Provider</h1>' +
        '<p>sgcWebSockets TsgcSAMLServiceProvider, sgcAuth demo</p>' +
        '<p><a href="/login">Sign in with the identity provider</a></p>' +
        '<p><a href="/metadata">Service provider metadata</a></p>')
    else
      AResponseInfo.ResponseNo := 404;
  Except
    On E: Exception do
    begin
      DoLog('#error ' + ARequestInfo.Document + ': ' + E.Message);
      DoPage(AResponseInfo, '<h1 class="err">Error</h1><p>' +
        HTMLEncode(E.Message) + '</p>');
      AResponseInfo.ResponseNo := 500;
    end;
  End;
end;

procedure TFRMSAML_SP.SAMLSAMLError(Sender: TObject; const aError: string);
begin
  DoLog('#SAML response rejected: ' + aError);
end;

```

