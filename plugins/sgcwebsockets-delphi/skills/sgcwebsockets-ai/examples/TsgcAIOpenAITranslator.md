# TsgcAIOpenAITranslator - Example

Extracted from `fOpenAITranslator.pas` in the **15.AI/02.Applications/02.Translator** demo: the interface `uses` clause, the `TsgcAIOpenAITranslator` instance declarations and the routines that use them.

API reference: [TsgcAIOpenAITranslator](../reference/api/TsgcAIOpenAITranslator.md)
Source demo: `15.AI/02.Applications/02.Translator` (file `fOpenAITranslator.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, StdCtrls, ExtCtrls, ComCtrls,
  ImgList, Menus, ImageList, UITypes,
  // sgc
  sgcAI, fOpenAITranslator_Controls, sgcAI_OpenAI, sgcAI_OpenAI_Audio,
  sgcAI_OpenAI_Audio_Translator, sgcAI_AudioPlayer, sgcAI_AudioPlayer_MCI,
  sgcAI_TextToSpeech_Amazon, sgcAI_TextToSpeech_Google, sgcAI_TextToSpeech,
  sgcAI_TextToSpeech_System, sgcBase_Classes, sgcAI_AudioRecorder,
  sgcAI_AudioRecorder_MCI;

    Translator: TsgcAIOpenAITranslator;

procedure TFRMOpenAITranslator.chkTextToSpeechClick(Sender: TObject);
begin
  if not chkTextToSpeech.Checked then
    Translator.TextToSpeech := nil;
end;

procedure TFRMOpenAITranslator.DoStart;
begin
  // openai
  Translator.OpenAIOptions.ApiKey := txtAPIKey.Text;
  // speech to text
  Translator.TranslatorOptions.Translation.Model := txtSpeechToTextModel.Text;
  Translator.TranslatorOptions.Translation.ChatModel :=
    txtTranslationChatModel.Text;
  Translator.TranslatorOptions.Translation.Language :=
    txtTranslationLanguage.Text;
  AudioRecorderMCI.RecorderOptions.Filename :=
    txtSpeechToTextFilename.Text;
  AudioRecorderMCI.RecorderOptions.Mode :=
    TsgcAudioRecorderMode(cboSpeechToTextAudioRecorder.ItemIndex);
  // text to speech
  if chkTextToSpeech.Checked then
  begin
    case cboTextToSpeechProviders.ItemIndex of
      0:
        Translator.TextToSpeech := TextToSpeechSystem;
      1:
        begin
          if txtTextToSpeechGoogleSettings.Text <> '' then
            TextToSpeechGoogle.GoogleOptions.Settings.LoadFromFile
              (txtTextToSpeechGoogleSettings.Text);
          TextToSpeechGoogle.GoogleOptions.VoiceId := GetGoogleVoiceId;
          TextToSpeechGoogle.GoogleOptions.Gender := GetGoogleGender;
          TextToSpeechGoogle.GoogleOptions.Language := GetGoogleLanguage;
          Translator.TextToSpeech := TextToSpeechGoogle;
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

          Translator.TextToSpeech := TextToSpeechAmazon;
        end;
    end;
  end
  else
    Translator.TextToSpeech := nil;
  Translator.AudioRecorder := AudioRecorderMCI;

  Translator.Start;
end;

procedure TFRMOpenAITranslator.DoStop;
begin
  Translator.Stop;
end;

procedure TFRMOpenAITranslator.TranslatorAudioStart(Sender: TObject);
begin
  FListening := True;
  DoUpdateControlState(True);
  DoLog('#audio start');
  sgcTrayIcon.IconIndex := Ord(iconPlay);
end;

procedure TFRMOpenAITranslator.TranslatorAudioStop(Sender: TObject);
begin
  FListening := False;
  DoUpdateControlState(False);
  sgcTrayIcon.IconIndex := Ord(iconStop);
  DoLog('#audio stop');
end;

procedure TFRMOpenAITranslator.TranslatorTranslation(Sender: TObject; var Text:
    string; var Accept: Boolean);
begin
  DoUpdateControlTranslation(Text);
  DoLog('[translation] ' + Text);
end;

```

