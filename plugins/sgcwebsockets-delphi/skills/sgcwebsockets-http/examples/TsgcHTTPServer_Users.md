# TsgcHTTPServer_Users - Example

Extracted from `FREST_Server.pas` in the **24.REST/01.REST_Server** demo: the interface `uses` clause, the `TsgcHTTPServer_Users` instance declarations and the routines that use them.

API reference: [TsgcHTTPServer_Users](../reference/api/TsgcHTTPServer_Users.md)
Source demo: `24.REST/01.REST_Server` (file `FREST_Server.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, SyncObjs, TypInfo,
  // indy
{$IFDEF SGC_INDY}sgcIdContext{$ELSE}IdContext{$ENDIF},
{$IFDEF SGC_INDY}sgcIdCustomHTTPServer{$ELSE}IdCustomHTTPServer{$ENDIF},
  // sgc
{$IFDEF SGC_REST_SERVER}{$IFDEF SGC_HTML}
  sgcHTML_AdminConsole, sgcWebSocket_Const, sgcWebSocket_Resources,
{$ENDIF}{$ENDIF}
{$IFDEF SGC_REST_SERVER}{$IFDEF SGC_HTTP_OPENAPI_SERVER}
  sgcHTTP_OpenAPI_Server, sgcHTTP_OpenAPI_Server_Engine,
  sgcWebSocket_Server_API_OpenAPI,
{$ENDIF}{$ENDIF}
  sgcWebSocket_Classes, sgcHTTP_Server, sgcHTTP_REST_Server,
  sgcHTTP_REST_Server_Stats, sgcHTTP_REST_Server_Tenancy,
  sgcHTTP_REST_Server_Users;

    FUsers: TsgcHTTPServer_Users;

procedure TFRMRESTServer.chkFileStoreClick(Sender: TObject);
begin
{$IFDEF SGC_REST_SERVER}
  if FUpdating then
    exit;
  if chkFileStore.Checked then
  begin
    FUsers.Storage.StorageType := ustFile;
    FUsers.Storage.FileName := FStoreFileName;
    FUsers.Storage.EncryptAtRest := True;
    FUsers.Storage.EncryptionKey := FEncryptionKey;
    DoLog('User store = ustFile, EncryptAtRest = True, file ' + FStoreFileName);
  end
  else
  begin
    FUsers.Storage.StorageType := ustMemory;
    FUsers.Storage.EncryptAtRest := False;
    DoLog('User store = ustMemory');
  end;
{$ENDIF}
end;

procedure TFRMRESTServer.btnAddUserClick(Sender: TObject);
{$IFDEF SGC_REST_SERVER}
var
  vId: string;
{$ENDIF}
begin
{$IFDEF SGC_REST_SERVER}
  Try
    vId := FUsers.AddUser(txtUser.Text, txtPassword.Text, txtRoles.Text,
      'created by the demo');
    if vId <> '' then
      DoLog('AddUser("' + txtUser.Text + '") = ' + vId)
    else
      DoLog('AddUser("' + txtUser.Text +
        '") returned an empty id: the user already exists or the name is empty');
  Except
    on E: Exception do
      DoLog('AddUser failed: ' + E.Message);
  End;
{$ENDIF}
end;

procedure TFRMRESTServer.btnValidateClick(Sender: TObject);
begin
{$IFDEF SGC_REST_SERVER}
  Try
    if FUsers.ValidateCredentials(txtUser.Text, txtPassword.Text) then
      DoLog('ValidateCredentials("' + txtUser.Text + '") = True, roles: ' +
        FUsers.GetUserRoles(txtUser.Text))
    else
      DoLog('ValidateCredentials("' + txtUser.Text + '") = False');
  Except
    on E: Exception do
      DoLog('ValidateCredentials failed: ' + E.Message);
  End;
{$ENDIF}
end;

procedure TFRMRESTServer.btnListUsersClick(Sender: TObject);
{$IFDEF SGC_REST_SERVER}
var
  i: Integer;
  oInfo: TsgcUserInfo;
{$ENDIF}
begin
{$IFDEF SGC_REST_SERVER}
  DoLog('GetUserCount = ' + IntToStr(FUsers.GetUserCount));
  for i := 0 to FUsers.GetUserCount - 1 do
  begin
    if not FUsers.GetUserByIndex(i, oInfo) then
      Continue;
    // ... PasswordHash and Salt are blanked by the component before the record
    // ... is handed out, the enumeration can never leak a credential
    DoLog('  [' + IntToStr(i) + '] ' + oInfo.Username + ' roles="' + oInfo.Roles
      + '" enabled=' + JSONBool(oInfo.Enabled) + ' hash="' + oInfo.PasswordHash
      + '" salt="' + oInfo.Salt + '"');
  end;
{$ENDIF}
end;

procedure TFRMRESTServer.btnSaveStoreClick(Sender: TObject);
begin
{$IFDEF SGC_REST_SERVER}
  Try
    FUsers.Storage.FileName := FStoreFileName;
    FUsers.Storage.EncryptionKey := FEncryptionKey;
    FUsers.SaveToFile(FStoreFileName);
    DoLog('SaveToFile("' + FStoreFileName + '") done, EncryptAtRest = ' +
      JSONBool(FUsers.Storage.EncryptAtRest));
  Except
    on E: Exception do
      DoLog('SaveToFile failed: ' + E.Message);
  End;
{$ENDIF}
end;

procedure TFRMRESTServer.btnLoadStoreClick(Sender: TObject);
begin
{$IFDEF SGC_REST_SERVER}
  Try
    FUsers.Storage.EncryptionKey := FEncryptionKey;
    FUsers.LoadFromFile(FStoreFileName);
    DoLog('LoadFromFile("' + FStoreFileName + '") done, GetUserCount = ' +
      IntToStr(FUsers.GetUserCount));
  Except
    on E: Exception do
      DoLog('LoadFromFile failed: ' + E.Message);
  End;
{$ENDIF}
end;

procedure TFRMRESTServer.btnReloadFreshClick(Sender: TObject);
{$IFDEF SGC_REST_SERVER}
var
  oFresh: TsgcHTTPServer_Users;
{$ENDIF}
begin
{$IFDEF SGC_REST_SERVER}
  // ... a brand new component, with no shared state at all, reads the file the
  // ... running store wrote. Hashing.Salt is a pepper and is left empty on both
  // ... sides: had the running store set one, this instance would have to set
  // ... exactly the same value or every password would be rejected here.
  oFresh := TsgcHTTPServer_Users.Create(nil);
  Try
    oFresh.Storage.StorageType := ustFile;
    oFresh.Storage.FileName := FStoreFileName;
    oFresh.Storage.EncryptAtRest := True;
    oFresh.Storage.EncryptionKey := FEncryptionKey;
    oFresh.Hashing.Salt := '';
    Try
      oFresh.LoadFromFile(FStoreFileName);
      DoLog('fresh TsgcHTTPServer_Users: GetUserCount = ' +
        IntToStr(oFresh.GetUserCount) + ', ValidateCredentials("' + txtUser.Text
        + '") = ' + JSONBool(oFresh.ValidateCredentials(txtUser.Text,
        txtPassword.Text)));
    Except
      on E: Exception do
        DoLog('fresh instance reload failed: ' + E.Message);
    End;
  Finally
    oFresh.Free;
  End;
{$ENDIF}
end;

procedure TFRMRESTServer.CreateRESTComponents;
begin
  // ... the four components are created here instead of being dropped on the
  // ... form, so the form still streams when SGC_REST_SERVER is not defined
  // ... and the demo can report the missing define instead of failing to load.
  FStats := TsgcHTTPServerStats.Create(self);
  FStats.OnStats := StatsEvent;

  FTenancy := TsgcHTTPServer_Tenancy.Create(self);
  FTenancy.OnResolveTenant := TenancyResolveTenant;

  FUsers := TsgcHTTPServer_Users.Create(self);
  FUsers.OnException := UsersException;

  FServer := TsgcHTTPRESTServer.Create(self);
  FServer.ServerStats := FStats;
  FServer.Tenancy := FTenancy;
  FServer.OnStartup := ServerStartup;
  FServer.OnShutdown := ServerShutdown;
  FServer.OnCommandGet := ServerCommandGet;
  FServer.OnCommandOther := ServerCommandOther;
  FServer.OnAuthentication := ServerAuthentication;
  // ... the user store is published on the server Authentication and that is
  // ... all the wiring HTTP Basic needs: the Basic gate resolves the
  // ... credentials against this store by itself, exactly as the WebSocket
  // ... handshake does. No OnAuthentication handler is required for it.
  FServer.Authentication.Users := FUsers;

{$IFDEF SGC_HTML}
  // ... the console renders, it does not serve: it never registers itself with
  // ... any server and mounts no route. Attaching the two data sources is all
  // ... the wiring it takes, without them every section renders the
  // ... "not available" alert instead of the numbers.
  FAdminConsole := TsgcHTMLAdminConsole.Create(self);
  FAdminConsole.Title := 'sgcWebSockets REST Server';
  FAdminConsole.BasePath := CS_DEMO_ADMIN_BASEPATH;
  FAdminConsole.ServerStats := FStats;
  FAdminConsole.Users := FUsers;
{$ENDIF}
{$IFDEF SGC_HTTP_OPENAPI_SERVER}
  // ... the plugin, attached to the REST server. Server is typed
  // ... TsgcWSComponent_Server and TsgcHTTPRESTServer descends from it through
  // ... TsgcHTTPServer -> TsgcHTTPServer_Base -> TsgcServer_Indy_Base, so this
  // ... single assignment is the whole wiring: the server offers the plugin
  // ... every HTTP request from DoBeforeOnCommand, after the authentication
  // ... gate and before OnCommandGet.
  FOpenAPI := TsgcWSAPIServer_OpenAPI.Create(self);
  FOpenAPI.OpenAPIOptions.Endpoint.BasePath := CS_DEMO_OPENAPI_BASEPATH;
  FOpenAPI.OpenAPIOptions.Endpoint.ServeSpec := True;
  FOpenAPI.OpenAPIOptions.Endpoint.ServeSwaggerUI := True;
  FOpenAPI.OnRequest := OpenAPIRequest;
  // ... parsed here, at startup, instead of leaving Endpoint.SpecFile to the
  // ... lazy load of the engine. See the comment on CS_DEMO_OPENAPI_SPEC.
  FOpenAPI.LoadFromString(CS_DEMO_OPENAPI_SPEC);
  FOpenAPI.Server := FServer;
{$ENDIF}
end;

{ ... truncated, see the full demo at 24.REST/01.REST_Server/FREST_Server.pas }
```

