# TsgcWSPClient_Files - Example

Extracted from `fClientFiles.pas` in the **02.WebSocket_Protocols/02.Send_Receive_Files_Protocol** demo: the interface `uses` clause, the `TsgcWSPClient_Files` instance declarations and the routines that use them.

API reference: [TsgcWSPClient_Files](../reference/api/TsgcWSPClient_Files.md)
Source demo: `02.WebSocket_Protocols/02.Send_Receive_Files_Protocol` (file `fClientFiles.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ComCtrls, StdCtrls, ExtCtrls,
  // sgcWebSockets
  sgcWebSocket_Classes,
  sgcWebSocket_Server, sgcWebSocket, sgcWebSocket_Protocol_Base_Server,
  sgcWebSocket_Protocol_Files_Server, sgcWebSocket_Protocols,
  sgcWebSocket_Types, sgcWebSocket_Protocol_Files_Message,
  sgcWebSocket_Protocol_Base_Client, sgcWebSocket_Protocol_Files_Client,
  sgcWebSocket_Client, sgcBase_Classes, sgcTCP_Classes,
  sgcWebSocket_Classes_Indy, sgcWebSocket_Helpers;

    client_files: TsgcWSPClient_Files;

procedure TFRMClientFiles.btnSubscribeClick(Sender: TObject);
begin
  client_files.Subscribe('test');
end;

procedure TFRMClientFiles.DoSendFile;
var
  oDialog: TOpenDialog;
begin
  oDialog := TOpenDialog.Create(nil);
  Try
    if oDialog.Execute then
      client_files.SendFile(oDialog.FileName);
  Finally
    FreeAndNil(oDialog);
  End;
end;

procedure TFRMClientFiles.DoStart;
begin
  client_files.Files.BufferSize := TrackSize.Position;
  client_files.Files.QoS.Level := TwsQoS(Ord(cboQoS.ItemIndex));
  client_files.Files.SaveDirectory := txtSaveDirectory.Text;

  client.Host := txtHost.Text;
  client.Port := StrToInt(txtPort.Text);

  client.NotifyEvents := neNoSync;
  client.Active := True;
end;

procedure TFRMClientFiles.client_filesConnect(Connection: TsgcWSConnection);
begin
  DoSyncLog('Connected: ' + Connection.Guid);
end;

procedure TFRMClientFiles.client_filesDisconnect(Connection: TsgcWSConnection; Code:
    Integer);
begin
  DoSyncLog('Disconnected: ' + Connection.Guid);
end;

procedure TFRMClientFiles.client_filesFileReceived(Connection: TsgcWSConnection; const
    aMessage: TsgcWSMessageFile);
begin
  DoSyncLog('File ' + aMessage.FileName + ' has been received successfully.');
end;

procedure TFRMClientFiles.client_filesFileReceivedError(Connection: TsgcWSConnection;
    const aMessage: TsgcWSMessageFile; const Error: string);
begin
  DoSyncLog('File Received Error ' + aMessage.FileName + ': ' + Error);
end;

procedure TFRMClientFiles.client_filesFileReceivedFragment(Connection: TsgcWSConnection;
    const aMessage: TsgcWSMessageFile; var Cancel: Boolean);
begin
  FMessage := aMessage;

  NotifyMethod(DoFileReceivedFragment);
end;

procedure TFRMClientFiles.client_filesFileSent(Connection: TsgcWSConnection; const
    aMessage: TsgcWSMessageFile);
begin
  DoSyncLog('File ' + aMessage.FileName + ' has been sent successfully.');
end;

procedure TFRMClientFiles.client_filesFileSentAcknowledgment(Connection:
    TsgcWSConnection; const aMessage: TsgcWSMessageFile);
begin
  DoSyncLog('Received Acknowledgment ' + aMessage.Id);
end;

procedure TFRMClientFiles.client_filesFileSentError(Connection: TsgcWSConnection; const
    aMessage: TsgcWSMessageFile; const Error: string);
begin
  DoSyncLog('File Sent Error ' + aMessage.FileName + ': ' + Error);
end;

procedure TFRMClientFiles.client_filesFileSentFragmentRequest(const aMessage:
    TsgcWSMessageFile; var Cancel: Boolean);
begin
  FMessage := aMessage;

  NotifyMethod(DoFileSentFragment);
end;

```

