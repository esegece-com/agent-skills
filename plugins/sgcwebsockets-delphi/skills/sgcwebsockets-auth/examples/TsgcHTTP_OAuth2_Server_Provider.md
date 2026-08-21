# TsgcHTTP_OAuth2_Server_Provider - Example

Extracted from `FOAuth2_Server.pas` in the **20.HTTP_Protocol/08.OAuth2_ServerProvider** demo: the interface `uses` clause, the `TsgcHTTP_OAuth2_Server_Provider` instance declarations and the routines that use them.

API reference: [TsgcHTTP_OAuth2_Server_Provider](../reference/api/TsgcHTTP_OAuth2_Server_Provider.md)
Source demo: `20.HTTP_Protocol/08.OAuth2_ServerProvider` (file `FOAuth2_Server.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, sgcHTTP_Classes, sgcHTTP_OAuth_Server, sgcHTTP_OAuth2_Server,
  sgcHTTP, sgcBase_Classes, sgcTCP_Classes, sgcWebSocket_Classes,
  sgcWebSocket_Classes_Indy, sgcHTTP_Server, StdCtrls,
  ExtCtrls,
  // indy
  sgcIdContext, sgcIdCustomHTTPServer, sgcSocket_Classes;

    OAuth2Provider: TsgcHTTP_OAuth2_Server_Provider;

procedure TFRMOAuth2Server.DoStart;
begin
  if txtTenant.Text = '' then
    raise Exception.Create('Set the Tenant First!!!');
  if txtClientId.Text = '' then
    raise Exception.Create('Set the Client ID First!!!');
  if txtClientSecret.Text = '' then
    raise Exception.Create('Set the Client Secret First!!!');

  // ... oauth2 Azure AD
  WSServer.Authentication.Enabled := True;
  OAuth2Provider.ClearProviders;
  OAuth2Provider.RegisterProvider('azure', txtClientId.Text,
    txtClientSecret.Text,
    Format('https://login.microsoftonline.com/%s/oauth2/v2.0/authorize',
    [txtTenant.Text]),
    Format('https://login.microsoftonline.com/%s/oauth2/v2.0/token',
    [txtTenant.Text]), txtScope.Text, txtURL.Text, txtCallbackURL.Text);

  // ... start server
  WSServer.Port := StrToInt(txtDefaultPort.Text);
  WSServer.SSLOptions.Port := StrToInt(txtDefaultPort.Text);
  WSServer.SSLOptions.CertFile := 'sgc.pem';
  WSServer.SSLOptions.KeyFile := 'sgc.pem';
  WSServer.SSLOptions.RootCertFile := 'sgc.pem';
  WSServer.SSL := True;
  WSServer.Active := True;
end;

procedure TFRMOAuth2Server.OAuth2ProviderOAuth2IsPrivateEndpoint
  (Sender: TObject; const aEndpoint: string; var IsPrivate: Boolean);
begin
  // ... configure here which endpoints are private
  if aEndpoint = '/private' then
    IsPrivate := True;
end;

procedure TFRMOAuth2Server.OAuth2ProviderOAuth2ProviderTokenUnknown
  (Sender: TObject; Connection: TsgcWSConnection; Endpoint: string;
Response: TsgcHTTPOAuth2ProviderResponse);
begin
  // ... if token is unknown, redirect to login
  if Endpoint = '/private' then
    Response.RedirectURL := 'https://' + txtHost.Text + ':' +
      txtDefaultPort.Text + txtURL.Text;
end;

procedure TFRMOAuth2Server.OAuth2ProviderOAuth2ProviderTokenValid
  (Sender: TObject; Connection: TsgcWSConnection;
Token: TsgcHTTPOAuth2ProviderToken; Response: TsgcHTTPOAuth2ProviderResponse);
begin
  DoLog('#Public Token: ' + Token.ID);
  DoLog('#Private Azure OAuth2 Token: ' + Token.AccessToken);

  Response.RedirectURL := 'https://localhost/private';
end;

procedure TFRMOAuth2Server.WSServerCommandGet(AContext: TIdContext;
ARequestInfo: TIdHTTPRequestInfo; AResponseInfo: TIdHTTPResponseInfo);
begin
  if ARequestInfo.Document = '/public' then
  begin
    AResponseInfo.ContentText :=
      '<HTML><HEADER><TITLE>Public Test Page</TITLE></HEADER><BODY>Public Test Page</BODY></HTML>';
    AResponseInfo.ContentType := 'text/html';
    AResponseInfo.ResponseNo := 200;
  end
  else if ARequestInfo.Document = '/private' then
  begin
    // return OAuth2 profile data
    AResponseInfo.ContentText := OAuth2Provider.Get(ARequestInfo,
      'https://graph.microsoft.com/v1.0/me');
    AResponseInfo.ContentType := 'application/json';
    AResponseInfo.ResponseNo := 200;
  end
  else
    AResponseInfo.ResponseNo := 404;
end;

```

