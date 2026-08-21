# TsgcWSAPIServer_MCP - Example

Extracted from `FMCP_Server.pas` in the **15.AI/03.MCP/01.MCP_Server** demo: the interface `uses` clause, the `TsgcWSAPIServer_MCP` instance declarations and the routines that use them.

API reference: [TsgcWSAPIServer_MCP](../reference/api/TsgcWSAPIServer_MCP.md)
Source demo: `15.AI/03.MCP/01.MCP_Server` (file `FMCP_Server.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, StrUtils, Math,
  // sgc
  sgcBase_Classes, sgcWebSocket_Types, sgcHTTP_Classes, sgcHTTP_Server,
  sgcAI_MCP_Classes, sgcAI_MCP_Types, sgcAI,
  uMCPServerLogic, sgcAI_MCP_Server;

    MCPServer: TsgcWSAPIServer_MCP;

procedure TFRMMCPServer.DoConfigureMCP;
begin
  FLogic.RegisterMCP(MCPServer.Tools, MCPServer.Prompts, MCPServer.Resources);
end;

procedure TFRMMCPServer.DoConfigureStdio;
begin
  if not Assigned(FStdioServer) then
    FStdioServer := TsgcAI_MCP_Server_Stdio.Create(nil);
  FStdioServer.ServerInfo.Name := 'sgcWebSockets MCP Server';
  FStdioServer.ServerInfo.Version := '1.0';
  FLogic.RegisterMCP(FStdioServer.MCPServer.Tools,
    FStdioServer.MCPServer.Prompts, FStdioServer.MCPServer.Resources);
  FStdioServer.MCPServer.OnMCPRequestTool := FLogic.OnRequestTool;
  FStdioServer.MCPServer.OnMCPRequestPrompt := FLogic.OnRequestPrompt;
  FStdioServer.MCPServer.OnMCPRequestResource := FLogic.OnRequestResource;
  DoLog('#stdio MCP server running (reads stdin / writes stdout)');
  if not Assigned(FStdioThread) then
    FStdioThread := TsgcMCPStdioThread.Create(FStdioServer);
end;

procedure TFRMMCPServer.DoConfigureServer;
begin
  // ... MCP options
  MCPServer.EndpointOptions.Endpoint := txtMCPEndpoint.Text;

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

procedure TFRMMCPServer.MCPServerMCPHTTPRequest(Sender: TObject;
  const aRequest: TsgcHTTPRequest; const aResponse: TsgcHTTPResponse;
  var Handled: Boolean);
begin
  DoLog('#http_request: ' + aRequest.Content);
end;

procedure TFRMMCPServer.MCPServerMCPHTTPResponse(Sender: TObject;
  const aRequest: TsgcHTTPRequest; const aResponse: TsgcHTTPResponse);
begin
  DoLog('#http_response: ' + aResponse.Content);
end;

procedure TFRMMCPServer.MCPServerMCPRequestPrompt(Sender: TObject;
  const aSession: TsgcAI_MCP_Session;
  const aRequest: TsgcAI_MCP_Request_PromptsGet;
  const aResponse: TsgcAI_MCP_Response_PromptsGet);
begin
  FLogic.OnRequestPrompt(Sender, aSession, aRequest, aResponse);
end;

procedure TFRMMCPServer.MCPServerMCPRequestResource(Sender: TObject;
  const aSession: TsgcAI_MCP_Session;
  const aRequest: TsgcAI_MCP_Request_ResourcesRead;
  const aResponse: TsgcAI_MCP_Response_ResourcesRead);
begin
  FLogic.OnRequestResource(Sender, aSession, aRequest, aResponse);
end;

procedure TFRMMCPServer.MCPServerMCPRequestTool(Sender: TObject;
  const aSession: TsgcAI_MCP_Session;
  const aRequest: TsgcAI_MCP_Request_ToolsCall;
  const aResponse: TsgcAI_MCP_Response_ToolsCall);
begin
  FLogic.OnRequestTool(Sender, aSession, aRequest, aResponse);
end;

procedure TFRMMCPServer.MCPServerMCPSessionEnd(Sender: TObject;
  const aSession: TsgcAI_MCP_Session);
begin
  DoLog('#session_end: ' + aSession.Id);
end;

procedure TFRMMCPServer.MCPServerMCPSessionNew(Sender: TObject;
  const aSession: TsgcAI_MCP_Session);
begin
  DoLog('#session_new: ' + aSession.Id);
end;

```

