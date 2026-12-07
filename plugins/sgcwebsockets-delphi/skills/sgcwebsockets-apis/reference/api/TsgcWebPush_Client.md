# TsgcWebPush_Client

unit: sgcHTTP
Edition: Enterprise

Add `sgcHTTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `VAPID: TsgcHTTP_API_WebPush_VAPID_Options` | [TsgcHTTP_API_WebPush_VAPID_Options](../types/TsgcHTTP_API_WebPush_VAPID_Options.md) | `__property TsgcHTTP_API_WebPush_VAPID_Options * VAPID;` | VAPID (Voluntary Application Server Identification, RFC 8292) keys and subject used to sign each push request. |
| `WebPushOptions: TsgcHTTP_API_WebPush_Client_Options` | [TsgcHTTP_API_WebPush_Client_Options](../types/TsgcHTTP_API_WebPush_Client_Options.md) | `__property TsgcHTTP_API_WebPush_Client_Options * WebPushOptions;` | HTTP client settings used by the outbound sender: TLS, logging switch and log file options. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only sgcWebSockets library version string. |

## Methods

Delphi

```pascal
procedure SendNotification(const aPushSubscription : TsgcHTTP_API_WebPush_PushSubscription; const aText: string);
```

C++Builder

```cpp
void __fastcall SendNotification(TsgcHTTP_API_WebPush_PushSubscription * const aPushSubscription, const UnicodeString aText);
```

| Methods | Description |
| --- | --- |
| `SendNotification` | Encrypts the payload with aes128gcm, VAPID-signs the request and POSTs it to the browser subscription endpoint. |

