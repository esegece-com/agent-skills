# TsgcWSAPIClient_MCP - Example

Extracted from `uMCPClient.pas` in the **15.AI/03.MCP/02.MCP_Client** demo: the interface `uses` clause, the `TsgcWSAPIClient_MCP` instance declarations and the routines that use them.

API reference: [TsgcWSAPIClient_MCP](../reference/api/TsgcWSAPIClient_MCP.md)
Source demo: `15.AI/03.MCP/02.MCP_Client` (file `uMCPClient.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, StdCtrls, ExtCtrls,
  sgcBase_Classes, sgcAI_MCP_Classes, sgcAI_MCP_Client, sgcAI,
  sgcAI_MCP_Types,
  sgcSocket_Classes, sgcTCP_Classes, sgcWebSocket_Classes;

    MCP: TsgcWSAPIClient_MCP;

procedure TFRMMCPClient.btnInitializeClick(Sender: TObject);
begin
  if rgTransport.ItemIndex = 1 then
  begin
    MCP.MCPOptions.Transport := aimcptrStdio;
    MCP.MCPOptions.StdioOptions.Command := txtStdioCommand.Text;
    MCP.MCPOptions.StdioOptions.Arguments := '';
  end
  else
  begin
    MCP.MCPOptions.Transport := aimcptrHttp;
    MCP.MCPOptions.HttpOptions.URL := txtURL.Text;
  end;

  MCP.MCPOptions.ClientInfo.Name := txtClientInfoName.Text;
  MCP.MCPOptions.ClientInfo.Title := txtClientInfoTitle.Text;
  MCP.MCPOptions.ClientInfo.Version := txtClientInfoVersion.Text;

  MCP.MCPOptions.AuthenticationOptions.CustomHeader.Enabled :=
    chkAuthCustomHeader.Checked;
  MCP.MCPOptions.AuthenticationOptions.CustomHeader.Header :=
    txtCustomHeader.Text;
  MCP.MCPOptions.AuthenticationOptions.CustomHeader.Value :=
    txtCustomHeaderValue.Text;
  MCP.MCPOptions.AuthenticationOptions.ApiKey.Enabled := chkAuthApiKey.Checked;
  MCP.MCPOptions.AuthenticationOptions.ApiKey.Value := txtApiKeyValue.Text;

  MCP.Initialize;
end;

procedure TFRMMCPClient.btnListPromptsClick(Sender: TObject);
begin
  MCP.ListPrompts;
end;

procedure TFRMMCPClient.btnListResourcesClick(Sender: TObject);
begin
  MCP.ListResources;
end;

procedure TFRMMCPClient.btnListToolsClick(Sender: TObject);
begin
  MCP.ListTools;
end;

procedure TFRMMCPClient.btnRequestResourceClick(Sender: TObject);
begin
  MCP.RequestResource('file:///project/src/main.rs');
end;

procedure TFRMMCPClient.btnRequestToolClick(Sender: TObject);
var
  oJSON: TsgcJSON;
begin
  oJSON := TsgcJSON.Create(nil);
  Try
    oJSON.AddPair('city', 'Barcelona');
    MCP.RequestTool('GetTemperature', oJSON)
  Finally
    oJSON.Free;
  End;
end;

procedure TFRMMCPClient.Button2Click(Sender: TObject);
var
  oJSON: TsgcJSON;
begin
  oJSON := TsgcJSON.Create(nil);
  Try
    oJSON.AddPair('code', 'ShowMessage(''Hello World'')');
    MCP.RequestPrompt('CodeReview', oJSON);
  Finally
    oJSON.Free;
  End;
end;

procedure TFRMMCPClient.MCPMCPInitialize(Sender: TObject;
  const aRequest: TsgcAI_MCP_Request_Initialize;
  const aResponse: TsgcAI_MCP_Response_Initialize; var Accept: Boolean);
begin
  Accept := True;
  DoLog('#initialized');
end;

procedure TFRMMCPClient.MCPMCPListPrompts(Sender: TObject;
  const aRequest: TsgcAI_MCP_Request_PromptsList;
  const aResponse: TsgcAI_MCP_Response_PromptsList);
begin
  DoLog(aResponse.Raw);
end;

procedure TFRMMCPClient.MCPMCPListResources(Sender: TObject;
  const aRequest: TsgcAI_MCP_Request_ResourcesList;
  const aResponse: TsgcAI_MCP_Response_ResourcesList);
begin
  DoLog(aResponse.Raw);
end;

procedure TFRMMCPClient.MCPMCPListTools(Sender: TObject;
  const aRequest: TsgcAI_MCP_Request_ToolsList;
  const aResponse: TsgcAI_MCP_Response_ToolsList);
begin
  DoLog(aResponse.Raw);
end;

procedure TFRMMCPClient.MCPMCPResponsePrompt(Sender: TObject;
  const aRequest: TsgcAI_MCP_Request_PromptsGet;
  const aResponse: TsgcAI_MCP_Response_PromptsGet);
begin
  DoLog(aResponse.Raw);
end;

procedure TFRMMCPClient.MCPMCPResponseResource(Sender: TObject;
  const aRequest: TsgcAI_MCP_Request_ResourcesRead;
  const aResponse: TsgcAI_MCP_Response_ResourcesRead);
begin
  DoLog(aResponse.Raw);
end;

procedure TFRMMCPClient.MCPMCPResponseTool(Sender: TObject;
  const aRequest: TsgcAI_MCP_Request_ToolsCall;
  const aResponse: TsgcAI_MCP_Response_ToolsCall);
begin
  DoLog(aResponse.Raw);
end;

procedure TFRMMCPClient.MCPMCPStreamMessage(Sender: TObject;
  const aMessage: string; var Cancel: Boolean);
begin
  DoLog(aMessage);
end;

```

