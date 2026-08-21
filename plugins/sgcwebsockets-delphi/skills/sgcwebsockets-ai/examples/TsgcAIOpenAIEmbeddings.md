# TsgcAIOpenAIEmbeddings - Example

Extracted from `fQuestionsAnswers.pas` in the **15.AI/02.Applications/03.QA** demo: the interface `uses` clause, the `TsgcAIOpenAIEmbeddings` instance declarations and the routines that use them.

API reference: [TsgcAIOpenAIEmbeddings](../reference/api/TsgcAIOpenAIEmbeddings.md)
Source demo: `15.AI/02.Applications/03.QA` (file `fQuestionsAnswers.pas`)

```pascal
uses
  Winapi.Windows, Winapi.Messages, System.SysUtils, System.Variants, System.Classes, Vcl.Graphics,
  Vcl.Controls, Vcl.Forms, Vcl.Dialogs, sgcBase_Classes, sgcAI_OpenAI,
  sgcAI_OpenAI_Audio, sgcAI_OpenAI_Audio_ChatBot, sgcAI, Vcl.StdCtrls,
  Vcl.ExtCtrls, sgcAI_OpenAI_Embeddings, sgcAI_DB_Vector, sgcAI_DB_Vector_File,
  Vcl.ComCtrls, sgcAI_DB_Vector_Pinecone;

    Embeddings: TsgcAIOpenAIEmbeddings;

procedure TFRMQuestionsAnswers.btnAskChatGPTClick(Sender: TObject);
var
  vContext: string;
begin
  case cboDatabase.ItemIndex of
    1: Embeddings.Database := DBVectorPinecone;
    else
      Embeddings.Database := DBVectorFile;
  end;

  memoLog.Lines.Clear;
  DoLog('[me] ' + txtQuestion.Text);
  vContext := ChatBot.GetEmbedding(txtQuestion.Text);

  if cboDatabase.ItemIndex = 1 then
    vContext := GetContextFromPinecone(vContext);

  ChatBot.ChatAsUser('Answer the question based on the context below.\n\nContext:\n' + vContext + '\nQuestion:' + txtQuestion.Text + '\nAnswer:');

  txtQuestion.Text := '';
end;

procedure TFRMQuestionsAnswers.txtAPIKeyChange(Sender: TObject);
begin
  ChatBot.OpenAIOptions.ApiKey := txtAPIKey.Text;
  Embeddings.OpenAIOptions.ApiKey := txtAPIKey.Text;
end;

```

