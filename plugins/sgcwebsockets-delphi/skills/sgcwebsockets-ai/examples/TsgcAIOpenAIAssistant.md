# TsgcAIOpenAIAssistant - Example

Extracted from `fOpenAIAssistant.pas` in the **15.AI/02.Applications/05.Assistant** demo: the interface `uses` clause, the `TsgcAIOpenAIAssistant` instance declarations and the routines that use them.

API reference: [TsgcAIOpenAIAssistant](../reference/api/TsgcAIOpenAIAssistant.md)
Source demo: `15.AI/02.Applications/05.Assistant` (file `fOpenAIAssistant.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, StdCtrls, ExtCtrls, ComCtrls,
  ImgList, Menus, ImageList, UITypes,
  // sgc
  sgcAI, sgcAI_OpenAI, sgcAI_OpenAI_Audio, sgcHTTP_API_OpenAI,
  sgcAI_OpenAI_Audio_Assistant, sgcBase_Classes;

    Assistant: TsgcAIOpenAIAssistant;

procedure TFRMOpenAIAssistant.AssistantFunctionCall(Sender: TObject;
  const aRequest: TsgcOpenAIClass_ToolCall;
  const aResponse: TsgcHTTPOpenAI_ToolCall_Response);
begin
  if aRequest._Function._Name = 'get_current_temperature' then
    aResponse.Output := '{"temperature": "' +
      InputBox('Get Current Temperature', 'Introduce the current temperature',
      '30') + '", "units": "Celsius"}'
  else if aRequest._Function._Name = 'get_rain_probability' then
    aResponse.Output := '{"probability": "' + InputBox('Get Rain Probability',
      'Introduce the Rain Probability', '10') + '"}';
end;

procedure TFRMOpenAIAssistant.AssistantStreamDone(Sender: TObject);
begin
  sgcFree(FStreamMessage);
  sgcFree(FStreamRun);
end;

procedure TFRMOpenAIAssistant.AssistantStreamError(Sender: TObject;
  const aError: string);
begin
  DoLog('#error: ' + aError);
end;

procedure TFRMOpenAIAssistant.AssistantStreamMessage(Sender: TObject;
  const aEvent: string; const aMessage: TsgcOpenAIClass_Message;
  const aRaw: string);
begin
  if aEvent = 'thread.message.created' then
    DoLog('[assistant]: ');
end;

procedure TFRMOpenAIAssistant.AssistantStreamMessageDelta(Sender: TObject;
  const aMessageDelta: TsgcOpenAIClass_MessageDelta; const aRaw: string);
var
  i: Integer;
  vText: string;
  vType: string;
begin
  for i := Low(aMessageDelta.Content) to High(aMessageDelta.Content) do
  begin
    vType := aMessageDelta.Content[i]._Type;
    if vType = 'text' then
    begin
      vText := TsgcOpenAIClass_MessageDeltaContent_Text
        (aMessageDelta.Content[i]).Value;
      memoLog.Lines.Text := memoLog.Lines.Text + vText;
      memoLog.Update;
    end;
  end;
end;

procedure TFRMOpenAIAssistant.btnVectorStoreUploadFileClick(Sender: TObject);
var
  oDialog: TOpenDialog;
begin
  if FAssistantId = '' then
    raise Exception.Create('Create First an Assistant!!!');

  oDialog := TOpenDialog.Create(nil);
  Try
    if oDialog.Execute then
    begin
      Screen.Cursor := crHourGlass;
      Try
        Assistant.UploadVectorStoreFile(txtVectorStore.Text, oDialog.FileName);
        DoUpdateVectorStoreFiles();
        FThread := Assistant.CreateThread;
      Finally
        Screen.Cursor := crDefault;
      End;
    end;
  Finally
    oDialog.Free;
  End;
end;

procedure TFRMOpenAIAssistant.cboAssistantChange(Sender: TObject);
var
  i: Integer;
begin
  FLoadAssistant := False;
  // loaded from existing assistants
  if LeftStr(cboAssistant.Text, 5) = 'asst_' then
  begin
    chkAssistantCodeInterpreter.Checked := False;
    chkAssistantFileSearch.Checked := False;

    FAssistant := Assistant.GetAssistant(cboAssistant.Text);
    if Assigned(FAssistant) then
    begin
      FThread := Assistant.CreateThread;

      FAssistantId := FAssistant.Id;
      txtAssistantName.Text := FAssistant.Name;
      memoAssistantInstructions.Lines.Text := FAssistant.Instructions;
      for i := Low(FAssistant.Tools) to High(FAssistant.Tools) do
      begin
        if FAssistant.Tools[i]._Type = 'code_interpreter' then
          chkAssistantCodeInterpreter.Checked := True;
        if FAssistant.Tools[i]._Type = 'file_search' then
          chkAssistantFileSearch.Checked := True;
        if FAssistant.Tools[i]._Type = 'function' then
          chkAssistantFunctionCalling.Checked := True;
      end;
      memoMessage.Lines.Text := '';
      FLoadAssistant := True;
    end;
  end
  else
  // assistant using the demo sample
  begin
    case cboAssistant.ItemIndex of
      0:
        begin
          txtAssistantName.Text := 'Delphi Math Tutor';
          memoAssistantInstructions.Lines.Text :=
            'You are a personal math tutor. ' +
            'Answer questions briefly, in a sentence or less. When asked a question, use Delphi'
            + 'code to answer the question.';
          chkAssistantFileSearch.Checked := False;
          chkAssistantCodeInterpreter.Checked := True;
          chkAssistantFunctionCalling.Checked := False;
          memoMessage.Lines.Text :=
            'I need to solve the equation `3x + 11 = 14`. Can you help me?';
          memoAssistantFunctionCalling.Lines.Text := '';
        end;
      1:
        begin
          txtAssistantName.Text := 'sgcWebSockets HelpDesk';
          memoAssistantInstructions.Lines.Text :=
            'You are a sgcWebSockets HelpDesk Agent. ' +
            'Answer questions briefly, in a sentence or less. When asked a question, '
            + 'use the manual to answer the question.';
          chkAssistantFileSearch.Checked := True;
          chkAssistantCodeInterpreter.Checked := False;
          chkAssistantFunctionCalling.Checked := False;
          memoMessage.Lines.Text :=
            'Create a Delphi WebSocketClient that connects ' +
            'to eSeGeCe WebSocket server and when the message is received it echoes to the server.';
          memoAssistantFunctionCalling.Lines.Text := '';
        end;
      2:
        begin
          txtAssistantName.Text := 'Delphi Weather Bot';
          memoAssistantInstructions.Lines.Text :=
            'You are a weather bot. Use the provided functions to answer questions.';
          chkAssistantFileSearch.Checked := False;
          chkAssistantCodeInterpreter.Checked := False;
          chkAssistantFunctionCalling.Checked := True;
          memoMessage.Lines.Text :=
            'What is the weather in San Francisco today and the likelihood it will rain?';
          memoAssistantFunctionCalling.Lines.Text :=
            '[{"type":"function","function":{"name":"get_current_temperature","description":"Get the current temperature for a specific '
            + 'location","parameters":{"type":"object","properties":{"location":{"type":"string","description":"The city and state, e.g., San Francisco, CA"},'
            + '"unit":{"type":"string","enum":["Celsius","Fahrenheit"],"description":"The temperature unit to use. Infer this from the user '
            + 'location."}},"required":["location","unit"]}}},{"type":"function","function":{"name":"get_rain_probability","description":"Get the probability of rain for a specific location",'
            + '"parameters":{"type":"object","properties":{"location":{"type":"string","description":"The city and state, e.g., San Francisco, CA"}},"required":["location"]}}}]';
        end;
    end;
  end;
end;

{ ... truncated, see the full demo at 15.AI/02.Applications/05.Assistant/fOpenAIAssistant.pas }
```

