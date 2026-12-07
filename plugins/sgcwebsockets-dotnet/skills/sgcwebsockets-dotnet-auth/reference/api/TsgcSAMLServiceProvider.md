# TsgcSAMLServiceProvider

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAuth_SAML_SP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool AllowIdPInitiated { get; set; }` | `bool` |
| `bool AllowSHA1 { get; set; }` | `bool` |
| `string AssertionConsumerServiceURL { get; set; }` | `string` |
| `int ClockSkew { get; set; }` | `int` |
| `string EntityID { get; set; }` | `string` |
| `List<string> IdPCertificates { get; set; }` | `List<string>` |
| `string IdPEntityID { get; set; }` | `string` |
| `TsgcSAMLBinding IdPSSOBinding { get; set; }` | [TsgcSAMLBinding](../types/TsgcSAMLBinding.md) |
| `string IdPSSOURL { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `int MaxAssertionAge { get; set; }` | `int` |
| `string NameIDFormat { get; set; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcSocketOpenSSL_Options OpenSSL_Options { get; set; }` | [TsgcSocketOpenSSL_Options](../types/TsgcSocketOpenSSL_Options.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `string SPCertificate { get; set; }` | `string` |
| `string SPPrivateKey { get; set; }` | `string` |
| `bool SignAuthnRequests { get; set; }` | `bool` |
| `bool WantAssertionsSigned { get; set; }` | `bool` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSAMLError` | [TsgcSAMLErrorEvent](../types/TsgcSAMLErrorEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ClearReplayCache()` | `void` |
| `void Dispose()` | `void` |
| `string GetAuthnRequestPostForm(string aRelayState, out string aRequestID)` | `string` |
| `string GetAuthnRequestRedirectURL(string aRelayState, out string aRequestID)` | `string` |
| `string GetMetadata()` | `string` |
| `void LoadIdPMetadata(string aXML, string aEntityID)` | `void` |
| `bool ProcessResponse(string aSAMLResponse, string aRelayState, string aExpectedRequestID, TsgcSAMLResult aResult)` | `bool` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |

