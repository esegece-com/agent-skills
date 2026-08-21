# TIdSNTP - Example

Extracted from `fSNTPClient.pas` in the **SNTPClient** demo: the interface `uses` clause, the `TIdSNTP` instance declarations and the routines that use them.

API reference: [TIdSNTP](../reference/api/TIdSNTP.md)
Source demo: `SNTPClient` (file `fSNTPClient.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, StdCtrls,
  IdBaseComponent, IdComponent, IdUDPBase, IdUDPClient, IdSNTP;

    FSNTP: TIdSNTP;

procedure TfrmSNTPClient.FormCreate(Sender: TObject);
begin
  FSNTP := TIdSNTP.Create(nil);
end;

procedure TfrmSNTPClient.FormDestroy(Sender: TObject);
begin
  FSNTP.Free;
end;

procedure TfrmSNTPClient.btnGetTimeClick(Sender: TObject);
begin
  try
    FSNTP.Host := edtServer.Text;
    FSNTP.Port := StrToIntDef(edtPort.Text, 123);
    FSNTP.SyncTime;

    DoLog('NTP Server: ' + FSNTP.Host);
    DoLog('Server Time: ' + DateTimeToStr(FSNTP.DateTime));
    DoLog('Local Time: ' + DateTimeToStr(Now));
    DoLog('Adjustment: ' + IntToStr(FSNTP.AdjustmentTime) + ' ms');
    DoLog('Round Trip Delay: ' + IntToStr(FSNTP.RoundTripDelay) + ' ms');
    DoLog('---');
  except
    on E: Exception do
      DoLog('Error: ' + E.Message);
  end;
end;

```

