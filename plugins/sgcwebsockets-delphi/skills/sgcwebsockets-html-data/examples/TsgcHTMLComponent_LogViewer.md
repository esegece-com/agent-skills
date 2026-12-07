# TsgcHTMLComponent_LogViewer - Example

Extracted from `FormUnit1.pas` in the **40.DataSnap/Server_Indy_HTTP_HTML** demo: the interface `uses` clause, the `TsgcHTMLComponent_LogViewer` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_LogViewer](../reference/api/TsgcHTMLComponent_LogViewer.md)
Source demo: `40.DataSnap/Server_Indy_HTTP_HTML` (file `FormUnit1.pas`)

```pascal
uses
  Winapi.Messages, System.SysUtils, System.Variants,
  System.Classes, System.DateUtils, Vcl.Graphics, Vcl.Controls, Vcl.Forms,
  Vcl.Dialogs, Vcl.AppEvnts, Vcl.StdCtrls, Vcl.ExtCtrls, Web.HTTPApp,
  // sgc
  sgcWebSocket_Server_WebBrokerBridge, sgcWebSocket_Classes, sgcWebSocket_Types,
  sgcBase_Classes, sgcHTTP_Classes, sgcHTTP_OAuth_Server, sgcHTTP_OAuth2_Server,
  sgcHTTP, sgcIdContext, sgcIdCustomHTTPServer,
  sgcHTMX_Engine_Server_WebBrokerBridge, sgcHTMX_Router,
  sgcHTML_Component_LogViewer;

    FLogViewer: TsgcHTMLComponent_LogViewer;

procedure TForm1.FormCreate(Sender: TObject);
var
  oRoute: TsgcHTMX_Route;
begin
  // ...server
  FServer := TsgcWSHTTPWebBrokerBridgeServer.Create(Self);
  FServer.Options.HTMLFiles := True;
  FServer.OnMessage := OnWebSocketMessage;
  FServer.OnCommandRequest := OnCommandRequestEvent;
  // ... oauth2
  FOAuth2 := TsgcHTTP_OAuth2_Server.Create(Self);
  FOAuth2.OnOAuth2Authentication := OnOAuth2AuthenticationEvent;
  // ... dashboard state
  FHistory := TStringList.Create;
  FLogViewer := TsgcHTMLComponent_LogViewer.Create(Self);
  FLogViewer.LogID := 'dash-log';
  FLogViewer.Title := 'Server Log';
  FLogViewer.CSSHeight := '320px';
  FLogViewer.MaxLines := 100;
  // ... htmx router: routes are served over HTTP GET and WebSocket messages
  FRouter := TsgcHTMX_Router.Create(Self);
  oRoute := FRouter.Routes.Add;
  oRoute.Path := '/dashboard/refresh';
  oRoute.OnRoute := OnDashboardRefreshRoute;
  oRoute := FRouter.Routes.Add;
  oRoute.Path := '/dashboard/status';
  oRoute.OnRoute := OnDashboardStatusRoute;
  // ... htmx engine bound to the WebBroker bridge server: it claims the
  // dashboard page, the js/css assets and the router routes, and lets every
  // other request fall through to the DataSnap dispatcher. The /test handler
  // assigned above keeps working because the engine chains it.
  FEngine := TsgcHTMX_Engine_Server_WebBrokerBridge.Create(Self);
  FEngine.Router := FRouter;
  FEngine.Template.WSEndpoint := '/htmx-ws';
  FEngine.Template.Title := 'DataSnap Realtime Dashboard';
  FEngine.Server := FServer;
  FStartTime := Now;
  DoRefreshDashboardBody;
end;

procedure TForm1.DoRefreshDashboardBody;
begin
  // ... snapshot served to browsers requesting GET /
  FEngine.Template.BodyContent := TDashboardPages.BuildDashboardBody
    (GetUptimeText, FRequestCount, FServer.Count, FHistory, FLogViewer);
end;

procedure TForm1.Timer1Timer(Sender: TObject);
var
  vTime: string;
  vDelta: Integer;
begin
  if not FServer.Active then
    Exit;
  vDelta := FRequestCount - FLastRequestCount;
  FLastRequestCount := FRequestCount;
  vTime := FormatDateTime('hh:nn:ss', Now);
  FHistory.Add(vTime + '=' + IntToStr(vDelta));
  while FHistory.Count > 12 do
    FHistory.Delete(0);
  FLogViewer.AddLine(llInfo, Format('%d HTTP requests in the last interval, ' +
    '%d WebSocket clients connected', [vDelta, FServer.Count]), 'monitor');
  // ... push live updates to every connected browser over WebSockets
  FEngine.BroadcastFragment(TDashboardPages.BuildStatsFragments(GetUptimeText,
    FRequestCount, FServer.Count));
  FEngine.BroadcastFragment(TDashboardPages.BuildChartPushFragment
    (vTime, vDelta));
  FEngine.BroadcastFragment(FLogViewer.GetLastLineFragmentHTML);
  // ... refresh the page snapshot served to new visitors
  DoRefreshDashboardBody;
end;

procedure TForm1.StartServer;
begin
  if not FServer.Active then
  begin
    FServer.Bindings.Clear;
    FServer.DefaultPort := StrToInt(EditPort.Text);
    if chkSSL.Checked then
    begin
      FServer.SSLOptions.Version := tls1_3;
      FServer.SSLOptions.CertFile := 'sgc.pem';
      FServer.SSLOptions.KeyFile := 'sgc.pem';
      FServer.SSLOptions.RootCertFile := 'sgc.pem';
      FServer.SSLOptions.Port := StrToInt(EditPort.Text);
      case cboOpenSSLAPI.ItemIndex of
        1:
          FServer.SSLOptions.OpenSSL_Options.APIVersion := oslAPI_1_1;
        2:
          FServer.SSLOptions.OpenSSL_Options.APIVersion := oslAPI_3_0;
      else
        FServer.SSLOptions.OpenSSL_Options.APIVersion := oslAPI_1_0;
      end;
      case cboTLSVersion.ItemIndex of
        1:
          FServer.SSLOptions.Version := tls1_0;
        2:
          FServer.SSLOptions.Version := tls1_1;
        3:
          FServer.SSLOptions.Version := tls1_2;
        4:
          FServer.SSLOptions.Version := tls1_3;
      else
        FServer.SSLOptions.Version := tlsUndefined;
      end;
    end;
    FServer.SSL := chkSSL.Checked;

    FServer.Authentication.Enabled := False;
    FServer.Authentication.OAuth.OAuth2 := nil;
    if FServer.SSL then
    begin
      if chkOAuth2.Checked then
      begin
        FOAuth2.Apps.Clear;
        FOAuth2.Apps.AddApp(txtAppName.Text, txtRedirectURI.Text,
          txtClientId.Text, txtClientSecret.Text);
        FServer.Authentication.Enabled := True;
        FServer.Authentication.OAuth.OAuth2 := FOAuth2;
      end;
    end;

    FServer.Active := True;
    // ... reset dashboard stats and start the live broadcast timer
    FStartTime := Now;
    FRequestCount := 0;
    FLastRequestCount := 0;
    FHistory.Clear;
    FLogViewer.Clear;
    FLogViewer.AddLine(llInfo, Format('Server started on port %s',
      [EditPort.Text]), 'server');
    DoRefreshDashboardBody;
    Timer1.Enabled := True;
  end;
end;

```

