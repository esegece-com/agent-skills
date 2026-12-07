# TsgcUISpellChecker - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/SpellCheck** demo: the interface `uses` clause, the `TsgcUISpellChecker` instance declarations and the routines that use them.

API reference: [TsgcUISpellChecker](../reference/api/TsgcUISpellChecker.md)
Source demo: `Editors/Delphi/SpellCheck` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls,
  // sgc
  sgcUICore_Theme, sgcUICore_Spell_Hunspell, sgcUICore_Spell, sgcEditors_VCL,
  sgcEditors_VCL_Memo;

    spcMain: TsgcUISpellChecker;

procedure TFormMain.DoLoadDictionaries;
var
  vFolder: string;
  i: Integer;
  oItem: TsgcUISpellDictionaryItem;
begin
  // the items in frmMain.dfm name the files of the dict folder next to the
  // executable; a project that writes the executable to Win32\Debug (the
  // C++Builder twin) finds the folder two levels up
  vFolder := ExtractFilePath(ParamStr(0));
  if not DirectoryExists(vFolder + 'dict') then
    vFolder := vFolder + '..\..\';
  try
    spcMain.BeginUpdate;
    try
      for i := 0 to spcMain.Dictionaries.Count - 1 do
      begin
        oItem := spcMain.Dictionaries[i];
        if not oItem.Loaded then
          oItem.LoadFromFiles(vFolder + oItem.AffFile, vFolder + oItem.DicFile);
      end;
    finally
      spcMain.EndUpdate;
    end;
    lblStatus.Caption := 'Dictionaries loaded: en and es. Right click a word ' +
      'with a red wavy underline.';
  except
    on E: Exception do
      lblStatus.Caption := 'The dict folder could not be loaded: ' + E.Message;
  end;
end;

procedure TFormMain.DoShowUserWords;
begin
  lblStatus.Caption := 'User dictionary: ' + IntToStr(spcMain.UserWordCount) +
    ' words.';
end;

procedure TFormMain.cbLanguageChange(Sender: TObject);
begin
  // an empty DefaultLanguage checks every loaded dictionary
  case cbLanguage.ItemIndex of
    0:
      spcMain.DefaultLanguage := 'en';
    1:
      spcMain.DefaultLanguage := 'es';
  else
    spcMain.DefaultLanguage := '';
  end;
end;

procedure TFormMain.btnCheckClick(Sender: TObject);
var
  vWord: string;
  vWords: TsgcUISpellWords;
  i: Integer;
begin
  vWord := Trim(edtWord.Text);
  lstSuggestions.Items.Clear;
  if vWord = '' then
  begin
    lblStatus.Caption := 'Type a word in the word box.';
    Exit;
  end;
  // an empty language: DefaultLanguage decides, as in the memo
  if spcMain.CheckWord(vWord) then
    lblStatus.Caption := vWord + ': correct.'
  else
  begin
    spcMain.GetSuggestions(vWord, '', vWords);
    lstSuggestions.Items.BeginUpdate;
    try
      for i := 0 to High(vWords) do
        lstSuggestions.Items.Add(vWords[i]);
    finally
      lstSuggestions.Items.EndUpdate;
    end;
    lblStatus.Caption := vWord + ': misspelled, ' + IntToStr(Length(vWords)) +
      ' suggestions.';
  end;
end;

procedure TFormMain.btnAddClick(Sender: TObject);
begin
  if Trim(edtWord.Text) <> '' then
    spcMain.AddWord(Trim(edtWord.Text));
  DoShowUserWords;
end;

procedure TFormMain.btnRemoveClick(Sender: TObject);
begin
  if Trim(edtWord.Text) <> '' then
    spcMain.RemoveWord(Trim(edtWord.Text));
  DoShowUserWords;
end;

procedure TFormMain.btnSaveClick(Sender: TObject);
begin
  spcMain.SaveUserDictionary(DoUserDictionaryFile);
  lblStatus.Caption := 'User dictionary saved to ' + DoUserDictionaryFile;
end;

procedure TFormMain.btnLoadClick(Sender: TObject);
begin
  if FileExists(DoUserDictionaryFile) then
  begin
    spcMain.LoadUserDictionary(DoUserDictionaryFile);
    lblStatus.Caption := 'User dictionary loaded: ' +
      IntToStr(spcMain.UserWordCount) + ' words.';
  end
  else
    lblStatus.Caption := 'Save the user dictionary first: ' +
      DoUserDictionaryFile;
end;

procedure TFormMain.btnClearIgnoredClick(Sender: TObject);
begin
  spcMain.ClearIgnored;
  lblStatus.Caption := 'The ignore all list is empty.';
end;

procedure TFormMain.spcMainAddWord(Sender: TObject;
  const aWord: TsgcUISpellString);
begin
  // Add to dictionary in the menu of the memo, or the Add button
  lblStatus.Caption := aWord + ' is in the user dictionary.';
end;

procedure TFormMain.spcMainIgnoreWord(Sender: TObject;
  const aWord: TsgcUISpellString);
begin
  // Ignore all in the menu of the memo
  lblStatus.Caption := aWord + ' is ignored until the list is cleared.';
end;

```

