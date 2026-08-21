# TsgcHTTP_OAuth2_Server - Example

Extracted from `FOAuth2_Server.pas` in the **20.HTTP_Protocol/02.OAuth2_Authentication** demo: the interface `uses` clause, the `TsgcHTTP_OAuth2_Server` instance declarations and the routines that use them.

API reference: [TsgcHTTP_OAuth2_Server](../reference/api/TsgcHTTP_OAuth2_Server.md)
Source demo: `20.HTTP_Protocol/02.OAuth2_Authentication` (file `FOAuth2_Server.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, sgcHTTP_Classes, sgcHTTP_OAuth_Server, sgcHTTP_OAuth2_Server,
  sgcHTTP, sgcBase_Classes, sgcTCP_Classes, sgcWebSocket_Classes,
  sgcHTTP_Server, StdCtrls, ExtCtrls,
  // indy
  IdContext, IdCustomHTTPServer, sgcSocket_Classes;

    OAuth2: TsgcHTTP_OAuth2_Server;

procedure TFRMOAuth2Server.DoLoadToken;
var
  oINI: TINIFile;
  vAccessToken, vRefreshToken: string;
  vExpires: TDateTime;
begin
  oINI := TINIFile.Create(ChangeFileExt(Application.ExeName, '.ini'));
  Try
    vAccessToken := oINI.ReadString(txtAppName.Text, 'Token', '');
    if vAccessToken <> '' then
    begin
      vRefreshToken := oINI.ReadString(txtAppName.Text, 'RefreshToken', '');
      vExpires := oINI.ReadDateTime(txtAppName.Text, 'Expires', 0);

      OAuth2.AddToken(txtAppName.Text, vAccessToken, vExpires, vRefreshToken);
    end;
  Finally
    oINI.Free;
  End;
end;

procedure TFRMOAuth2Server.DoStart;
begin
  // ... OAuth2
  WSServer.Authentication.OAuth.OAuth2 := nil;
  WSServer.Authentication.Enabled := chkOAuth2.Checked;
  if chkOAuth2.Checked then
  begin
    OAuth2.Apps.Clear;
    OAuth2.Apps.AddApp(txtAppName.Text, txtRedirectURI.Text, txtClientId.Text,
      txtClientSecret.Text);
    WSServer.Authentication.Enabled := True;
    WSServer.Authentication.OAuth.OAuth2 := OAuth2;
    // ... load token from INIFile to recover the token if server has been restarted
    DoLoadToken;
  end;

  // ... start server
  WSServer.Port := StrToInt(txtDefaultPort.Text);
  WSServer.SSLOptions.Port := StrToInt(txtDefaultPort.Text);
  WSServer.SSLOptions.CertFile := 'sgc.pem';
  WSServer.SSLOptions.KeyFile := 'sgc.pem';
  WSServer.SSLOptions.RootCertFile := 'sgc.pem';
  WSServer.SSL := True;
  WSServer.Active := True;
end;

procedure TFRMOAuth2Server.OAuth2OAuth2AfterAccessToken(Sender: TObject;
Connection: TsgcWSConnection; OAuth2: TsgcHTTPOAuth2Request; aResponse: string);
begin
  DoLog('Access Token Issued');

  // ... save token in INIFile to recover the token if server is restarted
  DoSaveToken(OAuth2);
end;

procedure TFRMOAuth2Server.OAuth2OAuth2AfterValidateAccessToken(Sender: TObject;
Connection: TsgcWSConnection; OAuth2: TsgcHTTPOAuth2Request;
var IsValid: Boolean);
begin
  if IsValid then
    DoLog('Token Valid: ' + Connection.Guid)
  else
    DoLog('Token Invalid: ' + Connection.Guid);
end;

procedure TFRMOAuth2Server.OAuth2OAuth2Authentication
  (Connection: TsgcWSConnection; OAuth2: TsgcHTTPOAuth2Request;
aUser, aPassword: string; var Authenticated: Boolean);
begin
  if (aUser = 'user') and (aPassword = 'secret') then
  begin
    Authenticated := True;
    DoLog('#authentication OK');
  end
  else
    DoLog('#authentication ERROR');
end;

```

