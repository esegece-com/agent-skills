# TsgcHTMLWebPush

kind: class
unit: sgcHTML_WebPush

## Properties

| Delphi | Type |
| --- | --- |
| `Enabled: Boolean` | `Boolean` |
| `VAPIDPublicKey: string` | `string` |
| `VAPIDPrivateKey: string` | `string` |
| `Subject: string` | `string` |
| `SubscribeEndpoint: string` | `string` |
| `UnsubscribeEndpoint: string` | `string` |
| `TTL: Integer` | `Integer` |
| `Urgency: string` | `string` |
| `ClientOptions: TsgcHTTP_API_WebPush_Client_Options` | [TsgcHTTP_API_WebPush_Client_Options](./TsgcHTTP_API_WebPush_Client_Options.md) |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnSaveSubscription: TsgcHTMLWebPushSaveEvent` | [TsgcHTMLWebPushSaveEvent](./TsgcHTMLWebPushSaveEvent.md) |
| `OnLoadSubscriptions: TsgcHTMLWebPushLoadEvent` | [TsgcHTMLWebPushLoadEvent](./TsgcHTMLWebPushLoadEvent.md) |
| `OnDeleteSubscription: TsgcHTMLWebPushDeleteEvent` | [TsgcHTMLWebPushDeleteEvent](./TsgcHTMLWebPushDeleteEvent.md) |
| `OnSubscriptionExpired: TsgcHTMLWebPushExpiredEvent` | [TsgcHTMLWebPushExpiredEvent](./TsgcHTMLWebPushExpiredEvent.md) |
| `OnSendError: TsgcHTMLWebPushErrorEvent` | [TsgcHTMLWebPushErrorEvent](./TsgcHTMLWebPushErrorEvent.md) |
| `OnResolveUser: TsgcHTMLWebPushResolveUserEvent` | [TsgcHTMLWebPushResolveUserEvent](./TsgcHTMLWebPushResolveUserEvent.md) |

## Methods

```pascal
function ResolveUser(const aCookieHeader: string; const aHeaders: TStrings; const aBody: string; var aUserID: string): Boolean;
class procedure GenerateVAPIDKeys(out aPublicKey, aPrivateKey: string);
class procedure GenerateVAPIDKeys(aOpenSSLAPIVersion: TwsOpenSSLAPI; out aPublicKey, aPrivateKey: string);
function Send(const aUserID, aTitle, aBody: string; const aURL: string = ''; const aIcon: string = ''; const aTag: string = ''; aTTL: Integer = 0; const aUrgency: string = ''): Integer;
function HandleSubscribe(const aJSON, aUserID: string): Boolean;
function HandleUnsubscribe(const aJSON, aUserID: string): Boolean;
```

