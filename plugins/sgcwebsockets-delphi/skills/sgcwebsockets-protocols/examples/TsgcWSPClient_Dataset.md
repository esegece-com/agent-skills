# TsgcWSPClient_Dataset - Example

Extracted from `fClient.pas` in the **02.WebSocket_Protocols/05.DataSet_Quotes_Protocol** demo: the interface `uses` clause, the `TsgcWSPClient_Dataset` instance declarations and the routines that use them.

API reference: [TsgcWSPClient_Dataset](../reference/api/TsgcWSPClient_Dataset.md)
Source demo: `02.WebSocket_Protocols/05.DataSet_Quotes_Protocol` (file `fClient.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, sgcWebSocket_Classes, sgcWebSocket_Client, sgcWebSocket, StdCtrls,
  Grids, DBGrids, ExtCtrls, Activex, uDMQuotes, DB,
  sgcWebSocket_Protocols, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocol_sgc_Client, sgcWebSocket_Protocol_Dataset_Client,
  sgcWebSocket_Classes_Indy;

    WSPClient_dataset: TsgcWSPClient_Dataset;

procedure TfrmClientQuotes.FormCreate(Sender: TObject);
begin
  WSPClient_dataset.Dataset := DMQuotes.cdsQuotes;
end;

procedure TfrmClientQuotes.WSPClient_datasetConnect(Connection:
    TsgcWSConnection);
begin
  memoLog.Lines.Add('#connected');
end;

procedure TfrmClientQuotes.WSPClient_datasetDisconnect(Connection:
    TsgcWSConnection; Code: Integer);
begin
  memoLog.Lines.Add('#disconnected: ' + IntToStr(Code));
end;

procedure TfrmClientQuotes.WSPClient_datasetError(Connection: TsgcWSConnection;
    const Error: string);
begin
  memoLog.Lines.Add('#error: ' + Error);
end;

procedure TfrmClientQuotes.WSPClient_datasetSubscription(Connection:
    TsgcWSConnection; const Subscription: string);
begin
  memoLog.Lines.Add('#subscription: ' + Subscription);
end;

procedure TfrmClientQuotes.WSPClient_datasetUnSubscription(Connection:
    TsgcWSConnection; const Subscription: string);
begin
  memoLog.Lines.Add('#unsubscription: ' + Subscription);
end;

```

