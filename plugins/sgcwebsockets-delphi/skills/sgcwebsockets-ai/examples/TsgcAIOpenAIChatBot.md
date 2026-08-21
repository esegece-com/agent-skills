# TsgcAIOpenAIChatBot - Example

Extracted from `fOpenAIChatBot.pas` in the **15.AI/02.Applications/01.ChatBot** demo: the interface `uses` clause, the `TsgcAIOpenAIChatBot` instance declarations and the routines that use them.

API reference: [TsgcAIOpenAIChatBot](../reference/api/TsgcAIOpenAIChatBot.md)
Source demo: `15.AI/02.Applications/01.ChatBot` (file `fOpenAIChatBot.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, StdCtrls, ExtCtrls, ComCtrls,
  ImgList, Menus, ImageList, UITypes,
  // sgc
  sgcAI, fOpenAIChatBot_Controls, sgcBase_Classes, sgcAI_OpenAI,
  sgcAI_OpenAI_Audio, sgcAI_OpenAI_Audio_ChatBot, sgcAI_AudioRecorder,
  sgcAI_AudioRecorder_MCI, sgcAI_TextToSpeech, sgcAI_TextToSpeech_System,
  sgcAI_TextToSpeech_Google, sgcAI_AudioPlayer, sgcAI_AudioPlayer_MCI,
  sgcAI_TextToSpeech_Amazon;

    ChatBot: TsgcAIOpenAIChatBot;

procedure TFRMOpenAIChatBot.ChatBotAudioStart(Sender: TObject);
begin
  FListening := True;
  DoUpdateControlState(True);
  DoLog('#audio start');
  sgcTrayIcon.IconIndex := Ord(iconPlay);
end;

procedure TFRMOpenAIChatBot.ChatBotAudioStop(Sender: TObject);
begin
  FListening := False;
  DoUpdateControlState(False);
  sgcTrayIcon.IconIndex := Ord(iconStop);
  DoLog('#audio stop');
end;

procedure TFRMOpenAIChatBot.ChatBotChatCompletion(Sender: TObject; const Role,
    Content: string);
begin
  DoLog('[' + Role + '] ' + Content);
end;

procedure TFRMOpenAIChatBot.ChatBotTranscription(Sender: TObject; var Text:
    string; var Accept: Boolean);
begin
  Accept := (Text <> '');
  DoLog('[user] ' + Text);

  if ContainsText(Text, 'inglÃ©s') or ContainsText(Text, 'ingles') or ContainsText(Text, 'english') then
  begin
    DoQuickConfiguration(0);
    Accept := False;
  end
  else if ContainsText(Text, 'italian') or ContainsText(Text, 'italiano') then
  begin
    DoQuickConfiguration(3);
    Accept := False;
  end
  else if ContainsText(Text, 'spanish') or ContainsText(Text, 'espaÃ±ol') then
  begin
    DoQuickConfiguration(4);
    Accept := False;
  end
  else if ContainsText(Text, 'stop') then
  begin
    Accept := False;
  end
  else if ContainsText(Text, 'exit') then
  begin
    DoApplicationExit;
    Accept := False;
  end;
end;

procedure TFRMOpenAIChatBot.DoQuickConfiguration(aItemIndex: Integer = -1);
begin
  if aItemIndex > -1 then
    cboQuickConfiguration.ItemIndex := aItemIndex;

  case cboQuickConfiguration.ItemIndex of
    0: // english
      begin
        cboSpeechToTextLanguage.ItemIndex := 38;
        cboTextToSpeechGoogleVoices.ItemIndex := 90;
        cboTextToSpeechAmazonVoices.ItemIndex := 23;
        ChatBot.ChatAsSystem('Now you are my assistant and your name is Joanna.', True)
      end;
    1: // german
      begin
        cboSpeechToTextLanguage.ItemIndex := 51;
        cboTextToSpeechGoogleVoices.ItemIndex := 163;
        cboTextToSpeechAmazonVoices.ItemIndex := 43;
        ChatBot.ChatAsSystem('Jetzt bist du meine Assistentin und dein Name ist Vicki.', True)
      end;
    2: // french
      begin
        cboSpeechToTextLanguage.ItemIndex := 45;
        cboTextToSpeechGoogleVoices.ItemIndex := 147;
        cboTextToSpeechAmazonVoices.ItemIndex := 37;
        ChatBot.ChatAsSystem('Maintenant tu es mon assistant et ton nom est Mathieu..', True)
      end;
    3: // italian
      begin
        cboSpeechToTextLanguage.ItemIndex := 70;
        cboTextToSpeechGoogleVoices.ItemIndex := 215;
        cboTextToSpeechAmazonVoices.ItemIndex := 52;
        ChatBot.ChatAsSystem('Ora sei la mia assistente e ti chiami Bianca.', True)
      end;
    4: // spanish
      begin
        cboSpeechToTextLanguage.ItemIndex := 132;
        cboTextToSpeechGoogleVoices.ItemIndex := 348;
        cboTextToSpeechAmazonVoices.ItemIndex := 79;
        ChatBot.ChatAsSystem('Ahora eres mi asistente y tu nombre es Sergio.', True)
      end;
    5: // dutch
      begin
        cboSpeechToTextLanguage.ItemIndex := 36;
        cboTextToSpeechGoogleVoices.ItemIndex := 39;
        cboTextToSpeechAmazonVoices.ItemIndex := 7;
        ChatBot.ChatAsSystem('Nu ben je mijn assistent en je naam is Laura.', True)
      end;
    6: // polish
      begin
        cboSpeechToTextLanguage.ItemIndex := 112;
        cboTextToSpeechGoogleVoices.ItemIndex := 302;
        cboTextToSpeechAmazonVoices.ItemIndex := 66;
        ChatBot.ChatAsSystem('Teraz jesteÅ› mojÄ… asystentkÄ… i masz na imiÄ™ Ola.', True)
      end;
  end;
end;

procedure TFRMOpenAIChatBot.DoStart;
begin
  // openai
  ChatBot.OpenAIOptions.ApiKey := txtAPIKey.Text;
  // speech to text
  ChatBot.ChatBotOptions.Transcription.Language := GetTranscriptionLanguage;
  ChatBot.ChatBotOptions.Transcription.Model := txtSpeechToTextModel.Text;
  AudioRecorderMCI.RecorderOptions.Filename :=
    txtSpeechToTextFilename.Text;
  AudioRecorderMCI.RecorderOptions.Mode := TsgcAudioRecorderMode(cboSpeechToTextCaptureAudio.ItemIndex);
  // text to speech
  case cboTextToSpeechProviders.ItemIndex of
    0:
      ChatBot.TextToSpeech := TextToSpeechSystem;
    1:
      begin
        if txtTextToSpeechGoogleSettings.Text <> '' then
          TextToSpeechGoogle.GoogleOptions.Settings.LoadFromFile(txtTextToSpeechGoogleSettings.Text);
        TextToSpeechGoogle.GoogleOptions.VoiceId := GetGoogleVoiceId;
        TextToSpeechGoogle.GoogleOptions.Gender := GetGoogleGender;
        TextToSpeechGoogle.GoogleOptions.Language := GetGoogleLanguage;
        ChatBot.TextToSpeech := TextToSpeechGoogle;
      end;
    2:
      begin
        TextToSpeechAmazon.AmazonOptions.AWSOptions.AccessKey :=
          txtTextToSpeechAmazonAccessKey.Text;
        TextToSpeechAmazon.AmazonOptions.AWSOptions.SecretKey :=
          txtTextToSpeechAmazonSecretKey.Text;
        TextToSpeechAmazon.AmazonOptions.AWSOptions.Region :=
          txtTextToSpeechAmazonRegion.Text;
        TextToSpeechAmazon.AmazonOptions.VoiceId := GetAmazonVoiceId;
        TextToSpeechAmazon.AmazonOptions.Engine := GetAmazonEngine;
        ChatBot.TextToSpeech := TextToSpeechAmazon;
      end;
  end;
  ChatBot.AudioRecorder := AudioRecorderMCI;
  ChatBot.Start;
end;

procedure TFRMOpenAIChatBot.DoStop;
begin
  ChatBot.Stop;
end;

```

