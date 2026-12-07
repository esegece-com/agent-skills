# TsgcHTTPRESTServer - Example

Extracted from `FREST_Server.pas` in the **24.REST/01.REST_Server** demo: the interface `uses` clause, the `TsgcHTTPRESTServer` instance declarations and the routines that use them.

API reference: [TsgcHTTPRESTServer](../reference/api/TsgcHTTPRESTServer.md)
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

    FServer: TsgcHTTPRESTServer;

procedure TFRMRESTServer.FormDestroy(Sender: TObject);
begin
  tmrLog.Enabled := False;
{$IFDEF SGC_REST_SERVER}
  if Assigned(FServer) then
  begin
    Try
      FServer.Active := False;
    Except
      // ... shutting down, nothing useful can be reported here
    End;
  end;
{$ENDIF}
  FreeAndNil(FLogBuffer);
  FreeAndNil(FLogCS);
end;

procedure TFRMRESTServer.btnStartClick(Sender: TObject);
begin
{$IFDEF SGC_REST_SERVER}
  ApplyOptions;
  FServer.Port := StrToIntDef(txtPort.Text, 5876);
  FServer.Bindings.Clear;
  With FServer.Bindings.Add do
  begin
    Port := StrToIntDef(txtPort.Text, 5876);
    IP := txtHost.Text;
  end;
  FServer.Active := True;
{$ENDIF}
end;

procedure TFRMRESTServer.btnStopClick(Sender: TObject);
begin
{$IFDEF SGC_REST_SERVER}
  FServer.Active := False;
{$ENDIF}
end;

procedure TFRMRESTServer.chkCORSClick(Sender: TObject);
begin
{$IFDEF SGC_REST_SERVER}
  if FUpdating then
    exit;
  // ... CORSOptions is the live options object of the server, so the switch
  // ... takes effect on the very next request, with the server running
  FServer.CORSOptions.Enabled := chkCORS.Checked;
{$IFDEF SGC_HTTP_OPENAPI_SERVER}
  // ... ONE checkbox drives BOTH CORS policies, and the two carry identical
  // ... values. That is deliberate and it is the configuration to copy.
  // ...
  // ... The server and the OpenAPI engine each own a CORS policy and each
  // ... answers a different half of a cross origin call:
  // ...
  // ...   * the OPTIONS preflight is ALWAYS answered by the server, even for a
  // ...     path the engine owns. TsgcHTTPRESTServer.DoBeforeOnCommand serves
  // ...     it before it calls inherited, so the engine never sees it.
  // ...   * the actual response on a path the engine owns is stamped by the
  // ...     ENGINE. The server adds its own headers only once the APIs have
  // ...     declined the request, which is also why nothing is ever emitted
  // ...     twice: no response can carry Access-Control-Allow-Origin more than
  // ...     once, and a browser rejects a response that does.
  // ...
  // ... So leaving only one of the two on is what actually breaks:
  // ...   * server only: the preflight succeeds and the answer to the real
  // ...     call carries no CORS header at all, the browser blocks it.
  // ...   * engine only: the engine answers the preflight of EVERY path of the
  // ...     server, including the ones it does not own, while /api/..., /health
  // ...     and /metrics answer with no header. Same failure, other half.
  // ... Both on, with the same values, is the only combination where every
  // ... path answers consistently, and the values must match: a preflight
  // ... approving one origin followed by a response allowing another is
  // ... refused by the browser just the same.
  if Assigned(FOpenAPI) then
  begin
    FOpenAPI.OpenAPIOptions.CORS.Enabled := chkCORS.Checked;
    DoLog('OpenAPIOptions.CORS.Enabled = ' +
      JSONBool(FOpenAPI.OpenAPIOptions.CORS.Enabled) +
      ' (kept identical to CORSOptions.Enabled on purpose)');
  end;
{$ENDIF}
  DoLog('CORSOptions.Enabled = ' + JSONBool(FServer.CORSOptions.Enabled));
{$ENDIF}
end;

procedure TFRMRESTServer.txtCORSChange(Sender: TObject);
begin
{$IFDEF SGC_REST_SERVER}
  if FUpdating then
    exit;
  FServer.CORSOptions.AllowOrigins := txtAllowOrigins.Text;
  FServer.CORSOptions.AllowHeaders := txtAllowHeaders.Text;
  FServer.CORSOptions.AllowMethods := txtAllowMethods.Text;
{$IFDEF SGC_HTTP_OPENAPI_SERVER}
  // ... the same three values on the engine. The preflight is answered by the
  // ... server and the real response on an OpenAPI path by the engine, so a
  // ... difference between the two policies is what a browser reports as a
  // ... CORS failure. Keeping them in step is not cosmetic.
  if Assigned(FOpenAPI) then
  begin
    FOpenAPI.OpenAPIOptions.CORS.AllowOrigins := txtAllowOrigins.Text;
    FOpenAPI.OpenAPIOptions.CORS.AllowHeaders := txtAllowHeaders.Text;
    FOpenAPI.OpenAPIOptions.CORS.AllowMethods := txtAllowMethods.Text;
  end;
{$ENDIF}
{$ENDIF}
end;

procedure TFRMRESTServer.chkBasicAuthClick(Sender: TObject);
begin
{$IFDEF SGC_REST_SERVER}
  if FUpdating then
    exit;
  FServer.Authentication.Enabled := chkBasicAuth.Checked;
  FServer.Authentication.Basic.Enabled := chkBasicAuth.Checked;
  DoLog('HTTP Basic authentication = ' + JSONBool(chkBasicAuth.Checked) +
    ' (credentials are resolved against Authentication.Users). The admin ' +
    'console is NOT affected, it always authenticates on its own.');
{$ENDIF}
end;

procedure TFRMRESTServer.chkOpenAPIClick(Sender: TObject);
begin
  if FUpdating then
    exit;
{$IFDEF SGC_REST_SERVER}
{$IFDEF SGC_HTTP_OPENAPI_SERVER}
  if not Assigned(FOpenAPI) then
    exit;
  // ... the plugin has no Active property, Server is the switch: assigning it
  // ... registers the plugin with the server and clearing it unregisters,
  // ... both while the server keeps running. With it detached the server
  // ... offers the request to nobody and /openapi/... falls through to the
  // ... routing of the demo, which answers its 404.
  if chkOpenAPI.Checked then
    FOpenAPI.Server := FServer
  else
    FOpenAPI.Server := nil;
  DoLog('OpenAPI plugin attached = ' + JSONBool(Assigned(FOpenAPI.Server)) +
    ', BasePath = ' + FOpenAPI.OpenAPIOptions.Endpoint.BasePath);
{$ELSE}
  DoLog('the OpenAPI plugin is not available in this build: ' +
    'SGC_HTTP_OPENAPI_SERVER is not defined in sgcVer.inc.');
{$ENDIF}
{$ELSE}
  DoLog('the OpenAPI plugin is not available in this build: ' +
    'SGC_REST_SERVER is not defined in sgcVer.inc.');
{$ENDIF}
end;

{ ... truncated, see the full demo at 24.REST/01.REST_Server/FREST_Server.pas }
```

