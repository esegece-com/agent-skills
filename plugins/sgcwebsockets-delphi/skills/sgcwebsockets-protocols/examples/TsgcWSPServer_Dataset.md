# TsgcWSPServer_Dataset - Example

Extracted from `fServer.pas` in the **02.WebSocket_Protocols/05.DataSet_Quotes_Protocol** demo: the interface `uses` clause, the `TsgcWSPServer_Dataset` instance declarations and the routines that use them.

API reference: [TsgcWSPServer_Dataset](../reference/api/TsgcWSPServer_Dataset.md)
Source demo: `02.WebSocket_Protocols/05.DataSet_Quotes_Protocol` (file `fServer.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, DB, Grids, DBGrids, DBClient, Math, Activex,
  // sgc
  sgcWebSocket_Server, sgcWebSocket,  sgcWebSocket_Classes, uDMQuotes,
  sgcWebSocket_Protocols,
  sgcWebSocket_Protocol_sgc_Server, sgcWebSocket_Protocol_Dataset_Server,
  sgcWebSocket_Protocol_Base_Server, sgcWebSocket_Classes_Indy;

    WSPServer_dataset: TsgcWSPServer_Dataset;

procedure TfrmServer.FormCreate(Sender: TObject);
begin
  dsQuotes.DataSet := DMQuotes.cdsQuotes;
  WSPServer_dataset.Dataset := DMQuotes.cdsQuotes;
  btnStart.Click;
end;

procedure TfrmServer.WSPServer_datasetConnect(Connection: TsgcWSConnection);
begin
  memoLog.Lines.Add('Connected: ' + Connection.Guid);
end;

procedure TfrmServer.WSPServer_datasetDisconnect(Connection: TsgcWSConnection;
    Code: Integer);
begin
  memoLog.Lines.Add('Disconnected (' + IntToStr(Code) + '): ' + Connection.Guid);
end;

procedure TfrmServer.WSPServer_datasetError(Connection: TsgcWSConnection; const
    Error: string);
begin
  memoLog.Lines.Add('Error: ' + Connection.Guid + ':' + Error);
end;

procedure TfrmServer.WSPServer_datasetMessage(Connection: TsgcWSConnection;
    const Text: string);
begin
  memoLog.Lines.Add('Message Received (' + Connection.Guid + '): ' + Text);
end;

procedure TfrmServer.WSPServer_datasetSubscription(Connection:
    TsgcWSConnection; const Subscription: string);
begin
  memoLog.Lines.Add('Subscribed: ' + Connection.Guid + ':' + Subscription);
end;

procedure TfrmServer.WSPServer_datasetUnSubscription(Connection:
    TsgcWSConnection; const Subscription: string);
begin
  memoLog.Lines.Add('Unsubscribed: ' + Connection.Guid + ':' + Subscription);
end;

```

