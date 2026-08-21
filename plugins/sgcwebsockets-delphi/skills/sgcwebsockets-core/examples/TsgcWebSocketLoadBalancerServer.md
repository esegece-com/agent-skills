# TsgcWebSocketLoadBalancerServer - Example

Extracted from `fLoadBalancer.pas` in the **04.WebSocket_Other_Samples/03.LoadBalancer_Server** demo: the interface `uses` clause, the `TsgcWebSocketLoadBalancerServer` instance declarations and the routines that use them.

API reference: [TsgcWebSocketLoadBalancerServer](../reference/api/TsgcWebSocketLoadBalancerServer.md)
Source demo: `04.WebSocket_Other_Samples/03.LoadBalancer_Server` (file `fLoadBalancer.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, StrUtils,
  sgcWebSocket_Classes, sgcWebSocket_Server,
  sgcWebSocket_LoadBalancer_Server, sgcWebSocket, sgcWebSocket_Client,
  ExtCtrls, sgcWebSocket_LoadBalancer_Message, sgcWebSocket_Classes_Indy,
  sgcBase_Classes, sgcSocket_Classes, sgcTCP_Classes, sgcIdContext,
  sgcIdCustomHTTPServer, ComCtrls, sgcWebSocket_Types;

    LoadBalancer: TsgcWebSocketLoadBalancerServer;

procedure TfrmLoadBalancer.btnStartServersClick(Sender: TObject);
begin
  LoadBalancer.HTTP2Options.Enabled := chkHTTP2.Checked;
  if LoadBalancer.HTTP2Options.Enabled then
  begin
    LoadBalancer.SSLOptions.OpenSSL_Options.APIVersion := oslAPI_1_1;
    LoadBalancer.SSLOptions.Version := tls1_3;
  end
  else
  begin
    case cboOpenSSLAPI.ItemIndex of
      0: LoadBalancer.SSLOptions.OpenSSL_Options.APIVersion := oslAPI_1_0;
      1: LoadBalancer.SSLOptions.OpenSSL_Options.APIVersion := oslAPI_1_1;
      2: LoadBalancer.SSLOptions.OpenSSL_Options.APIVersion := oslAPI_3_0;
    end;
    case cboTLSVersion.ItemIndex of
      0: LoadBalancer.SSLOptions.Version := tlsUndefined;
      1: LoadBalancer.SSLOptions.Version := tls1_0;
      2: LoadBalancer.SSLOptions.Version := tls1_1;
      3: LoadBalancer.SSLOptions.Version := tls1_2;
      4: LoadBalancer.SSLOptions.Version := tls1_3;
    end;
  end;
  LoadBalancer.SSL := chkSSL.Checked;

  Client1.TLSOptions.OpenSSL_Options.APIVersion := LoadBalancer.SSLOptions.OpenSSL_Options.APIVersion;
  Client1.LoadBalancer.TLS := LoadBalancer.SSL;
  Client2.TLSOptions.OpenSSL_Options.APIVersion := LoadBalancer.SSLOptions.OpenSSL_Options.APIVersion;
  Client2.LoadBalancer.TLS := LoadBalancer.SSL;
  Client3.TLSOptions.OpenSSL_Options.APIVersion := LoadBalancer.SSLOptions.OpenSSL_Options.APIVersion;
  Client3.LoadBalancer.TLS := LoadBalancer.SSL;
  Client4.TLSOptions.OpenSSL_Options.APIVersion := LoadBalancer.SSLOptions.OpenSSL_Options.APIVersion;
  Client4.LoadBalancer.TLS := LoadBalancer.SSL;
  Client5.TLSOptions.OpenSSL_Options.APIVersion := LoadBalancer.SSLOptions.OpenSSL_Options.APIVersion;
  Client5.LoadBalancer.TLS := LoadBalancer.SSL;

  LoadBalancer.Active := True;

  Server1.Active := True;
  Server2.Active := True;
  Server3.Active := True;
end;

procedure TfrmLoadBalancer.btnStopServersClick(Sender: TObject);
begin
  LoadBalancer.Active := False;

  Server1.Active := False;
  Server2.Active := False;
  Server3.Active := False;
end;

procedure TfrmLoadBalancer.LoadBalancerClientConnect(ServerConnection:
    TsgcWSConnection; ClientConnection: TsgcWSLoadBalancerClientConnection);
begin
  DoThreadLog('LB Client Connect: ' + ClientConnection.Guid);
end;

procedure TfrmLoadBalancer.LoadBalancerClientDisconnect(ServerConnection:
    TsgcWSConnection; ClientConnection: TsgcWSLoadBalancerClientConnection);
begin
  DoThreadLog('LB Client Disconnect: ' + ClientConnection.Guid);
end;

procedure TfrmLoadBalancer.LoadBalancerServerConnect(Connection:
    TsgcWSConnection);
begin
  DoThreadLog('LB Server Connect: ' + Connection.Guid);
end;

procedure TfrmLoadBalancer.LoadBalancerServerDisconnect(Connection:
    TsgcWSConnection; Code: Integer);
begin
  DoThreadLog('LB Server Disconnect: ' + Connection.Guid);
end;

procedure TfrmLoadBalancer.LoadBalancerServerReady(Server:
    TsgcWSLBServerConnection);
begin
  DoThreadLog('LB Server Ready: ' + Server.Data.Guid);
end;

```

