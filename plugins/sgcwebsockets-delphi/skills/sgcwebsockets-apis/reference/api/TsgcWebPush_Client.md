# TsgcWebPush_Client

unit: sgcHTTP
Edition: Enterprise

Add `sgcHTTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

The TsgcWebPush_Client is a class that allows you to send a notification once you obtain the subscription details.

The TsgcWebPush_Client is a class that allows you to send a notification once you obtain the subscription details.

Find below an example of using the WebPush client to send a notification given an endpoint, public key and authentication secret from a WebPush subscription.

```pascal
    procedure SendWebPushNotification;
    var
      oSubscription: TsgcHTTP_API_WebPush_PushSubscription;
      oWebPush: TsgcWebPush_Client ;
    begin
      oSubscription := TsgcHTTP_API_WebPush_PushSubscription.Create;
      try
        oSubscription.Endpoint := 'endpoint';
        oSubscription.PublicKey := 'public key';
        oSubscription.AuthSecret := 'authentication secret';
        oWebPush := TsgcHTTP_API_WebPush_Client.Create(nil);
        try
          oWebPush.VAPID.PEM.PrivateKey.Text := 'private_key_pem';
          oWebPush.VAPID.DER.PrivateKey := 'private_key';
          oWebPush.VAPID.DER.PublicKey := 'public_key';
          oWebPush.SendNotification(oSubscription, '{"title": "eSeGeCe Notification", "body": "Hello from eSeGeCe!!!"}');
        finally
          oWebPush.Free;
        end;
      finally
        oSubscription.Free;
      end;
    end;
```

```cpp
    void SendWebPushNotification()
    {
        TsgcHTTP_API_WebPush_PushSubscription* oSubscription = new TsgcHTTP_API_WebPush_PushSubscription();
        try
        {
            oSubscription->Endpoint = "endpoint";
            oSubscription->PublicKey = "public key";
            oSubscription->AuthSecret = "authentication secret";
            TsgcHTTP_API_WebPush_Client* oWebPush = new TsgcHTTP_API_WebPush_Client(NULL);
            try
            {
                oWebPush->VAPID->PEM->PrivateKey->Text = "private_key_pem";
                oWebPush->VAPID->DER->PrivateKey = "private_key";
                oWebPush->VAPID->DER->PublicKey = "public_key";
                oWebPush->SendNotification(oSubscription, "{\"title\": \"eSeGeCe Notification\", \"body\": \"Hello from eSeGeCe!!!\"}");
            }
            __finally
            {
                oWebPush->Free();
            }
        }
        __finally
        {
            oSubscription->Free();
        }
    }
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `VAPID: TsgcHTTP_API_WebPush_VAPID_Options` | [TsgcHTTP_API_WebPush_VAPID_Options](../types/TsgcHTTP_API_WebPush_VAPID_Options.md) | `__property TsgcHTTP_API_WebPush_VAPID_Options * VAPID;` | VAPID (Voluntary Application Server Identification, RFC 8292) keys and subject used to sign each push request. |
| `WebPushOptions: TsgcHTTP_API_WebPush_Client_Options` | [TsgcHTTP_API_WebPush_Client_Options](../types/TsgcHTTP_API_WebPush_Client_Options.md) | `__property TsgcHTTP_API_WebPush_Client_Options * WebPushOptions;` | HTTP client settings used by the outbound sender: TLS, logging switch and log file options. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only sgcWebSockets library version string. |

## Methods

Delphi

```pascal
procedure SendNotification(const aPushSubscription: TsgcHTTP_API_WebPush_PushSubscription; const aText: string);
```

C++Builder

```cpp
void __fastcall SendNotification(TsgcHTTP_API_WebPush_PushSubscription * const aPushSubscription, const UnicodeString aText);
```

| Methods | Description |
| --- | --- |
| `SendNotification` | Encrypts the payload with aes128gcm, VAPID-signs the request and POSTs it to the browser subscription endpoint. |

## Method details

### SendNotification

Encrypts the payload with aes128gcm, VAPID-signs the request and POSTs it to the browser subscription endpoint.

```pascal
procedure SendNotification(const aPushSubscription: TsgcHTTP_API_WebPush_PushSubscription; const aText: string);
```

```cpp
void __fastcall SendNotification(TsgcHTTP_API_WebPush_PushSubscription * const aPushSubscription, const UnicodeString aText);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPushSubscription` | `const TsgcHTTP_API_WebPush_PushSubscription` | Subscription record returned by the browser at registration time — carries `Endpoint` (the push service URL to POST to), `PublicKey` (user-agent P-256 public key, `p256dh`, Base64URL-encoded) and `AuthSecret` (16-byte `auth` secret, Base64URL-encoded) used to derive the per-message content encryption key. |
| `aText` | `const string` | Clear-text payload to deliver to the browser (typically a JSON document interpreted by the Service Worker). The value is UTF-8 encoded and encrypted with aes128gcm before being sent; an empty string sends a notification with no payload. |

**Remarks**

Single-call Web Push send (RFC 8030 + RFC 8291). The method validates that VAPID keys are configured and that `aPushSubscription` contains an Endpoint, PublicKey and AuthSecret; computes an ECDH shared secret against the user-agent public key; derives the content encryption key and nonce with HKDF; encrypts `aText` with aes128gcm; builds a VAPID JWT (ES256) signed with the PEM private key and adds it as the `Authorization` header; places the DER public key in the `Crypto-Key` header; and POSTs the binary ciphertext to the subscription endpoint. Missing keys raise an `EsgcWebSocketException`; the push service returns 201/202 on success, 404/410 when the subscription has expired and must be dropped, or 429 when throttling is applied.

**Example**

```pascal
var
  oSubscription: TsgcHTTP_API_WebPush_PushSubscription;
begin
  oSubscription := TsgcHTTP_API_WebPush_PushSubscription.Create;
  try
    oSubscription.Endpoint := 'https://fcm.googleapis.com/fcm/send/...';
    oSubscription.PublicKey := 'BASE64URL_P256DH';
    oSubscription.AuthSecret := 'BASE64URL_AUTH';

    sgcWebPush_Client1.VAPID.PEM.PrivateKey.Text := '-----BEGIN PRIVATE KEY-----...';
    sgcWebPush_Client1.VAPID.DER.PrivateKey := 'BASE64URL_PRIVATE_KEY';
    sgcWebPush_Client1.VAPID.DER.PublicKey := 'BASE64URL_PUBLIC_KEY';
    sgcWebPush_Client1.VAPID.Details.MailTo := 'info@esegece.com';

    sgcWebPush_Client1.SendNotification(oSubscription,
      '{"title":"eSeGeCe","body":"Hello from sgcWebSockets!"}');
  finally
    oSubscription.Free;
  end;
end;
```

