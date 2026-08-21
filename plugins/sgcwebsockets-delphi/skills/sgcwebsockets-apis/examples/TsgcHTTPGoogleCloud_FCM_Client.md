# TsgcHTTPGoogleCloud_FCM_Client - Example

Extracted from `FGoogleFCM.pas` in the **20.HTTP_Protocol/03.Google/03.Google_FCM** demo: the interface `uses` clause, the `TsgcHTTPGoogleCloud_FCM_Client` instance declarations and the routines that use them.

API reference: [TsgcHTTPGoogleCloud_FCM_Client](../reference/api/TsgcHTTPGoogleCloud_FCM_Client.md)
Source demo: `20.HTTP_Protocol/03.Google/03.Google_FCM` (file `FGoogleFCM.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, Vcl.StdCtrls, Vcl.ExtCtrls, sgcBase_Classes, sgcHTTP_Google_Cloud,
  sgcHTTP_Google_FCM, sgcHTTP, ComCtrls, sgcHTTP_Google_PubSub;

    GoogleFCM: TsgcHTTPGoogleCloud_FCM_Client;

procedure TFRMGoogleFCM.btnLoadJSONSettingsClick(Sender: TObject);
var
  oDialog: TOpenDialog;
begin
  oDialog := TOpenDialog.Create(nil);
  Try
    oDialog.Filter := 'JSON Files|*.json';
    if oDialog.Execute then
    begin
      GoogleFCM.LoadSettingsFromFile(oDialog.FileName);

      txtProject.Text := GoogleFCM.GoogleCloudOptions.JWT.ProjectId;
      txtJWTClientEmail.Text := GoogleFCM.GoogleCloudOptions.JWT.ClientEmail;
      txtJWTPrivateKeyId.Text := GoogleFCM.GoogleCloudOptions.JWT.PrivateKeyId;
      memoJWTPrivateKey.Lines.Text := GoogleFCM.GoogleCloudOptions.JWT.PrivateKey.Text;
    end;
  Finally
    oDialog.Free;
  End;
end;

procedure TFRMGoogleFCM.btnSendMessageClick(Sender: TObject);
begin
  DoAuthenticate;

  DoLog('SendMessage', GoogleFCM.SendMessage(txtProject.text, memoPayload.lines.text));
end;

procedure TFRMGoogleFCM.DoAuthenticate;
var
  oINI: TINIFile;
  vToken: string;
begin
  if pageControl1.ActivePage = tabOAuth2 then
  begin
    GoogleFCM.GoogleCloudOptions.Authentication := gcaOAuth2;
    if not FRefreshToken then
    begin
      FRefreshToken := True;

      oINI := TINIFile.Create(ChangeFileExt(Application.ExeName, '.ini'));
      Try
        vToken := oINI.ReadString('OAUTH2', 'Token', '');
        if vToken <> '' then
          GoogleFCM.RefreshToken(vToken);
      Finally
        oINI.Free;
      End;
    end;
  end
  else if pageControl1.ActivePage = tabServiceAccount then
    GoogleFCM.GoogleCloudOptions.Authentication := gcaJWT;
end;

procedure TFRMGoogleFCM.memoJWTPrivateKeyChange(Sender: TObject);
begin
  GoogleFCM.GoogleCloudOptions.JWT.PrivateKey.Text := memoJWTPrivateKey.Lines.Text;
end;

procedure TFRMGoogleFCM.txtClientIdChange(Sender: TObject);
begin
  GoogleFCM.GoogleCloudOptions.OAuth2.ClientId := txtClientId.Text;
end;

procedure TFRMGoogleFCM.txtClientSecretChange(Sender: TObject);
begin
  GoogleFCM.GoogleCloudOptions.OAuth2.ClientSecret := txtClientSecret.Text;
end;

procedure TFRMGoogleFCM.txtJWTClientEmailChange(Sender: TObject);
begin
  GoogleFCM.GoogleCloudOptions.JWT.ClientEmail := txtJWTClientEmail.Text;
  GoogleFCM.GoogleCloudOptions.JWT.Subject := txtJWTClientEmail.Text;
end;

procedure TFRMGoogleFCM.txtJWTPrivateKeyIdChange(Sender: TObject);
begin
  GoogleFCM.GoogleCloudOptions.JWT.PrivateKeyId := txtJWTPrivateKeyId.Text;
end;

```

