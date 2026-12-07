# TsgcHTMX_Router - Example

Extracted from `FormUnit1.pas` in the **40.DataSnap/Server_Indy_HTTP_HTML** demo: the interface `uses` clause, the `TsgcHTMX_Router` instance declarations and the routines that use them.

API reference: [TsgcHTMX_Router](../reference/api/TsgcHTMX_Router.md)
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

    FRouter: TsgcHTMX_Router;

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

```

