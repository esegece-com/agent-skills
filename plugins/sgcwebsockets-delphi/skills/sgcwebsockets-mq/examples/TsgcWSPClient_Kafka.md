# TsgcWSPClient_Kafka - Example

Extracted from `fKafka.pas` in the **02.WebSocket_Protocols/13.Kafka** demo: the interface `uses` clause, the `TsgcWSPClient_Kafka` instance declarations and the routines that use them.

API reference: [TsgcWSPClient_Kafka](../reference/api/TsgcWSPClient_Kafka.md)
Source demo: `02.WebSocket_Protocols/13.Kafka` (file `fKafka.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, ExtCtrls, ComCtrls, StdCtrls,
  // sgc
  sgcTCP_Client_WS, sgcWebSocket_Protocols, sgcKafka_Classes;

    fKafkaProtocol: TsgcWSPClient_Kafka;

function TfrmKafka.GetKafkaProtocol: TsgcWSPClient_Kafka;
begin
  if not Assigned(fKafkaProtocol) then
  begin
    fKafkaProtocol := TsgcWSPClient_Kafka.Create(Self);
    fKafkaProtocol.Client := WSClient;
    fKafkaProtocol.OnKafkaMessage := OnKafkaMessage;
    fKafkaProtocol.OnKafkaError := OnKafkaError;
    fKafkaProtocol.OnKafkaConnect := OnKafkaConnect;
    fKafkaProtocol.OnKafkaDisconnect := OnKafkaDisconnect;
    fKafkaProtocol.OnKafkaProduce := OnKafkaProduce;
  end;
  Result := fKafkaProtocol;
end;

```

