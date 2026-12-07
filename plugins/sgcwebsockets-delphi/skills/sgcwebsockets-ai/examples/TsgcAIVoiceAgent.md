# TsgcAIVoiceAgent - Example

Extracted from `fVoiceAgent.pas` in the **15.AI/02.Applications/09.VoiceAgent** demo: the interface `uses` clause, the `TsgcAIVoiceAgent` instance declarations and the routines that use them.

API reference: [TsgcAIVoiceAgent](../reference/api/TsgcAIVoiceAgent.md)
Source demo: `15.AI/02.Applications/09.VoiceAgent` (file `fVoiceAgent.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, StdCtrls, ExtCtrls, Grids, DBGrids, DB, DBClient,
  // sgc
  sgcAI_VoiceAgent, sgcAI_VoiceAgent_Types;

    FAgent: TsgcAIVoiceAgent;

procedure TfrmVoiceAgent.FormDestroy(Sender: TObject);
begin
  DoSaveSettings;
  if Assigned(FAgent) then
  begin
    FAgent.Stop;
    FreeAndNil(FAgent);
  end;
end;

procedure TfrmVoiceAgent.DoCreateVoiceAgent;
var
  i: Integer;
  oNames, oDescriptions, oParameters: TStringList;
  oTool: TsgcAIVoiceAgentTool;
begin
  if Assigned(FAgent) then
    Exit;
  FAgent := TsgcAIVoiceAgent.Create(nil);
  FAgent.Instructions := CS_INSTRUCTIONS;
  // ... events are queued and raised in the main thread (NotifyEvents), so
  // ... the handlers update the form directly
  FAgent.OnConnect := OnConnectEvent;
  FAgent.OnDisconnect := OnDisconnectEvent;
  FAgent.OnError := OnErrorEvent;
  FAgent.OnSessionCreated := OnSessionCreatedEvent;
  FAgent.OnTurnStarted := OnTurnStartedEvent;
  FAgent.OnTurnEnded := OnTurnEndedEvent;
  FAgent.OnTranscript := OnTranscriptEvent;
  FAgent.OnToolCall := OnToolCallEvent;
  FAgent.OnBargeIn := OnBargeInEvent;

  // ... tools: name, description and JSON schema of the arguments
  oNames := TStringList.Create;
  oDescriptions := TStringList.Create;
  oParameters := TStringList.Create;
  Try
    GetCatalogTools(oNames, oDescriptions, oParameters);
    for i := 0 to oNames.Count - 1 do
    begin
      oTool := FAgent.Tools.Add;
      oTool.Name := oNames[i];
      oTool.Description := oDescriptions[i];
      oTool.Parameters := oParameters[i];
    end;
  Finally
    oParameters.Free;
    oDescriptions.Free;
    oNames.Free;
  End;
end;

procedure TfrmVoiceAgent.DoConfigure;
begin
  DoCreateVoiceAgent;
  FAgent.Provider := TsgcAIVoiceAgentProvider(cbProvider.ItemIndex);
  FAgent.Transport := TsgcAIVoiceAgentTransport(cbTransport.ItemIndex);
  if FAgent.Provider = vapGemini then
  begin
    FAgent.GeminiOptions.ApiKey := edApiKey.Text;
    FAgent.GeminiOptions.Voice := edVoice.Text;
  end
  else
  begin
    FAgent.OpenAIOptions.ApiKey := edApiKey.Text;
    FAgent.OpenAIOptions.Voice := edVoice.Text;
  end;
  FAgent.TurnDetection.Mode := TsgcAIVoiceAgentTurnDetectionMode
    (cbTurnDetection.ItemIndex);
  // ... barge-in: when the user speaks, the agent stops talking at once
  FAgent.BargeIn := chkBargeIn.Checked;
  // ... transcribe the microphone, so the user lines are shown too
  FAgent.Transcription.Enabled := True;
  // ... capture from the default microphone and play to the default speakers
  FAgent.Audio.UseDevice := True;
end;

procedure TfrmVoiceAgent.DoUpdateButtons;
var
  vActive: Boolean;
begin
  vActive := Assigned(FAgent) and FAgent.Active;
  btnStart.Enabled := not vActive;
  btnStop.Enabled := vActive;
  btnSend.Enabled := vActive;
  // ... push-to-talk is only needed when nobody detects the end of the turn
  btnCommit.Enabled := vActive and
    (TsgcAIVoiceAgentTurnDetectionMode(cbTurnDetection.ItemIndex) = vtdManual);
  cbProvider.Enabled := not vActive;
  cbTransport.Enabled := not vActive;
  edApiKey.Enabled := not vActive;
  edVoice.Enabled := not vActive;
  cbTurnDetection.Enabled := not vActive;
  chkBargeIn.Enabled := not vActive;
end;

procedure TfrmVoiceAgent.btnStartClick(Sender: TObject);
begin
  if Trim(edApiKey.Text) = '' then
  begin
    DoLog('Enter the API key of the selected provider');
    Exit;
  end;
  if (cbProvider.ItemIndex = 1) and (cbTransport.ItemIndex = 1) then
  begin
    DoLog('WebRTC is only available with OpenAI, use WebSocket for Gemini');
    Exit;
  end;
  FUserLine := -1;
  FAgentLine := -1;
  DoSetStatus('Connecting...');
  Try
    DoConfigure;
    FAgent.Start;
  Except
    On E: Exception do
    begin
      DoSetStatus('Error');
      DoLog('[error] ' + E.Message);
    end;
  End;
  DoUpdateButtons;
end;

procedure TfrmVoiceAgent.btnStopClick(Sender: TObject);
begin
  if Assigned(FAgent) then
    FAgent.Stop;
  DoSetStatus('Stopped');
  DoUpdateButtons;
end;

procedure TfrmVoiceAgent.btnCommitClick(Sender: TObject);
begin
  // ... manual turn detection: the audio sent since the last commit is the
  // ... user turn; commit it and ask for the answer
  FAgent.CommitAudio;
  if FAgent.Provider = vapOpenAI then
    FAgent.CreateResponse;
  DoSetStatus('Waiting for the agent');
end;

procedure TfrmVoiceAgent.btnSendClick(Sender: TObject);
begin
  if Trim(edText.Text) = '' then
    Exit;
  DoLog('User (text): ' + edText.Text);
  FAgent.SendText(edText.Text);
  edText.Text := '';
end;

```

