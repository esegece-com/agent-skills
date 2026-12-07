# TsgcHTTP3Client - Example

Extracted from `FHTTP3Client.pas` in the **22.QUIC_Protocol/03.HTTP3_Client** demo: the interface `uses` clause, the `TsgcHTTP3Client` instance declarations and the routines that use them.

API reference: [TsgcHTTP3Client](../reference/api/TsgcHTTP3Client.md)
Source demo: `22.QUIC_Protocol/03.HTTP3_Client` (file `FHTTP3Client.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, ComCtrls,
  // sgc
  sgcQUIC, sgcHTTP3_Classes, sgcHTTP3_Types, sgcBase_Classes,
  sgcHTTP_AltSvc, sgcWebSocket_Types;

    FClient: TsgcHTTP3Client;

procedure TfrmHTTP3Client.FormCreate(Sender: TObject);
begin
  FClient := TsgcHTTP3Client.Create(nil);
  FClient.OnConnect := OnH3Connect;
  FClient.OnError := OnH3Error;
  FClient.OnResponse := OnH3Response;
  FClient.OnAltSvc := OnAltSvc;
  FClient.TLSOptions.VerifyCertificate := False;
  FClient.TLSOptions.IOHandler := iohNativeTLS;
  FClient.ConnectTimeout := 10000;
  FClient.ReadTimeout := 30000;
  FClient.UserAgent := 'sgcWebSockets/HTTP3Client';

  edtURL.Text := 'https://www.google.com/';
  cboContentType.Items.Add('application/json');
  cboContentType.Items.Add('application/x-www-form-urlencoded');
  cboContentType.Items.Add('text/plain');
  cboContentType.ItemIndex := 0;

  DoLog('HTTP/3 Client Ready');
end;

procedure TfrmHTTP3Client.FormDestroy(Sender: TObject);
begin
  FClient.Free;
end;

procedure TfrmHTTP3Client.btnGetClick(Sender: TObject);
var
  vResult: string;
begin
  memoHeaders.Lines.Clear;
  memoBody.Lines.Clear;
  FClient.TLSOptions.VerifyCertificate := chkVerifyCert.Checked;
  lblStatus.Caption := 'Status: Requesting...';
  DoLog('GET ' + edtURL.Text);
  try
    vResult := FClient.Get(edtURL.Text);
    memoBody.Lines.Text := vResult;
    lblStatus.Caption := 'Status: Done';
    DoLog('Response received: ' + IntToStr(Length(vResult)) + ' bytes');
    DoLog('  QUIC features: CUBIC CC, Key Update, 0-RTT ready');
  except
    on E: Exception do
    begin
      DoLog('Error: ' + E.Message);
      lblStatus.Caption := 'Status: Error';
    end;
  end;
end;

procedure TfrmHTTP3Client.btnPostClick(Sender: TObject);
var
  vResult: string;
begin
  memoHeaders.Lines.Clear;
  memoBody.Lines.Clear;
  FClient.TLSOptions.VerifyCertificate := chkVerifyCert.Checked;
  lblStatus.Caption := 'Status: Requesting...';
  DoLog('POST ' + edtURL.Text);
  try
    vResult := FClient.Post(edtURL.Text, edtPostData.Text, cboContentType.Text);
    memoBody.Lines.Text := vResult;
    lblStatus.Caption := 'Status: Done';
    DoLog('Response received: ' + IntToStr(Length(vResult)) + ' bytes');
  except
    on E: Exception do
    begin
      DoLog('Error: ' + E.Message);
      lblStatus.Caption := 'Status: Error';
    end;
  end;
end;

procedure TfrmHTTP3Client.btnPutClick(Sender: TObject);
var
  vResult: string;
begin
  memoHeaders.Lines.Clear;
  memoBody.Lines.Clear;
  FClient.TLSOptions.VerifyCertificate := chkVerifyCert.Checked;
  lblStatus.Caption := 'Status: Requesting...';
  DoLog('PUT ' + edtURL.Text);
  try
    vResult := FClient.Put(edtURL.Text, edtPostData.Text, cboContentType.Text);
    memoBody.Lines.Text := vResult;
    lblStatus.Caption := 'Status: Done';
    DoLog('Response received: ' + IntToStr(Length(vResult)) + ' bytes');
  except
    on E: Exception do
    begin
      DoLog('Error: ' + E.Message);
      lblStatus.Caption := 'Status: Error';
    end;
  end;
end;

procedure TfrmHTTP3Client.btnDeleteClick(Sender: TObject);
var
  vResult: string;
begin
  memoHeaders.Lines.Clear;
  memoBody.Lines.Clear;
  FClient.TLSOptions.VerifyCertificate := chkVerifyCert.Checked;
  lblStatus.Caption := 'Status: Requesting...';
  DoLog('DELETE ' + edtURL.Text);
  try
    vResult := FClient.Delete(edtURL.Text);
    memoBody.Lines.Text := vResult;
    lblStatus.Caption := 'Status: Done';
    DoLog('Response received: ' + IntToStr(Length(vResult)) + ' bytes');
  except
    on E: Exception do
    begin
      DoLog('Error: ' + E.Message);
      lblStatus.Caption := 'Status: Error';
    end;
  end;
end;

procedure TfrmHTTP3Client.OnH3Connect(Sender: TObject);
begin
  DoLog('Connected to ' + FClient.Host + ':' + IntToStr(FClient.Port));
end;

```

