# TsgcHTTPServer - Example

Extracted from `FMCP_Server.pas` in the **15.AI/03.MCP/01.MCP_Server** demo: the interface `uses` clause, the `TsgcHTTPServer` instance declarations and the routines that use them.

API reference: [TsgcHTTPServer](../reference/api/TsgcHTTPServer.md)
Source demo: `15.AI/03.MCP/01.MCP_Server` (file `FMCP_Server.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, StrUtils, Math, SyncObjs,
  // sgc
  sgcBase_Classes, sgcWebSocket_Types, sgcHTTP_Classes, sgcHTTP_Server,
  sgcAI_MCP_Classes, sgcAI_MCP_Types, sgcAI,
  uMCPServerLogic, sgcAI_MCP_Server;

    Server: TsgcHTTPServer;

procedure TFRMMCPServer.btnStopClick(Sender: TObject);
begin
  Server.Active := False;
  if Assigned(FStdioThread) then
  begin
    FStdioThread.Terminate;
    FStdioThread := nil;
  end;
end;

procedure TFRMMCPServer.DoConfigureServer;
begin
  // ... MCP options
  MCPServer.EndpointOptions.Endpoint := txtMCPEndpoint.Text;
  DoConfigureMCPOptions(MCPServer.MCPOptions);

  // ... MCP Authentication
  MCPServer.MCPOptions.AuthenticationOptions.CustomHeader.Enabled :=
    chkAuthCustomHeader.Checked;
  MCPServer.MCPOptions.AuthenticationOptions.CustomHeader.Header :=
    txtCustomHeader.Text;
  MCPServer.MCPOptions.AuthenticationOptions.CustomHeader.Value :=
    txtCustomHeaderValue.Text;
  MCPServer.MCPOptions.AuthenticationOptions.ApiKey.Enabled :=
    chkAuthApiKey.Checked;
  MCPServer.MCPOptions.AuthenticationOptions.ApiKey.Value :=
    txtApiKeyValue.Text;

  // ... bindings
  Server.Port := StrToInt(txtDefaultPort.Text);
  Server.SSLOptions.Port := StrToInt(txtDefaultPort.Text);
  Server.SSLOptions.OpenSSL_Options.APIVersion := oslAPI_3_0;
  Server.SSLOptions.Version := tls1_3;
  Server.SSL := True;
  Server.Bindings.Clear;
  With Server.Bindings.Add do
  begin
    Port := StrToInt(txtDefaultPort.Text);
    IP := txtHost.Text;
  end;

  // ... active
  Server.Active := True;
end;

procedure TFRMMCPServer.serverShutdown(Sender: TObject);
begin
  DoLog('#Server Stopped: ' + txtHost.Text + ':' + txtDefaultPort.Text);
end;

procedure TFRMMCPServer.serverStartup(Sender: TObject);
begin
  DoLog('#Server Started: ' + txtHost.Text + ':' + txtDefaultPort.Text);
end;

```

