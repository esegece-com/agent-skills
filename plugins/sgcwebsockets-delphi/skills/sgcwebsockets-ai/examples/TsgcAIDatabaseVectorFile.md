# TsgcAIDatabaseVectorFile - Example

Extracted from `fQuestionsAnswers.pas` in the **15.AI/02.Applications/03.QA** demo: the interface `uses` clause, the `TsgcAIDatabaseVectorFile` instance declarations and the routines that use them.

API reference: [TsgcAIDatabaseVectorFile](../reference/api/TsgcAIDatabaseVectorFile.md)
Source demo: `15.AI/02.Applications/03.QA` (file `fQuestionsAnswers.pas`)

```pascal
uses
  Winapi.Windows, Winapi.Messages, System.SysUtils, System.Variants, System.Classes, Vcl.Graphics,
  Vcl.Controls, Vcl.Forms, Vcl.Dialogs, sgcBase_Classes, sgcAI_OpenAI,
  sgcAI_OpenAI_Audio, sgcAI_OpenAI_Audio_ChatBot, sgcAI, Vcl.StdCtrls,
  Vcl.ExtCtrls, sgcAI_OpenAI_Embeddings, sgcAI_DB_Vector, sgcAI_DB_Vector_File,
  Vcl.ComCtrls, sgcAI_DB_Vector_Pinecone;

    DBVectorFile: TsgcAIDatabaseVectorFile;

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

procedure TFRMQuestionsAnswers.txtFileInputFilenameChange(Sender: TObject);
begin
  DBVectorFile.VectorFileOptions.InputFilename := txtFileInputFilename.Text;
end;

procedure TFRMQuestionsAnswers.txtFileVectorFilenameChange(Sender: TObject);
begin
  DBVectorFile.VectorFileOptions.VectorFilename := txtFileVectorFilename.Text;
end;

```

