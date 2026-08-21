# TsgcWSPClient_AMQP - Example

Extracted from `uClientAMQP.pas` in the **02.WebSocket_Protocols/10.AMQP_Client** demo: the interface `uses` clause, the `TsgcWSPClient_AMQP` instance declarations and the routines that use them.

API reference: [TsgcWSPClient_AMQP](../reference/api/TsgcWSPClient_AMQP.md)
Source demo: `02.WebSocket_Protocols/10.AMQP_Client` (file `uClientAMQP.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ComCtrls, Menus, StdCtrls, ExtCtrls,
  sgcWebSocket_Protocol_Base_Client, sgcWebSocket_Classes,
  sgcTCP_Client_WS,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_Protocol_AMQP_Client, sgcAMQP_Classes, sgcBase_Classes,
  sgcSocket_Classes, sgcTCP_Classes, sgcWebSocket_Classes_SyncObjs;

    AMQP: TsgcWSPClient_AMQP;

procedure TfrmClientAMQP.AMQPAMQPAuthentication(Sender: TObject;
  aMechanisms: TsgcAMQPAuthentications; var Mechanism: TsgcAMQPAuthentication;
  var User, Password: string);
begin
  User := txtUser.text;
  Password := txtPassword.text;
end;

procedure TfrmClientAMQP.AMQPAMQPBasicCancelConsume(Sender: TObject;
  const aChannel, aConsumerTag: string);
begin
  DoLog('#AMQP_basic_cancel_consume: ' + aChannel + ' ' + aConsumerTag);
end;

procedure TfrmClientAMQP.AMQPAMQPBasicConsume(Sender: TObject;
  const aChannel, aConsumerTag: string);
begin
  DoLog('#AMQP_basic_consume: ' + aChannel + ' ' + aConsumerTag);
end;

procedure TfrmClientAMQP.AMQPAMQPBasicDeliver(Sender: TObject;
  const aChannel: string;
  const aDeliver: TsgcAMQPFramePayload_Method_BasicDeliver;
  const aContent: TsgcAMQPMessageContent);
begin
  DoLog('#AMQP_basic_deliver: ' + aChannel + ' ' + aDeliver.ConsumerTag + ' ' +
    ' ' + aContent.Body.AsString);
end;

procedure TfrmClientAMQP.AMQPAMQPBasicGetEmpty(Sender: TObject;
  const aChannel: string);
begin
  DoLog('#AMQP_basic_GetEmpty: ' + aChannel);
end;

procedure TfrmClientAMQP.AMQPAMQPBasicGetOk(Sender: TObject;
  const aChannel: string; const aGetOk: TsgcAMQPFramePayload_Method_BasicGetOk;
  const aContent: TsgcAMQPMessageContent);
begin
  DoLog('#AMQP_basic_GetOk: ' + aChannel + ' ' + IntToStr(aGetOk.MessageCount) +
    ' ' + aContent.Body.AsString);

  txtDeliveryTag.text := IntToStr(aGetOk.DeliveryTag);
end;

procedure TfrmClientAMQP.AMQPAMQPBasicQoS(Sender: TObject;
  const aChannel: string; const aQoS: TsgcAMQPFramePayload_Method_BasicQoS);
begin
  DoLog('#AMQP_basic_qos: ' + aChannel + ' ' + IntToStr(aQoS.PrefetchSize) + ' '
    + IntToStr(aQoS.PrefetchCount) + ' ' + BoolToStr(aQoS.Global));
end;

procedure TfrmClientAMQP.AMQPAMQPBasicRecoverOk(Sender: TObject;
  const aChannel: string);
begin
  DoLog('#AMQP_basic_RecoverOk: ' + aChannel);
end;

procedure TfrmClientAMQP.AMQPAMQPBasicReturn(Sender: TObject;
  const aChannel: string;
  const aReturn: TsgcAMQPFramePayload_Method_BasicReturn;
  const aContent: TsgcAMQPMessageContent);
begin
  DoLog('#AMQP_basic_return: ' + aChannel + ' ' + IntToStr(aReturn.ReplyCode) +
    ' ' + aReturn.ReplyText + ' ' + aContent.Body.AsString);
end;

procedure TfrmClientAMQP.AMQPAMQPChannelClose(Sender: TObject;
  const aChannel: string;
  const aChannelClose: TsgcAMQPFramePayload_Method_ChannelClose; aAck: Boolean);
begin
  DoLog('#AMQP_channel_Close: ' + aChannel + ' ' + aChannelClose.ReplyText);

  TThread.Queue(nil, procedure
    var
      i: Integer;
    begin
      if Assigned(listChannels) then
      begin
        for i := 0 to listChannels.GetCount - 1 do
        begin
          if listChannels.Items[i].Caption = aChannel then
            listChannels.Items[i].Selected := True;
        end;

        listChannels.DeleteSelected;
      end;
    end);
end;

procedure TfrmClientAMQP.AMQPAMQPChannelOpen(Sender: TObject;
const aChannel: string);
begin
  DoLog('#AMQP_channel_open: ' + aChannel);

  TThread.Queue(nil, procedure
    begin
      if Assigned(listChannels) then
        listChannels.AddItem(aChannel, nil);
    end);
end;

procedure TfrmClientAMQP.AMQPAMQPConnect(Sender: TObject);
begin
  DoLog('#AMQP_connected');
end;

procedure TfrmClientAMQP.AMQPAMQPDisconnect(Sender: TObject;
const aClose: TsgcAMQPFramePayload_Method_ConnectionClose; aAck: Boolean);
begin
  DoLog('#AMQP_disconnected: ' + IntToStr(aClose.ReplyCode) + ' ' +
    aClose.ReplyText);

  TThread.Queue(nil, procedure
    begin
      if Assigned(listChannels) then
        listChannels.Clear;
      if Assigned(listExchanges) then
        listExchanges.Clear;
    end);
end;

procedure TfrmClientAMQP.AMQPAMQPException(Sender: TObject; E: Exception);
begin
  DoLog('#AMQP_exception: ' + E.Message);
end;

procedure TfrmClientAMQP.AMQPAMQPExchangeDeclare(Sender: TObject;
const aChannel, aExchange: string);
begin
  DoLog('#AMQP_exchange_declare: [' + aChannel + '] ' + aExchange);

  TThread.Queue(nil, procedure
    begin
      Exchanges.Add(aChannel + Exchanges.NameValueSeparator + aExchange);
      DoListExchanges(aChannel);
    end);
end;

procedure TfrmClientAMQP.AMQPAMQPExchangeDelete(Sender: TObject;
const aChannel, aExchange: string);
begin
  DoLog('#AMQP_exchange_delete: [' + aChannel + '] ' + aExchange);

  TThread.Queue(nil, procedure
    var
      i: Integer;
    begin
      for i := 0 to Exchanges.Count - 1 do
      begin
        if Exchanges[i] = aChannel + Exchanges.NameValueSeparator + aExchange
        then
        begin
          Exchanges.Delete(i);
          break;
        end;
      end;
      DoListExchanges(aChannel);
    end);
end;

procedure TfrmClientAMQP.AMQPAMQPHeartBeat(Sender: TObject);
begin
  DoLog('#AMQP_heartbeat');
end;

procedure TfrmClientAMQP.AMQPAMQPQueueBind(Sender: TObject;
const aChannel, aQueue, aExchange: string);
begin
  DoLog('#AMQP_queue_bind: [' + aChannel + '] ' + aQueue + ' --><-- ' +
    aExchange);
end;

procedure TfrmClientAMQP.AMQPAMQPQueueDeclare(Sender: TObject;
const aChannel, aQueue: string; aMessageCount, aConsumerCount: Integer);
begin
  DoLog('#AMQP_queue_declare: [' + aChannel + '] ' + aQueue);

  TThread.Queue(nil, procedure
    begin
      Queues.Add(aChannel + Exchanges.NameValueSeparator + aQueue);
      DoListQueues(aChannel);
    end);
end;

procedure TfrmClientAMQP.AMQPAMQPQueueDelete(Sender: TObject;
const aChannel, aQueue: string; aMessageCount: Integer);
begin
  DoLog('#AMQP_queue_delete: [' + aChannel + '] ' + aQueue);

  TThread.Queue(nil, procedure
    var
      i: Integer;
    begin
      for i := 0 to Exchanges.Count - 1 do
      begin
        if Queues[i] = aChannel + Exchanges.NameValueSeparator + aQueue then
        begin
          Queues.Delete(i);
          break;
        end;
      end;
      DoListQueues(aChannel);
    end);
end;

procedure TfrmClientAMQP.AMQPAMQPQueuePurge(Sender: TObject;
const aChannel, aQueue: string; aMessageCount: Integer);
begin
  DoLog('#AMQP_queue_purge: [' + aChannel + '] ' + aQueue + ' (' +
    IntToStr(aMessageCount) + ')');
end;

procedure TfrmClientAMQP.AMQPAMQPQueueUnBind(Sender: TObject;
const aChannel, aQueue, aExchange: string);
begin
  DoLog('#AMQP_queue_unbind: [' + aChannel + '] ' + aQueue + ' <-- --> ' +
    aExchange);
end;

procedure TfrmClientAMQP.AMQPAMQPTransactionOk(Sender: TObject;
const aChannel: string; aTransaction: TsgcAMQPTransaction);
begin
  case aTransaction of
    amqpTransactionSelect:
      DoLog('#AMQP_transaction_ok: [' + aChannel + '] select');
    amqpTransactionCommit:
      DoLog('#AMQP_transaction_ok: [' + aChannel + '] commit');
    amqpTransactionRollback:
      DoLog('#AMQP_transaction_ok: [' + aChannel + '] rollback');
  end;
end;

procedure TfrmClientAMQP.btnAckMessageClick(Sender: TObject);
begin
  if ((txtChannelName.text <> '') and (txtDeliveryTag.text <> '')) then
    AMQP.AckMessage(txtChannelName.text, StrToInt(txtDeliveryTag.text),
      chkAckMultiple.checked);
end;

procedure TfrmClientAMQP.btnChannelOpenClick(Sender: TObject);
begin
  AMQP.OpenChannel(txtChannelName.text);
end;

procedure TfrmClientAMQP.btnConsumeClick(Sender: TObject);
begin
  if (txtChannelName.text <> '') and (txtQueueName.text <> '') then
    AMQP.Consume(txtChannelName.text, txtQueueName.text,
      txtConsumeConsumerTag.text, chkConsumeNoLocal.checked,
      chkConsumeNoAck.checked, chkConsumeExclusive.checked,
      chkConsumeNoWait.checked);
end;

{ ... truncated, see the full demo at 02.WebSocket_Protocols/10.AMQP_Client/uClientAMQP.pas }
```

