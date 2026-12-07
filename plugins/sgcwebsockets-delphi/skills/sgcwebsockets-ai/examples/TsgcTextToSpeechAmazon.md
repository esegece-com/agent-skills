# TsgcTextToSpeechAmazon - Example

Extracted from `fOpenAIChatBot.pas` in the **15.AI/02.Applications/01.ChatBot** demo: the interface `uses` clause, the `TsgcTextToSpeechAmazon` instance declarations and the routines that use them.

API reference: [TsgcTextToSpeechAmazon](../reference/api/TsgcTextToSpeechAmazon.md)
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

    TextToSpeechAmazon: TsgcTextToSpeechAmazon;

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

```

