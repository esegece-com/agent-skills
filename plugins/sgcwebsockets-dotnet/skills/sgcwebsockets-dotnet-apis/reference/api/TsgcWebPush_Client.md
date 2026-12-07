# TsgcWebPush_Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

The TsgcWebPush_Client is a class that allows you to send a notification once you obtain the subscription details.

The TsgcWebPush_Client is a class that allows you to send a notification once you obtain the subscription details.

Find below an example of using the WebPush client to send a notification given an endpoint, public key and authentication secret from a WebPush subscription.

```csharp
    public void SendWebPushNotification()
    {
        var oSubscription = new TsgcHTTP_API_WebPush_PushSubscription();
        oSubscription.Endpoint = "endpoint";
        oSubscription.PublicKey = "public key";
        oSubscription.AuthSecret = "authentication secret";
        var oWebPush = new TsgcWebPush_Client();
        oWebPush.VAPID.PEM.PrivateKey.Text = "private_key_pem";
        oWebPush.VAPID.DER.PrivateKey = "private_key";
        oWebPush.VAPID.DER.PublicKey = "public_key";
        oWebPush.SendNotification(oSubscription, "{\"title\": \"eSeGeCe Notification\", \"body\": \"Hello from eSeGeCe!!!\"}");
    }
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string LastError { get; }` | `string` | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcHTTP_API_WebPush_VAPID_Options VAPID { get; set; }` | [TsgcHTTP_API_WebPush_VAPID_Options](../types/TsgcHTTP_API_WebPush_VAPID_Options.md) | VAPID (Voluntary Application Server Identification, RFC 8292) keys and subject used to sign each push request. |
| `TsgcHTTP_API_WebPush_Client_Options WebPushOptions { get; set; }` | [TsgcHTTP_API_WebPush_Client_Options](../types/TsgcHTTP_API_WebPush_Client_Options.md) | HTTP client settings used by the outbound sender: TLS, logging switch and log file options. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `string DoJWTSign(TsgcHTTP_API_WebPush_PushSubscription aPushSubscription)` | `string` | |
| `byte[] EncryptPayload(TsgcHTTP_API_WebPush_PushSubscription aPushSubscription, string aText)` | `byte[]` | |
| `void GenerateVAPIDKeys()` | `void` | |
| `void QueueClear()` | `void` | |
| `void SendNotification(TsgcHTTP_API_WebPush_PushSubscription aPushSubscription, string aText)` | `void` | Encrypts the payload with aes128gcm, VAPID-signs the request and POSTs it to the browser subscription endpoint. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |

## Method details

### SendNotification

Encrypts the payload with aes128gcm, VAPID-signs the request and POSTs it to the browser subscription endpoint.

```csharp
void SendNotification(TsgcHTTP_API_WebPush_PushSubscription aPushSubscription, string aText);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPushSubscription` | `TsgcHTTP_API_WebPush_PushSubscription` | Subscription record returned by the browser at registration time — carries `Endpoint` (the push service URL to POST to), `PublicKey` (user-agent P-256 public key, `p256dh`, Base64URL-encoded) and `AuthSecret` (16-byte `auth` secret, Base64URL-encoded) used to derive the per-message content encryption key. |
| `aText` | `string` | Clear-text payload to deliver to the browser (typically a JSON document interpreted by the Service Worker). The value is UTF-8 encoded and encrypted with aes128gcm before being sent; an empty string sends a notification with no payload. |

**Remarks**

Single-call Web Push send (RFC 8030 + RFC 8291). The method validates that VAPID keys are configured and that `aPushSubscription` contains an Endpoint, PublicKey and AuthSecret; computes an ECDH shared secret against the user-agent public key; derives the content encryption key and nonce with HKDF; encrypts `aText` with aes128gcm; builds a VAPID JWT (ES256) signed with the PEM private key and adds it as the `Authorization` header; places the DER public key in the `Crypto-Key` header; and POSTs the binary ciphertext to the subscription endpoint. Missing keys raise an `EsgcWebSocketException`; the push service returns 201/202 on success, 404/410 when the subscription has expired and must be dropped, or 429 when throttling is applied.

