# TIdSFTPClient - Example

Extracted from `fSFTPClient.pas` in the **SFTPClient** demo: the interface `uses` clause, the `TIdSFTPClient` instance declarations and the routines that use them.

API reference: [TIdSFTPClient](../reference/api/TIdSFTPClient.md)
Source demo: `SFTPClient` (file `fSFTPClient.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, StdCtrls,
  // sgc
  IdSFTPClient, IdSSHTypes, IdSSHClasses;

    fSFTPClient: TIdSFTPClient;

procedure TfrmSFTPClient.FormCreate(Sender: TObject);
begin
  fSFTPClient := TIdSFTPClient.Create(nil);
  fSFTPClient.OnSFTPConnect := OnSFTPConnect;
  fSFTPClient.OnSFTPDisconnect := OnSFTPDisconnect;
  fSFTPClient.OnSFTPError := OnSFTPError;
  fSFTPClient.OnSFTPProgress := OnSFTPProgress;
  fSFTPClient.OnSSHHostKey := OnSSHHostKey;
end;

procedure TfrmSFTPClient.FormDestroy(Sender: TObject);
begin
  if fSFTPClient.Active then
    fSFTPClient.Disconnect;
  FreeAndNil(fSFTPClient);
end;

procedure TfrmSFTPClient.OnSFTPConnect(Sender: TObject);
begin
  DoLog('SFTP connected to ' + fSFTPClient.Host + ':' +
    IntToStr(fSFTPClient.Port));
end;

procedure TfrmSFTPClient.btnConnectClick(Sender: TObject);
begin
  memoLog.Lines.Clear;
  fSFTPClient.Host := txtHost.Text;
  fSFTPClient.Port := StrToIntDef(txtPort.Text, 22);
  fSFTPClient.Authentication.Username := txtUsername.Text;
  fSFTPClient.Authentication.Password := txtPassword.Text;
  fSFTPClient.Algorithms.Ciphers := 'aes256-ctr,aes192-ctr,aes128-ctr';
  fSFTPClient.SSHOptions.OpenSSL_Options.APIVersion := sslAPIOpenSSL3;
  DoLog('Connecting to ' + fSFTPClient.Host + ':' +
    IntToStr(fSFTPClient.Port) + '...');
  try
    fSFTPClient.Connect;
  except
    on E: Exception do
      DoLog('Connect error: ' + E.Message);
  end;
end;

procedure TfrmSFTPClient.btnDisconnectClick(Sender: TObject);
begin
  fSFTPClient.Disconnect;
end;

procedure TfrmSFTPClient.btnListDirClick(Sender: TObject);
var
  vItems: TIdSFTPDirectoryItems;
  I: Integer;
  vLine: string;
  vItem: TIdSFTPDirectoryItem;
begin
  if not fSFTPClient.Active then
  begin
    DoLog('Not connected');
    Exit;
  end;
  memoListing.Lines.Clear;
  DoLog('Listing directory: ' + txtRemotePath.Text);
  try
    vItems := fSFTPClient.ListDirectory(txtRemotePath.Text);
    try
      for I := 0 to vItems.Count - 1 do
      begin
        vItem := vItems[I];
        if vItem.LongName <> '' then
          vLine := vItem.LongName
        else
          vLine := vItem.FileName;
        memoListing.Lines.Add(vLine);
      end;
      DoLog('Listed ' + IntToStr(vItems.Count) + ' items');
    finally
      vItems.Free;
    end;
  except
    on E: Exception do
      DoLog('List directory error: ' + E.Message);
  end;
end;

procedure TfrmSFTPClient.btnUploadClick(Sender: TObject);
begin
  if not fSFTPClient.Active then
  begin
    DoLog('Not connected');
    Exit;
  end;
  if Trim(txtLocalPath.Text) = '' then
  begin
    DoLog('Please enter a local file path');
    Exit;
  end;
  if Trim(txtRemotePath.Text) = '' then
  begin
    DoLog('Please enter a remote file path');
    Exit;
  end;
  DoLog('Uploading ' + txtLocalPath.Text + ' -> ' + txtRemotePath.Text);
  try
    fSFTPClient.Put(txtLocalPath.Text, txtRemotePath.Text);
    DoLog('Upload complete');
  except
    on E: Exception do
      DoLog('Upload error: ' + E.Message);
  end;
end;

procedure TfrmSFTPClient.btnDownloadClick(Sender: TObject);
begin
  if not fSFTPClient.Active then
  begin
    DoLog('Not connected');
    Exit;
  end;
  if Trim(txtRemotePath.Text) = '' then
  begin
    DoLog('Please enter a remote file path');
    Exit;
  end;
  if Trim(txtLocalPath.Text) = '' then
  begin
    DoLog('Please enter a local file path');
    Exit;
  end;
  DoLog('Downloading ' + txtRemotePath.Text + ' -> ' + txtLocalPath.Text);
  try
    fSFTPClient.Get(txtRemotePath.Text, txtLocalPath.Text);
    DoLog('Download complete');
  except
    on E: Exception do
      DoLog('Download error: ' + E.Message);
  end;
end;

```

