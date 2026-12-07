# TsgcLDAPClient - Example

Extracted from `FLDAP.pas` in the **26.Authentication/05.LDAP_ActiveDirectory** demo: the interface `uses` clause, the `TsgcLDAPClient` instance declarations and the routines that use them.

API reference: [TsgcLDAPClient](../reference/api/TsgcLDAPClient.md)
Source demo: `26.Authentication/05.LDAP_ActiveDirectory` (file `FLDAP.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, ComCtrls, SyncObjs,
  // sgc
  sgcBase_Classes, sgcWebSocket_Types, sgcAuth_LDAP_Classes,
  sgcAuth_LDAP_Client;

    LDAP: TsgcLDAPClient;

procedure TLDAPThread.DoConnect;
var
  oLDAP: TsgcLDAPClient;
begin
  oLDAP := FForm.LDAP;
  // ... TCP connection, then the LDAPS handshake or the StartTLS upgrade
  oLDAP.Connect;
  if (oLDAP.BindDN = '') and (oLDAP.Password = '') then
    FForm.DoLog('#anonymous session, no bind')
  else if oLDAP.Bind(oLDAP.BindDN, oLDAP.Password) then
    FForm.DoLog('#bound as ' + oLDAP.BindDN)
  else
    FForm.DoLog('#bind rejected (' + IntToStr(oLDAP.LastResultCode) +
      '): ' + oLDAP.LastErrorMessage);
end;

procedure TLDAPThread.DoSearch;
var
  vCount: Integer;
begin
  // ... Simple Paged Results when PageSize > 0, all pages are read
  vCount := FForm.LDAP.Search(FForm.LDAP.BaseDN, FParam1, FScope,
    FAttributes, FEntries);
  FForm.DoLog('#search ' + FParam1 + ': ' + IntToStr(vCount) +
    ' entries, ' + IntToStr(FEntries.Referrals.Count) + ' referrals');
end;

procedure TLDAPThread.DoAuthenticate;
var
  oLDAP: TsgcLDAPClient;
begin
  oLDAP := FForm.LDAP;
  // ... binds as the user, then binds again with BindDN / Password
  if oLDAP.Authenticate(FParam1, FParam2, FUserDN) then
    FResultText := 'Valid credentials'
  else
    FResultText := 'Rejected (' + IntToStr(oLDAP.LastResultCode) + '): ' +
      oLDAP.LastErrorMessage;
  FForm.DoLog('#authenticate ' + FParam1 + ': ' + FResultText);
  if FUserDN <> '' then
    FForm.DoLog('#user DN: ' + FUserDN);
end;

procedure TLDAPThread.DoGroups;
var
  i: Integer;
begin
  // ... nested: LDAP_MATCHING_RULE_IN_CHAIN, Active Directory only
  FForm.LDAP.GetUserGroups(FParam1, FGroups, FNested);
  FForm.DoLog('#groups of ' + FParam1 + ': ' + IntToStr(FGroups.Count));
  for i := 0 to FGroups.Count - 1 do
    FForm.DoLog('  ' + FGroups[i]);
end;

procedure TLDAPThread.Execute;
begin
  Try
    Try
      case FOperation of
        ldopConnect:
          DoConnect;
        ldopDisconnect:
          FForm.LDAP.Disconnect;
        ldopWhoAmI:
          FForm.DoLog('#whoami: "' + FForm.LDAP.WhoAmI +
            '" (empty = anonymous)');
        ldopSearch:
          DoSearch;
        ldopAuthenticate:
          DoAuthenticate;
        ldopGroups:
          DoGroups;
      end;
    Except
      On E: Exception do
        FForm.DoLog('#operation failed: ' + E.Message);
    End;
  Finally
    FForm.DoThreadDone;
  End;
end;

procedure TFRMLDAP.DoConfigure;
begin
  LDAP.Host := Trim(txtHost.Text);
  LDAP.Security := TsgcLDAPSecurity(cboSecurity.ItemIndex);
  LDAP.Port := StrToIntDef(Trim(txtPort.Text), 389);
  LDAP.BindDN := Trim(txtBindDN.Text);
  LDAP.Password := txtPassword.Text;
  // ... OpenSSL 3 for LDAPS and StartTLS, the certificate chain is
  // ... checked against the root CA file (PEM) and the host name
  LDAP.TLSOptions.OpenSSL_Options.APIVersion := oslAPI_3_0;
  LDAP.TLSOptions.IOHandler := iohNativeTLS;
  // ... native TLS trusts the Windows root store too, not only RootCertFile
  LDAP.TLSOptions.NativeTLS_Options.UseSystemRoots := True;
  LDAP.TLSOptions.VerifyCertificate := chkVerify.Checked;
  LDAP.TLSOptions.RootCertFile := Trim(txtCAFile.Text);
  if chkVerify.Checked then
  begin
    LDAP.TLSOptions.OpenSSL_Options.X509Checks.Mode := [oslx509chHostName];
    LDAP.TLSOptions.OpenSSL_Options.X509Checks.HostName := LDAP.Host;
  end
  else
    LDAP.TLSOptions.OpenSSL_Options.X509Checks.Mode := [];
  DoConfigureOperation;
end;

procedure TFRMLDAP.DoConfigureOperation;
begin
  // ... settings that can change while the connection is open
  LDAP.BaseDN := Trim(txtBaseDN.Text);
  LDAP.PageSize := StrToIntDef(Trim(txtPageSize.Text), 500);
  LDAP.AuthenticationMode := TsgcLDAPAuthenticationMode(cboMode.ItemIndex);
  LDAP.UserSearchFilter := Trim(txtUserFilter.Text);
  LDAP.UPNSuffix := Trim(txtUPNSuffix.Text);
  LDAP.Domain := Trim(txtDomain.Text);
end;

procedure TFRMLDAP.DoShowResult(aThread: TLDAPThread);
begin
  case aThread.FOperation of
    ldopSearch:
      DoShowEntries(aThread.FEntries);
    ldopAuthenticate:
      begin
        lblAuthResult.Caption := aThread.FResultText;
        if aThread.FUserDN <> '' then
          txtUserDN.Text := aThread.FUserDN;
      end;
  end;
  if LDAP.Connected then
    lblStatus.Caption := 'Connected to ' + LDAP.Host
  else
    lblStatus.Caption := 'Disconnected';
end;

procedure TFRMLDAP.LDAPConnect(Sender: TObject);
begin
  DoLog('#connected to ' + LDAP.Host + ':' + IntToStr(LDAP.Port));
end;

procedure TFRMLDAP.LDAPDisconnect(Sender: TObject);
begin
  DoLog('#disconnected');
end;

procedure TFRMLDAP.LDAPError(Sender: TObject; const aError: string);
begin
  DoLog('#OnError: ' + aError);
end;

```

