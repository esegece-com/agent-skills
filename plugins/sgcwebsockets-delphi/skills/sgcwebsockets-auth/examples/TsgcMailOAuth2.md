# TsgcMailOAuth2 - Example

Extracted from `FMailOAuth2.pas` in the **26.Authentication/06.Mail_OAuth2** demo: the interface `uses` clause, the `TsgcMailOAuth2` instance declarations and the routines that use them.

API reference: [TsgcMailOAuth2](../reference/api/TsgcMailOAuth2.md)
Source demo: `26.Authentication/06.Mail_OAuth2` (file `FMailOAuth2.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, SyncObjs,
  // indy (the sgc fork, the same Indy the library uses)
{$IFDEF SGC_INDY} sgcIdTCPClient {$ELSE} IdTCPClient {$ENDIF},
  // sgc
  sgcBase_Classes, sgcWebSocket_Types, sgcAuth_Mail_OAuth2;

    Mail: TsgcMailOAuth2;

procedure TFRMMailOAuth2.FormDestroy(Sender: TObject);
begin
  tmrUI.Enabled := False;
  Mail.Stop;
  FreeAndNil(FPendingLog);
  FreeAndNil(FLock);
end;

procedure TFRMMailOAuth2.DoConfigure;
var
  vProtocols: TsgcMailOAuth2Protocols;
  vPort: Integer;
begin
  Mail.Provider := TsgcMailOAuth2Provider(cboProvider.ItemIndex);
  Mail.Flow := TsgcMailOAuth2Flow(cboFlow.ItemIndex);
  Mail.TenantId := Trim(txtTenantId.Text);
  Mail.ClientId := Trim(txtClientId.Text);
  Mail.ClientSecret := Trim(txtClientSecret.Text);
  // ... the scopes follow the protocols
  vProtocols := [];
  if chkSMTP.Checked then
    Include(vProtocols, mpSMTP);
  if chkIMAP.Checked then
    Include(vProtocols, mpIMAP);
  if chkPOP3.Checked then
    Include(vProtocols, mpPOP3);
  Mail.Protocols := vProtocols;
  // ... loopback server of the authorization code flow: Entra ID accepts
  // ... http://localhost on any port, Google http://127.0.0.1
  vPort := StrToIntDef(Trim(txtPort.Text), 8080);
  Mail.LocalServerOptions.IP := '127.0.0.1';
  Mail.LocalServerOptions.Port := vPort;
  if Mail.Provider = mopGmail then
    Mail.LocalServerOptions.RedirectURL := 'http://127.0.0.1:' +
      IntToStr(vPort)
  else
    Mail.LocalServerOptions.RedirectURL := 'http://localhost:' +
      IntToStr(vPort);
  // ... OpenSSL 3 for the token requests
  Mail.HTTPClientOptions.TLSOptions.OpenSSL_Options.APIVersion := oslAPI_3_0;
  Mail.HTTPClientOptions.TLSOptions.IOHandler := iohNativeTLS;
end;

procedure TFRMMailOAuth2.DoLoadSettings;
var
  oIni: TIniFile;
  vProvider: Integer;
begin
  oIni := TIniFile.Create(GetIniFileName);
  Try
    vProvider := oIni.ReadInteger(CS_INI_SECTION, 'Provider', 0);
    if (vProvider >= 0) and (vProvider < cboProvider.Items.Count) then
      cboProvider.ItemIndex := vProvider;
    txtTenantId.Text := oIni.ReadString(CS_INI_SECTION, 'TenantId', '');
    txtClientId.Text := oIni.ReadString(CS_INI_SECTION, 'ClientId', '');
    txtUser.Text := oIni.ReadString(CS_INI_SECTION, 'User', '');
    Mail.RefreshToken := oIni.ReadString(CS_INI_SECTION, 'RefreshToken', '');
  Finally
    oIni.Free;
  End;
  if Mail.RefreshToken <> '' then
    DoLog('#refresh token loaded from ' + GetIniFileName +
      ', click Refresh to get a new access token');
end;

procedure TFRMMailOAuth2.btnSignInClick(Sender: TObject);
begin
  DoConfigure;
  if Mail.ClientId = '' then
  begin
    ShowMessage('Register an application with the provider and type its ' +
      'Client Id (see readme.html).');
    Exit;
  end;
  txtDeviceCode.Text := '';
  txtVerificationURI.Text := '';
  Try
    // ... browser + loopback server, or device code + polling
    Mail.Stop;
    Mail.Start;
    if Mail.Flow = mofDeviceCode then
      DoLog('#device code requested, follow the instructions below')
    else
      DoLog('#sign in and accept the consent screen in the browser');
  Except
    On E: Exception do
      DoLog('#sign in error: ' + E.Message);
  End;
end;

procedure TFRMMailOAuth2.btnRefreshClick(Sender: TObject);
begin
  DoConfigure;
  if Mail.RefreshToken = '' then
  begin
    ShowMessage('There is no refresh token yet, sign in first.');
    Exit;
  end;
  Try
    // ... synchronous, OnTokensChanged fires with the new tokens
    if Mail.Refresh then
      DoLog('#access token refreshed')
    else
      DoLog('#refresh failed, sign in again');
  Except
    On E: Exception do
      DoLog('#refresh error: ' + E.Message);
  End;
end;

procedure TFRMMailOAuth2.btnSendMailClick(Sender: TObject);
var
  oThread: TSMTPThread;
  vXOAuth2: string;
begin
  if Mail.AccessToken = '' then
  begin
    ShowMessage('Sign in first (or Refresh with a stored refresh token).');
    Exit;
  end;
  if (Trim(txtUser.Text) = '') or (Trim(txtTo.Text) = '') then
  begin
    ShowMessage('Type the mailbox of the signed in user and a recipient.');
    Exit;
  end;
  Try
    // ... access tokens live about one hour, refresh them before
    if (Mail.RefreshToken <> '') and (Mail.ExpiresAt > 0) and
      (Mail.ExpiresAt < sgcGetDateTimeAsUTC + 60 / SecsPerDay) then
    begin
      DoConfigure;
      Mail.Refresh;
    end;
    // ... base64("user=" + user + ^A + "auth=Bearer " + token + ^A^A)
    vXOAuth2 := Mail.GetXOAuth2(Trim(txtUser.Text));
  Except
    On E: Exception do
    begin
      DoLog('#send error: ' + E.Message);
      Exit;
    end;
  End;
  oThread := TSMTPThread.Create(self);
  oThread.FHost := GetSMTPHost(cboProvider.ItemIndex);
  oThread.FUser := Trim(txtUser.Text);
  oThread.FTo := Trim(txtTo.Text);
  oThread.FSubject := txtSubject.Text;
  oThread.FBody := CS_BODY;
  oThread.FCAFile := Trim(txtCAFile.Text);
  oThread.FXOAuth2 := vXOAuth2;
  FThread := oThread;
  FThreadDone := False;
  btnSendMail.Enabled := False;
{$IFDEF D2010}
  FThread.Start;
{$ELSE}
  FThread.Resume;
{$ENDIF}
end;

procedure TFRMMailOAuth2.btnSASLClick(Sender: TObject);
var
  vUser, vToken, vSMTP, vIMAP: string;
begin
  vUser := Trim(txtUser.Text);
  vToken := Mail.AccessToken;
  if vToken = '' then
  begin
    vUser := CS_SAMPLE_USER;
    vToken := CS_SAMPLE_TOKEN;
    DoLog('#not signed in, sample user and token: ' + vUser + ' ' + vToken);
  end
  else if vUser = '' then
    vUser := CS_SAMPLE_USER;
  vSMTP := GetSMTPHost(cboProvider.ItemIndex);
  vIMAP := GetIMAPHost(cboProvider.ItemIndex);
  // ... XOAUTH2: Microsoft 365 and Gmail
  DoLog('XOAUTH2 raw: ' + ShowControlChars(sgcGetXOAuth2Raw(vUser, vToken)));
  DoLog('XOAUTH2: ' + sgcGetXOAuth2(vUser, vToken));
  DoLog('  SMTP: AUTH XOAUTH2 <XOAUTH2>');
  DoLog('  IMAP: A1 AUTHENTICATE XOAUTH2 <XOAUTH2>');
  DoLog('  POP3: AUTH XOAUTH2, then <XOAUTH2> after the "+" reply');
  // ... OAUTHBEARER (RFC 7628): Gmail, the host and port are part of it
  DoLog('OAUTHBEARER raw (' + vSMTP + ':' + IntToStr(CS_SMTP_PORT) + '): ' +
    ShowControlChars(sgcGetOAuthBearerRaw(vUser, vSMTP, CS_SMTP_PORT,
    vToken)));
  DoLog('OAUTHBEARER SMTP: ' + sgcGetOAuthBearer(vUser, vSMTP, CS_SMTP_PORT,
    vToken));
  DoLog('OAUTHBEARER IMAP (' + vIMAP + ':993): ' + sgcGetOAuthBearer(vUser,
    vIMAP, 993, vToken));
end;

procedure TFRMMailOAuth2.MailTokensChanged(Sender: TObject;
  const AccessToken, RefreshToken: String; const ExpiresAt: TDateTime);
begin
  // ... can fire in the loopback server or the device code polling thread
  FLock.Enter;
  Try
    FTokensChanged := True;
    FExpiresAt := ExpiresAt;
    FRefreshToken := RefreshToken;
  Finally
    FLock.Leave;
  End;
  DoLog('#tokens received, the access token expires at ' +
    FormatDateTime('hh:nn:ss', ExpiresAt) + ' UTC');
end;

procedure TFRMMailOAuth2.MailDeviceCode(Sender: TObject;
  const UserCode, VerificationURI, VerificationURIComplete: String;
  const ExpiresIn: Integer);
begin
  FLock.Enter;
  Try
    FDeviceChanged := True;
    FUserCode := UserCode;
    FVerificationURI := VerificationURI;
  Finally
    FLock.Leave;
  End;
  DoLog('#open ' + VerificationURI + ' and type the code ' + UserCode +
    ' (valid ' + IntToStr(ExpiresIn) + ' seconds)');
end;

procedure TFRMMailOAuth2.MailError(Sender: TObject;
  const Error, ErrorDescription: String);
begin
  DoLog('#error: ' + Error + ' ' + ErrorDescription);
end;

```

