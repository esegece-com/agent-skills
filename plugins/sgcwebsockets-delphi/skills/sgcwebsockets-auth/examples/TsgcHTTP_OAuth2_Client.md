# TsgcHTTP_OAuth2_Client - Example

Extracted from `FOAuth2_Client.pas` in the **20.HTTP_Protocol/02.OAuth2_Authentication** demo: the interface `uses` clause, the `TsgcHTTP_OAuth2_Client` instance declarations and the routines that use them.

API reference: [TsgcHTTP_OAuth2_Client](../reference/api/TsgcHTTP_OAuth2_Client.md)
Source demo: `20.HTTP_Protocol/02.OAuth2_Authentication` (file `FOAuth2_Client.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls,
  // sgc
  sgcBase_Classes, sgcHTTP_Classes, sgcHTTP_OAuth_Client, sgcHTTP_OAuth2_Client,
  sgcHTTP, sgcHTTP_OAuth_Types;

    OAuth2: TsgcHTTP_OAuth2_Client;

procedure TFRMOAuth2_Client.btnNewAuthorizationClick(Sender: TObject);
begin
  OAuth2.AuthorizationServerOptions.AuthURL := txtAuthURL.Text;
  OAuth2.AuthorizationServerOptions.TokenURL := txtTokenURL.Text;
  OAuth2.AuthorizationServerOptions.Scope.Text := txtScope.Text;

  OAuth2.LocalServerOptions.IP := txtIP.Text;
  OAuth2.LocalServerOptions.RedirectURL := txtRedirectURL.Text;
  OAuth2.LocalServerOptions.Port := StrToInt(txtPort.Text);
  OAuth2.LocalServerOptions.SSL := chkSSL.Checked;
  if chkSSL.Checked then
    OAuth2.LocalServerOptions.SSLOptions.Port := StrToInt(txtPort.Text);

  OAuth2.OAuth2Options.ClientId := txtClientId.Text;
  OAuth2.OAuth2Options.ClientSecret := txtSecret.Text;
  OAuth2.OAuth2Options.Username := txtUsername.Text;
  OAuth2.OAuth2Options.Password := txtPassword.Text;

  // DPoP configuration
  OAuth2.DPoPOptions.Enabled := chkDPoP.Checked;
  if chkDPoP.Checked then
  begin
    OAuth2.DPoPOptions.Algorithm := dpopES256;
    // In a real app, load keys from secure storage
    // For demo purposes, the PrivateKey would be set by the user
    OAuth2.DPoPOptions.PrivateKey.LoadFromFile(txtPrivateKeyFile.Text);
    OAuth2.DPoPOptions.PublicKeyJWK := memoPublicKeyJWK.Lines.Text;

    if OAuth2.DPoPOptions.PrivateKey.Count = 0 then
      DoLog('DPoP: No private key configured. Set DPoPOptions.PrivateKey with an ES256 PEM key.');
  end;

  OAuth2.Stop;
  OAuth2.Start;
end;

procedure TFRMOAuth2_Client.btnRefreshTokenClick(Sender: TObject);
begin
  if txtRefreshToken.Text <> '' then
    OAuth2.Refresh(txtRefreshToken.Text);
end;

procedure TFRMOAuth2_Client.DoAWSCognito;
var
  vPrefixDomain: string;
begin
  OAuth2.OAuth2Options.GrantType := auth2Code;

  repeat
    vPrefixDomain := inputbox('OAuth2', 'Introduce your Prefix Domain', '');
  until vPrefixDomain <> '';

  txtAuthURL.Text := 'https://' + vPrefixDomain +
    '.auth.us-east-1.amazoncognito.com/login';
  txtTokenURL.Text := 'https://' + vPrefixDomain +
    '.auth.us-east-1.amazoncognito.com/oauth2/token';
  txtScope.Text := 'aws.cognito.signin.user.admin+email+openid+phone+profile';
  txtPort.Text := '8080';

  txtClientId.Text := '<client-id>';
  txtSecret.Text := '<client-secret>';
  chkSSL.Checked := True;
  chkDPoP.Checked := False;
end;

procedure TFRMOAuth2_Client.DoAzureAD;
var
  vTenant: String;
begin
  OAuth2.OAuth2Options.GrantType := auth2Code;

  repeat
    vTenant := inputbox('OAuth2', 'Introduce your Tenant id', '');
  until vTenant <> '';

  txtAuthURL.Text := 'https://login.microsoftonline.com/' + vTenant +
    '/oauth2/v2.0/authorize';
  txtTokenURL.Text := 'https://login.microsoftonline.com/' + vTenant +
    '/oauth2/v2.0/token';
  txtScope.Text := 'openid';

  txtClientId.Text := '<client-id>';
  txtSecret.Text := '<client-secret>';
  chkSSL.Checked := False;
  chkDPoP.Checked := False;

  txtIP.Text := '127.0.0.1';
  txtPort.Text := '8080';
  txtRedirectURL.Text := 'http://localhost:' + txtPort.Text;
end;

procedure TFRMOAuth2_Client.DoAzureADAsService;
var
  vTenant: String;
begin
  OAuth2.OAuth2Options.GrantType := auth2ClientCredentials;

  repeat
    vTenant := inputbox('OAuth2', 'Introduce your Tenant id', '');
  until vTenant <> '';

  txtAuthURL.Text := 'https://login.microsoftonline.com/' + vTenant +
    '/oauth2/v2.0/authorize';
  txtTokenURL.Text := 'https://login.microsoftonline.com/' + vTenant +
    '/oauth2/v2.0/token';
  txtScope.Text := 'https://graph.microsoft.com/.default';

  txtClientId.Text := '<client-id>';
  txtSecret.Text := '<client-secret>';
  chkSSL.Checked := False;
  chkDPoP.Checked := False;

  txtIP.Text := '127.0.0.1';
  txtPort.Text := '8080';
  txtRedirectURL.Text := 'http://localhost:' + txtPort.Text;
end;

procedure TFRMOAuth2_Client.DoDropbox;
begin
  OAuth2.OAuth2Options.GrantType := auth2Code;

  txtAuthURL.Text := 'https://www.dropbox.com/oauth2/authorize';
  txtTokenURL.Text := 'https://www.dropbox.com/oauth2/token';
  txtScope.Text := 'account_info.read';
  txtPort.Text := '8080';

  txtClientId.Text := '<client-id>';
  txtSecret.Text := '<client-secret>';
  chkSSL.Checked := False;
  chkDPoP.Checked := False;
end;

procedure TFRMOAuth2_Client.DoGmail;
begin
  OAuth2.OAuth2Options.GrantType := auth2CodePKCE;

  txtAuthURL.Text := 'https://accounts.google.com/o/oauth2/auth';
  txtTokenURL.Text := 'https://accounts.google.com/o/oauth2/token';
  txtScope.Text := 'https://mail.google.com/';
  txtPort.Text := '0';

  txtClientId.Text := '<client-id>';
  txtSecret.Text := '<client-secret>';
  chkSSL.Checked := False;
  chkDPoP.Checked := False;
end;

procedure TFRMOAuth2_Client.DoPubSub;
begin
  OAuth2.OAuth2Options.GrantType := auth2CodePKCE;

  txtAuthURL.Text := 'https://accounts.google.com/o/oauth2/auth';
  txtTokenURL.Text := 'https://accounts.google.com/o/oauth2/token';
  txtScope.Text := 'https://www.googleapis.com/auth/pubsub';
  txtPort.Text := '0';

  txtClientId.Text := '<client-id>';
  txtSecret.Text := '<client-secret>';
  chkSSL.Checked := False;
  chkDPoP.Checked := False;
end;

procedure TFRMOAuth2_Client.DoLocalTest;
begin
  OAuth2.OAuth2Options.GrantType := auth2CodePKCE;
  txtAuthURL.Text := 'https://127.0.0.1/sgc/oauth2/auth';
  txtTokenURL.Text := 'https://127.0.0.1/sgc/oauth2/token';
  txtScope.Text := 'Administrator';
  txtPort.Text := '8080';

  txtClientId.Text := 'client-id';
  txtSecret.Text := 'client-secret';
  chkSSL.Checked := False;
  chkDPoP.Checked := False;
end;

procedure TFRMOAuth2_Client.OAuth2AfterAccessToken(Sender: TObject;
  const Access_Token, Token_Type, Expires_In, Refresh_Token, Scope,
  RawParams: string; var Handled: Boolean);
begin
  DoLog('After Access Token: ' + RawParams);

  txtAccessToken.Text := Access_Token;
  txtTokenType.Text := Token_Type;
  txtExpiresIn.Text := Expires_In;
  txtRefreshToken.Text := Refresh_Token;
  txtScopes.Text := Scope;

  // DPoP: Show token type and generate proof for API calls
  if OAuth2.DPoPOptions.Enabled then
  begin
    DoLog('  DPoP Enabled - Token Type: ' + Token_Type);
    if Token_Type = 'DPoP' then
      DoLog('  Use OAuth2.GetDPoPProof(Method, URL, AccessToken) for API calls');
  end;

  if chkTsgcWebView2.Checked then
    CloseWebBrowser;
end;

procedure TFRMOAuth2_Client.btnGetDPoPProofClick(Sender: TObject);
var
  vProof: String;
begin
  if not OAuth2.DPoPOptions.Enabled then
  begin
    DoLog('DPoP is not enabled');
    exit;
  end;
  if txtAccessToken.Text = '' then
  begin
    DoLog('No access token available');
    exit;
  end;
  vProof := OAuth2.GetDPoPProof('GET', 'https://api.example.com/resource',
    txtAccessToken.Text);
  if vProof <> '' then
  begin
    DoLog('DPoP Proof Generated:');
    DoLog('  Header: Authorization: DPoP ' + txtAccessToken.Text);
    DoLog('  Header: DPoP: ' + Copy(vProof, 1, 50) + '...');
  end
  else
    DoLog('Failed to generate DPoP proof');
end;

{ ... truncated, see the full demo at 20.HTTP_Protocol/02.OAuth2_Authentication/FOAuth2_Client.pas }
```

