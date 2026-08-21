# TsgcWSAPI_OpenAI - Example

Extracted from `fOpenAI_RealTime.pas` in the **15.AI/01.QuickStart/06.RealTime** demo: the interface `uses` clause, the `TsgcWSAPI_OpenAI` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_OpenAI](../reference/api/TsgcWSAPI_OpenAI.md)
Source demo: `15.AI/01.QuickStart/06.RealTime` (file `fOpenAI_RealTime.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, ExtCtrls, ComCtrls, StdCtrls,
  // sgc
  sgcBase_Classes, sgcSocket_Classes,
  sgcTCP_Classes, sgcWebSocket_Classes, sgcWebSocket_API_OpenAI,
  sgcWebSocket_APIs, sgcWebSocket_Classes_Indy, sgcWebSocket_Client,
  sgcWebSocket, sgcAI_AudioRecorder, sgcAI_AudioRecorder_Wave, sgcAI;

    WSOpenAI: TsgcWSAPI_OpenAI;

procedure TfrmOpenAI_RealTime.btnTranscriptionStartClick(Sender: TObject);
begin
  WSOpenAI.OpenAIOptions.Method := sgcoaimTranscription;
  WSOpenAI.Client := WSClient;
  WSClient.Active := True;
end;

procedure TfrmOpenAI_RealTime.cboProviderChange(Sender: TObject);
var
  i: integer;
begin
  for i := 0 to pageProvider.PageCount - 1 do
    pageProvider.Pages[i].TabVisible := false;

  case cboProvider.ItemIndex of
    1:
      begin
        pageProvider.ActivePage := tabAzure;
        WSOpenAI.OpenAIOptions.Provider := sgcoaipAzure;
        tabAzure.TabVisible := True;
      end
  else
    begin
      pageProvider.ActivePage := tabOpenAI;
      WSOpenAI.OpenAIOptions.Provider := sgcoaipOpenAI;
      tabOpenAI.TabVisible := True;
    end;
  end;
end;

procedure TfrmOpenAI_RealTime.DoLoadSettings;
var
  oINI: TINIFile;
begin
  oINI := TINIFile.Create(ChangeFileExt(Application.ExeName, '.ini'));
  Try
    txtApiKey.Text := oINI.ReadString('OpenAI_RealTime', 'API_KEY', '');
    txtOrganization.Text := oINI.ReadString('OpenAI_RealTime',
      'ORGANIZATION', '');
    cboProvider.ItemIndex := oINI.ReadInteger('OpenAI_RealTime', 'PROVIDER', 0);
    cboProviderChange(cboProvider);

    txtAzureResourceName.Text := oINI.ReadString('AZURE', 'RESOURCE_NAME',
      WSOpenAI.OpenAIOptions.AzureOptions.ResourceName);
    txtAzureDeploymentId.Text := oINI.ReadString('AZURE', 'DEPLOYMENT_ID',
      WSOpenAI.OpenAIOptions.AzureOptions.DeploymentId);
    txtAzureAPIVersion.Text := oINI.ReadString('AZURE', 'API_VERSION',
      WSOpenAI.OpenAIOptions.AzureOptions.APIVersion);
  Finally
    oINI.Free;
  End;
end;

procedure TfrmOpenAI_RealTime.txtApiKeyChange(Sender: TObject);
begin
  WSOpenAI.OpenAIOptions.ApiKey := txtApiKey.Text;
end;

procedure TfrmOpenAI_RealTime.txtAzureAPIVersionChange(Sender: TObject);
begin
  WSOpenAI.OpenAIOptions.AzureOptions.APIVersion := txtAzureAPIVersion.Text;
end;

procedure TfrmOpenAI_RealTime.txtAzureDeploymentIdChange(Sender: TObject);
begin
  WSOpenAI.OpenAIOptions.AzureOptions.DeploymentId := txtAzureDeploymentId.Text;
end;

procedure TfrmOpenAI_RealTime.txtAzureResourceNameChange(Sender: TObject);
begin
  WSOpenAI.OpenAIOptions.AzureOptions.ResourceName := txtAzureResourceName.Text;
end;

procedure TfrmOpenAI_RealTime.WSOpenAIConnect(Connection: TsgcWSConnection);
begin
  DoLog('#connected');
end;

procedure TfrmOpenAI_RealTime.WSOpenAIDisconnect(Connection: TsgcWSConnection;
    Code: Integer);
begin
  DoLog('#disconnected');
end;

procedure TfrmOpenAI_RealTime.WSOpenAIException(Connection: TsgcWSConnection;
    E: Exception);
begin
  DoLog('#exception: ' + E.Message);
end;

procedure TfrmOpenAI_RealTime.WSOpenAIOpenAIAudioTranscriptionCompleted(Sender:
    TObject; const aItem: TsgcWSOpenAIConversation_Item_Completed);
begin
  DoLog('#transcription_completed: ' + aItem.Transcript);
end;

procedure TfrmOpenAI_RealTime.WSOpenAIOpenAIAudioTranscriptionDelta(Sender:
    TObject; const aItem: TsgcWSOpenAIConversation_Item_Delta);
begin
  DoLog('#transcription_delta: ' + aItem.Delta);
end;

procedure TfrmOpenAI_RealTime.WSOpenAIOpenAIError(Sender: TObject; const
    aError: string);
begin
  DoLog('#openai_error: ' + aError);
end;

```

