# TsgcAIVoiceTranslator - Example

Extracted from `fVoiceTranslator.pas` in the **15.AI/02.Applications/10.VoiceTranslator** demo: the interface `uses` clause, the `TsgcAIVoiceTranslator` instance declarations and the routines that use them.

API reference: [TsgcAIVoiceTranslator](../reference/api/TsgcAIVoiceTranslator.md)
Source demo: `15.AI/02.Applications/10.VoiceTranslator` (file `fVoiceTranslator.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, StdCtrls, ExtCtrls,
  // sgc
  sgcAI_VoiceTranslator;

    FTranslator: TsgcAIVoiceTranslator;

procedure TfrmVoiceTranslator.FormCreate(Sender: TObject);
begin
  edApiKey.Text := GetEnvironmentVariable('OPENAI_API_KEY');
  cbLanguage.ItemIndex := 1;
  FTranslator := TsgcAIVoiceTranslator.Create(nil);
  // ... the microphone is streamed to OpenAI and the translated audio is
  // ... played on the default output device
  FTranslator.AudioCapture := True;
  FTranslator.AudioPlayback := True;
  // ... events are queued and raised in the main thread (NotifyEvents), so
  // ... the handlers update the form directly
  FTranslator.OnSessionCreated := OnSessionCreatedEvent;
  FTranslator.OnInputTranscript := OnInputTranscriptEvent;
  FTranslator.OnOutputTranscript := OnOutputTranscriptEvent;
  FTranslator.OnSessionClosed := OnSessionClosedEvent;
  FTranslator.OnError := OnErrorEvent;
  DoUpdateButtons;
end;

procedure TfrmVoiceTranslator.FormDestroy(Sender: TObject);
begin
  if Assigned(FTranslator) then
  begin
    FTranslator.Stop;
    FreeAndNil(FTranslator);
  end;
end;

procedure TfrmVoiceTranslator.DoUpdateButtons;
begin
  btnStart.Enabled := not FTranslator.Active;
  btnStop.Enabled := FTranslator.Active;
  edApiKey.Enabled := not FTranslator.Active;
end;

procedure TfrmVoiceTranslator.btnStartClick(Sender: TObject);
begin
  if Trim(edApiKey.Text) = '' then
  begin
    ShowMessage('Enter your OpenAI API key.');
    Exit;
  end;
  FTranslator.ApiKey := Trim(edApiKey.Text);
  FTranslator.Language := DoGetLanguage;
  memoSource.Clear;
  memoTranslation.Clear;
  DoSetStatus('Connecting...');
  Screen.Cursor := crHourGlass;
  try
    try
      FTranslator.Start;
    except
      on E: Exception do
        DoSetStatus('Error: ' + E.Message);
    end;
  finally
    Screen.Cursor := crDefault;
  end;
  DoUpdateButtons;
end;

procedure TfrmVoiceTranslator.btnStopClick(Sender: TObject);
begin
  DoSetStatus('Closing...');
  // ... Stop flushes the pending audio with session.close and waits for
  // ... session.closed before it closes the socket
  FTranslator.Stop;
  DoSetStatus('Stopped');
  DoUpdateButtons;
end;

procedure TfrmVoiceTranslator.cbLanguageChange(Sender: TObject);
begin
  // ... the target language can be changed while the session runs
  FTranslator.SetLanguage(DoGetLanguage);
end;

```

