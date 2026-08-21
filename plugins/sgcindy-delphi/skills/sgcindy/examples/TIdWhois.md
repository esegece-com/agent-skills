# TIdWhois - Example

Extracted from `fWhoisClient.pas` in the **WhoisClient** demo: the interface `uses` clause, the `TIdWhois` instance declarations and the routines that use them.

API reference: [TIdWhois](../reference/api/TIdWhois.md)
Source demo: `WhoisClient` (file `fWhoisClient.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, StdCtrls,
  IdBaseComponent, IdComponent, IdTCPConnection, IdTCPClient, IdWhois;

    Whois: TIdWhois;

procedure TfrmWhoisClient.FormCreate(Sender: TObject);
begin
  Whois := TIdWhois.Create(nil);
end;

procedure TfrmWhoisClient.FormDestroy(Sender: TObject);
begin
  Whois.Free;
end;

procedure TfrmWhoisClient.btnLookupClick(Sender: TObject);
var
  vResult: string;
begin
  try
    Whois.Host := txtServer.Text;
    Whois.Port := StrToInt(txtPort.Text);
    vResult := Whois.Whois(txtDomain.Text);
    DoLog(vResult);
  except
    on E: Exception do
      DoLog('Error: ' + E.Message);
  end;
end;

```

