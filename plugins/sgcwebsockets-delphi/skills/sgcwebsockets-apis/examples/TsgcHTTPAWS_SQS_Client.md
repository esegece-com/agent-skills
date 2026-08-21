# TsgcHTTPAWS_SQS_Client - Example

Extracted from `FAmazonSQS.pas` in the **20.HTTP_Protocol/04.AWS/01.Amazon_SQS** demo: the interface `uses` clause, the `TsgcHTTPAWS_SQS_Client` instance declarations and the routines that use them.

API reference: [TsgcHTTPAWS_SQS_Client](../reference/api/TsgcHTTPAWS_SQS_Client.md)
Source demo: `20.HTTP_Protocol/04.AWS/01.Amazon_SQS` (file `FAmazonSQS.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, sgcBase_Classes, sgcHTTP_Amazon_AWS, sgcHTTP_Amazon_SQS, sgcHTTP,
  StdCtrls, ExtCtrls;

    SQS: TsgcHTTPAWS_SQS_Client;

procedure TFRMAmazonSQS.CreateQueue;
var
  vURL: string;
begin
  DoSQSConfig;

  vURL := SQS.CreateQueue(txtQueueName.Text);
  if vURL <> '' then
    DoLog('#CreateQueue: ' + vURL);
end;

procedure TFRMAmazonSQS.DeleteMessage;
begin
  DoSQSConfig;

  if SQS.DeleteMessage(txtQueueName.Text, txtReceiptHandle.Text) then
  begin
    DoLog('#DeleteMessage: ok');
    txtReceiptHandle.Text := '';
  end
  else
    DoLog('#DeleteMessage: error');
end;

procedure TFRMAmazonSQS.DeleteQueue;
begin
  DoSQSConfig;

  if SQS.DeleteQueue(txtQueueName.Text) then
    DoLog('#Delete Queue: ok')
  else
    DoLog('#Delete Queue: error');
end;

procedure TFRMAmazonSQS.DoSQSConfig;
begin
  SQS.AWSOptions.Region := txtRegion.Text;
  SQS.AWSOptions.AccessKey := txtAccessKey.Text;
  SQS.AWSOptions.SecretKey := txtSecretKey.Text;
end;

procedure TFRMAmazonSQS.GetQueueAttributes;
var
  i: Integer;
  oAttributes: TsgcSQSAttributes;
begin
  DoSQSConfig;

  oAttributes := TsgcSQSAttributes.Create;
  Try
    if SQS.GetQueueAttributes(txtQueueName.Text, oAttributes) then
    begin
      for i := 0 to oAttributes.Count - 1 do
        DoLog('#Attribute: ' + TsgcSQSAttribute(oAttributes.Item[i])
          .AttributeName + ' ' + TsgcSQSAttribute(oAttributes.Item[i])
          .AttributeValue);
    end
    else
      DoLog('#GetQueueAttributes: error');
  Finally
    FreeAndNil(oAttributes);
  End;
end;

procedure TFRMAmazonSQS.ListQueues;
var
  oList: TStringList;
begin
  DoSQSConfig;

  oList := TStringList.Create;
  Try
    if SQS.ListQueues(oList) then
      DoLog('#ListQueues: ' + oList.text)
    else
      DoLog('#ListQueues: error');
  Finally
    FreeAndNil(oList);
  End;
end;

procedure TFRMAmazonSQS.PurgueQueue;
begin
  DoSQSConfig;

  if SQS.PurgueQueue(txtQueueName.Text) then
    DoLog('#PurgueQueue: ok')
  else
    DoLog('#PurgueQueue: error');
end;

procedure TFRMAmazonSQS.ReceiveMessage;
var
  i: Integer;
  oResponses: TsgcSQSReceiveMessageResponses;
begin
  DoSQSConfig;

  oResponses := TsgcSQSReceiveMessageResponses.Create;
  Try
    if SQS.ReceiveMessage(txtQueueName.Text, oResponses) then
    begin
      for i := 0 to oResponses.Count - 1 do
      begin
        DoLog('#ReceiveMessage: ' + TsgcSQSReceiveMessageResponse(oResponses.Item[i]).Body);
        txtReceiptHandle.Text := TsgcSQSReceiveMessageResponse(oResponses.Item[i]).ReceiptHandle;
      end;
    end;
  Finally
    FreeAndNil(oResponses);
  End;
end;

procedure TFRMAmazonSQS.SendMessage;
begin
  DoSQSConfig;

  if SQS.SendMessage(txtQueueName.Text, txtMessageBody.Text) then
    DoLog('#SendMessage: ok')
  else
    DoLog('#SendMessage: error');
end;

procedure TFRMAmazonSQS.SetQueueAttributes;
var
  oAttributes: TsgcSQSAttributes;
begin
  DoSQSConfig;

  oAttributes := TsgcSQSAttributes.Create;
  Try
    oAttributes.AddSQSAttribute(sqsatVisibilityTimeout, txtVisibilityTimeout.Text);

    if SQS.SetQueueAttributes(txtQueueName.Text, oAttributes) then
      DoLog('#SetQueueAttributes: ok')
    else
      DoLog('#SetQueueAttributes: error');
  Finally
    FreeAndNil(oAttributes);
  End;
end;

procedure TFRMAmazonSQS.SQSSQSError(Sender: TObject;
  const Error_Code, Error_Description, RawError: string);
begin
  DoLog('#Error: ' + Error_Code + ' ' + Error_Description);
end;

```

