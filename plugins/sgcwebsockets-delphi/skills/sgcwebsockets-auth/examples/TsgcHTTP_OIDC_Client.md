# TsgcHTTP_OIDC_Client - Example

Extracted from `FOIDC.pas` in the **26.Authentication/04.OpenID_Connect** demo: the interface `uses` clause, the `TsgcHTTP_OIDC_Client` instance declarations and the routines that use them.

API reference: [TsgcHTTP_OIDC_Client](../reference/api/TsgcHTTP_OIDC_Client.md)
Source demo: `26.Authentication/04.OpenID_Connect` (file `FOIDC.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, SyncObjs,
  // sgc
  sgcBase_Classes, sgcSocket_Classes, sgcWebSocket_Types,
  sgcHTTP_OAuth_Client, sgcHTTP_OAuth2_Client, sgcAuth_OIDC_Client;

    OIDC: TsgcHTTP_OIDC_Client;

procedure TFRMOIDC.FormDestroy(Sender: TObject);
begin
  tmrUI.Enabled := False;
  OIDC.Stop;
  FreeAndNil(FPendingLog);
  FreeAndNil(FLock);
end;

procedure TFRMOIDC.DoConfigure;
begin
  OIDC.OIDCOptions.Issuer := Trim(txtIssuer.Text);
  OIDC.OAuth2Options.ClientId := Trim(txtClientId.Text);
  OIDC.OAuth2Options.ClientSecret := Trim(txtClientSecret.Text);
  // ... one scope per line, "openid" is added when missing
  OIDC.AuthorizationServerOptions.Scope.Text :=
    StringReplace(Trim(txtScope.Text), ' ', #13#10, [rfReplaceAll]);
  // ... loopback server that receives the authorization code
  OIDC.LocalServerOptions.IP := '127.0.0.1';
  OIDC.LocalServerOptions.Port := StrToInt(txtPort.Text);
  OIDC.LocalServerOptions.RedirectURL := Trim(txtRedirectURL.Text);
  // ... OpenSSL 3 for discovery, token, JWKS and userinfo requests
  OIDC.HTTPClientOptions.TLSOptions.OpenSSL_Options.APIVersion := oslAPI_3_0;
  OIDC.HTTPClientOptions.TLSOptions.IOHandler := iohNativeTLS;
  // ... native TLS trusts the Windows root store too, not only RootCertFile
  OIDC.HTTPClientOptions.TLSOptions.NativeTLS_Options.UseSystemRoots := True;
  // ... the certificate is verified by default, OpenSSL checks the chain
  // ... against this root CA bundle (PEM), e.g. cacert.pem from curl.se
  OIDC.HTTPClientOptions.TLSOptions.RootCertFile := Trim(txtCAFile.Text);
  OIDC.JWKS.TLSOptions := OIDC.HTTPClientOptions.TLSOptions;
end;

procedure TFRMOIDC.DoShowEndpoints;
begin
  memoEndpoints.Lines.Clear;
  memoEndpoints.Lines.Add('Issuer: ' + OIDC.OIDCOptions.Issuer);
  memoEndpoints.Lines.Add('Authorization: ' +
    OIDC.AuthorizationServerOptions.AuthURL);
  memoEndpoints.Lines.Add('Token: ' +
    OIDC.AuthorizationServerOptions.TokenURL);
  memoEndpoints.Lines.Add('JWKS: ' + OIDC.JWKSURI);
  memoEndpoints.Lines.Add('UserInfo: ' + OIDC.UserInfoEndpoint);
  memoEndpoints.Lines.Add('End session: ' + OIDC.EndSessionEndpoint);
end;

procedure TFRMOIDC.btnDiscoverClick(Sender: TObject);
begin
  DoConfigure;
  Try
    // ... reads <issuer>/.well-known/openid-configuration
    OIDC.Discover;
    DoShowEndpoints;
    txtJWTIssuer.Text := GetDiscoveredIssuer(OIDC.DiscoveryDocument);
    if txtJWTAudience.Text = '' then
      txtJWTAudience.Text := OIDC.OAuth2Options.ClientId;
    DoLog('#discovery completed: ' + OIDC.OIDCOptions.Issuer);
  Except
    On E: Exception do
      DoLog('#discovery error: ' + E.Message);
  End;
end;

procedure TFRMOIDC.btnSignInClick(Sender: TObject);
begin
  DoConfigure;
  if OIDC.OAuth2Options.ClientId = '' then
  begin
    ShowMessage('Register an application with the provider and type its ' +
      'Client Id (see readme.html).');
    Exit;
  end;
  lblIDTokenResult.Caption := 'Waiting for the sign in...';
  memoClaims.Lines.Clear;
  Try
    // ... discovers the endpoints if needed, starts the loopback server
    // ... and opens the browser (authorization code + PKCE + nonce)
    OIDC.Stop;
    OIDC.Start;
    DoShowEndpoints;
  Except
    On E: Exception do
      DoLog('#sign in error: ' + E.Message);
  End;
end;

procedure TFRMOIDC.btnUserInfoClick(Sender: TObject);
begin
  Try
    // ... calls the userinfo endpoint with the access token
    DoLog('#userinfo: ' + OIDC.GetUserInfo);
  Except
    On E: Exception do
      DoLog('#userinfo error: ' + E.Message);
  End;
end;

procedure TFRMOIDC.btnValidateClick(Sender: TObject);
var
  vToken, vClaims, vError: string;
begin
  if OIDC.JWKSURI = '' then
  begin
    lblJWTResult.Caption := 'Click Discover first, the signature is checked ' +
      'with the discovered JWKS';
    Exit;
  end;
  vToken := StringReplace(Trim(memoJWT.Lines.Text), #13#10, '',
    [rfReplaceAll]);
  OIDC.HTTPClientOptions.TLSOptions.RootCertFile := Trim(txtCAFile.Text);
  OIDC.JWKS.TLSOptions := OIDC.HTTPClientOptions.TLSOptions;
  // ... server-side use case: an API receives a token and checks the
  // ... signature (JWKS), issuer, audience and expiration
  if sgcOIDC_ValidateIDToken(vToken, OIDC.JWKS, Trim(txtJWTIssuer.Text),
    Trim(txtJWTAudience.Text), '', vClaims, vError,
    OIDC.OIDCOptions.ClockSkew) then
  begin
    lblJWTResult.Caption := 'Valid token, the claims are in the log';
    DoLog('#JWT valid: ' + vClaims);
  end
  else
  begin
    lblJWTResult.Caption := 'Invalid token: ' + vError;
    DoLog('#JWT not valid: ' + vError);
  end;
end;

procedure TFRMOIDC.OIDCOIDCIDToken(Sender: TObject; const aClaims: string;
  aValid: Boolean; const aError: string);
begin
  // ... signature (JWKS), iss, aud, azp, exp, iat and nonce already checked
  FLock.Enter;
  Try
    if aValid then
      FTokenResult := 'ID token valid'
    else
      FTokenResult := 'ID token NOT valid: ' + aError;
    FTokenClaims := aClaims;
    FTokenChanged := True;
  Finally
    FLock.Leave;
  End;
  if aValid then
    DoLog('#ID token valid: ' + aClaims)
  else
    DoLog('#ID token NOT valid: ' + aError);
end;

procedure TFRMOIDC.OIDCAfterAccessToken(Sender: TObject;
  const Access_Token, Token_Type, Expires_In, Refresh_Token, Scope,
  RawParams: string; var Handled: Boolean);
begin
  DoLog('#access token received, type: ' + Token_Type + ', expires in: ' +
    Expires_In + ', scope: ' + Scope);
  if Refresh_Token <> '' then
    DoLog('#refresh token received');
end;

procedure TFRMOIDC.OIDCErrorAuthorizeCode(Sender: TObject;
  const Error, Error_Description, Error_URI, State, RawParams: string);
begin
  DoLog('#authorization error: ' + Error + ' ' + Error_Description);
end;

procedure TFRMOIDC.OIDCErrorAccessToken(Sender: TObject;
  const Error, Error_Description, Error_URI, RawParams: string);
begin
  DoLog('#token error: ' + Error + ' ' + Error_Description);
end;

procedure TFRMOIDC.OIDCHTTPResponse(Sender: TObject; var Code: Integer;
  var Text: string);
begin
  // ... page shown in the browser after the redirect to the loopback
  Code := 200;
  Text := 'Signed in, close this tab and go back to the demo.';
end;

```

