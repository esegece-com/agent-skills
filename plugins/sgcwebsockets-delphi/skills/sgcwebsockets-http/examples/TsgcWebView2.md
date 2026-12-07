# TsgcWebView2 - Example

Extracted from `FOAuth2_Client_WebBrowser.pas` in the **20.HTTP_Protocol/02.OAuth2_Authentication** demo: the interface `uses` clause, the `TsgcWebView2` instance declarations and the routines that use them.

API reference: [TsgcWebView2](../reference/api/TsgcWebView2.md)
Source demo: `20.HTTP_Protocol/02.OAuth2_Authentication` (file `FOAuth2_Client_WebBrowser.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants,
  Classes, Graphics,
  Controls, Forms, Dialogs, OleCtrls, SHDocVw, sgcWebView2;

    sgcWebView21: TsgcWebView2;

procedure TFRMOAuth2_Client_WebBrowser.sgcWebView21KeyPress(Sender: TObject;
    var Key: Char);
begin
  if Key = #13 then
  begin
    keybd_event(VK_LCONTROL, 0, 0, 0);
    keybd_event(Ord('M'), MapVirtualKey(Ord('M'), 0), 0, 0);
    keybd_event(Ord('M'), MapVirtualKey(Ord('M'), 0), KEYEVENTF_KEYUP, 0);
    keybd_event(VK_LCONTROL, 0, KEYEVENTF_KEYUP, 0);
  end
end;

```

