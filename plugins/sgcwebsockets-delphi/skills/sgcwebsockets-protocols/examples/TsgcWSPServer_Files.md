# TsgcWSPServer_Files - Example

Extracted from `fServerFiles.pas` in the **02.WebSocket_Protocols/02.Send_Receive_Files_Protocol** demo: the interface `uses` clause, the `TsgcWSPServer_Files` instance declarations and the routines that use them.

API reference: [TsgcWSPServer_Files](../reference/api/TsgcWSPServer_Files.md)
Source demo: `02.WebSocket_Protocols/02.Send_Receive_Files_Protocol` (file `fServerFiles.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ComCtrls, StdCtrls, ExtCtrls,
  // sgcWebSockets
  sgcWebSocket_Classes, sgcWebSocket_Helpers,
  sgcWebSocket_Server, sgcWebSocket, sgcWebSocket_Protocol_Base_Server,
  sgcWebSocket_Protocol_Files_Server, sgcWebSocket_Protocols,
  sgcWebSocket_Types, sgcWebSocket_Protocol_Files_Message,
  sgcWebSocket_Classes_Indy, sgcBase_Classes, sgcTCP_Classes;

    server_files: TsgcWSPServer_Files;

procedure TForm6.DoBroadcastFile;
var
  oDialog: TOpenDialog;
begin
  oDialog := TOpenDialog.Create(nil);
  Try
    if oDialog.Execute then
      server_files.BroadcastFile(oDialog.FileName, '', 'test');
  Finally
    FreeAndNil(oDialog);
  End;
end;

procedure TForm6.DoSendFile;
var
  oDialog: TOpenDialog;
begin
  if FGuid = '' then
    raise Exception.Create('There is no client connected');

  oDialog := TOpenDialog.Create(nil);
  Try
    if oDialog.Execute then
      server_files.SendFile(FGuid, oDialog.FileName);
  Finally
    FreeAndNil(oDialog);
  End;
end;

procedure TForm6.DoStart;
begin
  server_files.Files.BufferSize := TrackSize.Position;
  server_files.Files.QoS.Level := TwsQoS(Ord(cboQoS.ItemIndex));
  server_files.Files.SaveDirectory := txtSaveDirectory.Text;

  server.Port := StrToInt(txtPort.Text);
  server.NotifyEvents := neNoSync;
  server.Active := True;

  DoSyncLog('Server Started');
end;

procedure TForm6.server_filesConnect(Connection: TsgcWSConnection);
begin
  FGuid := Connection.Guid;

  DoSyncLog('Connected: ' + Connection.Guid);
end;

procedure TForm6.server_filesDisconnect(Connection: TsgcWSConnection; Code:
    Integer);
begin
  FGuid := '';

  DoSyncLog('Disconnected: ' + Connection.Guid);
end;

procedure TForm6.server_filesFileReceived(Connection: TsgcWSConnection; const
    aMessage: TsgcWSMessageFile);
begin
  DoSyncLog('File ' + aMessage.FileName + ' has been received successfully.');
end;

procedure TForm6.server_filesFileReceivedError(Connection: TsgcWSConnection;
    const aMessage: TsgcWSMessageFile; const Error: string);
begin
  DoSyncLog('File Received Error ' + aMessage.FileName + ': ' + Error);
end;

procedure TForm6.server_filesFileReceivedFragment(Connection: TsgcWSConnection;
    const aMessage: TsgcWSMessageFile; var Cancel: Boolean);
begin
  FMessage := aMessage;

  NotifyMethod(DoFileReceivedFragment);
end;

procedure TForm6.server_filesFileSent(Connection: TsgcWSConnection; const
    aMessage: TsgcWSMessageFile);
begin
  DoSyncLog('File ' + aMessage.FileName + ' has been sent successfully.');
end;

procedure TForm6.server_filesFileSentAcknowledgment(Connection:
    TsgcWSConnection; const aMessage: TsgcWSMessageFile);
begin
  DoSyncLog('Received Acknowledgment ' + aMessage.Id);
end;

procedure TForm6.server_filesFileSentError(Connection: TsgcWSConnection; const
    aMessage: TsgcWSMessageFile; const Error: string);
begin
  DoSyncLog('File Sent Error ' + aMessage.FileName + ': ' + Error);
end;

procedure TForm6.server_filesFileSentFragmentRequest(const aMessage:
    TsgcWSMessageFile; var Cancel: Boolean);
begin
  FMessage := aMessage;

  NotifyMethod(DoFileSentFragment);
end;

```

