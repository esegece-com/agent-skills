# TsgcHTTPServer_Tenancy - Example

Extracted from `FREST_Server.pas` in the **24.REST/01.REST_Server** demo: the interface `uses` clause, the `TsgcHTTPServer_Tenancy` instance declarations and the routines that use them.

API reference: [TsgcHTTPServer_Tenancy](../reference/api/TsgcHTTPServer_Tenancy.md)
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

    FTenancy: TsgcHTTPServer_Tenancy;

procedure TFRMRESTServer.cboTenantModeChange(Sender: TObject);
begin
{$IFDEF SGC_REST_SERVER}
  if FUpdating then
    exit;
  case cboTenantMode.ItemIndex of
    1:
      FTenancy.Resolution := trHost;
    2:
      FTenancy.Resolution := trPath;
    3:
      FTenancy.Resolution := trHeader;
    4:
      FTenancy.Resolution := trJWTClaim;
  else
    FTenancy.Resolution := trNone;
  end;
  FTenancy.HeaderName := txtTenantHeader.Text;
  FTenancy.DefaultTenant := txtDefaultTenant.Text;
  DoLog('Tenancy.Resolution = ' + GetTenantModeName);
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

procedure TFRMRESTServer.SyncUIFromOptions;
begin
  FUpdating := True;
  Try
    chkCORS.Checked := FServer.CORSOptions.Enabled;
    txtAllowOrigins.Text := FServer.CORSOptions.AllowOrigins;
    txtAllowHeaders.Text := FServer.CORSOptions.AllowHeaders;
    txtAllowMethods.Text := FServer.CORSOptions.AllowMethods;
    chkStatsActive.Checked := FStats.Active;
    chkMetrics.Checked := FStats.Endpoints.Metrics.Enabled;
    chkHealth.Checked := FStats.Endpoints.Health.Enabled;
    case FTenancy.Resolution of
      trHost:
        cboTenantMode.ItemIndex := 1;
      trPath:
        cboTenantMode.ItemIndex := 2;
      trHeader:
        cboTenantMode.ItemIndex := 3;
      trJWTClaim:
        cboTenantMode.ItemIndex := 4;
    else
      cboTenantMode.ItemIndex := 0;
    end;
    txtTenantHeader.Text := FTenancy.HeaderName;
    txtDefaultTenant.Text := FTenancy.DefaultTenant;
    chkFileStore.Checked := FUsers.Storage.StorageType = ustFile;
{$IFDEF SGC_HTML}
    if Assigned(FAdminConsole) then
      chkAdminConsole.Checked := FAdminConsole.Active;
{$ENDIF}
{$IFDEF SGC_HTTP_OPENAPI_SERVER}
    if Assigned(FOpenAPI) then
      chkOpenAPI.Checked := Assigned(FOpenAPI.Server);
{$ENDIF}
  Finally
    FUpdating := False;
  End;
end;

function TFRMRESTServer.GetTenantModeName: string;
begin
  case FTenancy.Resolution of
    trHost:
      Result := 'host';
    trPath:
      Result := 'path';
    trHeader:
      Result := 'header';
    trJWTClaim:
      Result := 'jwt';
  else
    Result := 'none';
  end;
end;

function TFRMRESTServer.RoutePath(const aDocument, aTenant: string): string;
var
  vPrefix: string;
begin
  Result := aDocument;
  // ... in path resolution the tenant is the first segment of the URL, drop it
  // ... so the routing below sees the same paths in every resolution mode
  if (FTenancy.Resolution = trPath) and (aTenant <> '') then
  begin
    vPrefix := '/' + aTenant;
    if SameText(Copy(Result, 1, Length(vPrefix) + 1), vPrefix + '/') then
      Result := Copy(Result, Length(vPrefix) + 1, Length(Result))
    else if SameText(Result, vPrefix) then
      Result := '/';
  end;
  if Result = '' then
    Result := '/';
end;

function TFRMRESTServer.BuildInfoJSON: string;
begin
  Result := '{"server":"TsgcHTTPRESTServer","port":' + IntToStr(FServer.Port) +
    ',"cors":{"enabled":' + JSONBool(FServer.CORSOptions.Enabled) +
    ',"allowOrigins":' + JSONString(FServer.CORSOptions.AllowOrigins) +
    ',"allowHeaders":' + JSONString(FServer.CORSOptions.AllowHeaders) +
    ',"allowMethods":' + JSONString(FServer.CORSOptions.AllowMethods) +
    '},"stats":{"active":' + JSONBool(FStats.Active) + ',"metrics":' +
    JSONBool(FStats.Endpoints.Metrics.Enabled) + ',"metricsPath":' +
    JSONString(FStats.Endpoints.Metrics.Path) + ',"health":' +
    JSONBool(FStats.Endpoints.Health.Enabled) + ',"healthPath":' +
    JSONString(FStats.Endpoints.Health.Path) + ',"requests":' +
    IntToStr(FStats.TotalRequests) + '},"tenancy":{"resolution":' +
    JSONString(GetTenantModeName) + ',"headerName":' +
    JSONString(FTenancy.HeaderName) + ',"claimName":' +
    JSONString(FTenancy.ClaimName) + ',"pathSegmentIndex":' +
    IntToStr(FTenancy.PathSegmentIndex) + ',"hostSuffix":' +
    JSONString(FTenancy.HostSuffix) + ',"defaultTenant":' +
    JSONString(FTenancy.DefaultTenant) + '},"users":{"count":' +
    IntToStr(FUsers.GetUserCount) + ',"storage":' +
    JSONString(GetEnumName(TypeInfo(TsgcUserStorageType),
    Ord(FUsers.Storage.StorageType))) + ',"encryptAtRest":' +
    JSONBool(FUsers.Storage.EncryptAtRest) + ',"basicAuth":' +
    JSONBool(FServer.Authentication.Basic.Enabled) + '}}';
end;

{ ... truncated, see the full demo at 24.REST/01.REST_Server/FREST_Server.pas }
```

