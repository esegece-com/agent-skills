# TsgcWSAPIServer_WebAuthn

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Server_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSWebAuthnEndpoints_Options EndpointsOptions { get; set; }` | [TsgcWSWebAuthnEndpoints_Options](../types/TsgcWSWebAuthnEndpoints_Options.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcWSComponent_Server Server { get; set; }` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) |
| `string Version { get; }` | `string` |
| `TsgcWSWebAuthnServer_Options WebAuthnOptions { get; set; }` | [TsgcWSWebAuthnServer_Options](../types/TsgcWSWebAuthnServer_Options.md) |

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
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |
| `OnWebAuthnAuthenticationError` | [TsgcWebAuthnOnAuthenticationError](../types/TsgcWebAuthnOnAuthenticationError.md) |
| `OnWebAuthnAuthenticationGetCredential` | [TsgcWebAuthnOnAuthenticationGetCredential](../types/TsgcWebAuthnOnAuthenticationGetCredential.md) |
| `OnWebAuthnAuthenticationOptionsRequest` | [TsgcWebAuthnOnAuthenticationOptionsRequest](../types/TsgcWebAuthnOnAuthenticationOptionsRequest.md) |
| `OnWebAuthnAuthenticationOptionsResponse` | [TsgcWebAuthnOnAuthenticationOptionsResponse](../types/TsgcWebAuthnOnAuthenticationOptionsResponse.md) |
| `OnWebAuthnAuthenticationSuccessful` | [TsgcWebAuthnOnAuthenticationSuccessful](../types/TsgcWebAuthnOnAuthenticationSuccessful.md) |
| `OnWebAuthnAuthenticationSuccessfulEx` | [TsgcWebAuthnOnAuthenticationSuccessfulEx](../types/TsgcWebAuthnOnAuthenticationSuccessfulEx.md) |
| `OnWebAuthnException` | [TsgcWebAuthnOnExceptionEvent](../types/TsgcWebAuthnOnExceptionEvent.md) |
| `OnWebAuthnHTTPRequest` | [TsgcWebAuthnOnHTTPRequest](../types/TsgcWebAuthnOnHTTPRequest.md) |
| `OnWebAuthnHTTPResponse` | [TsgcWebAuthnOnHTTPResponse](../types/TsgcWebAuthnOnHTTPResponse.md) |
| `OnWebAuthnMetadata` | [TsgcWebAuthnOnMetadata](../types/TsgcWebAuthnOnMetadata.md) |
| `OnWebAuthnRegistrationError` | [TsgcWebAuthnOnRegistrationError](../types/TsgcWebAuthnOnRegistrationError.md) |
| `OnWebAuthnRegistrationOptionsRequest` | [TsgcWebAuthnOnRegistrationOptionsRequest](../types/TsgcWebAuthnOnRegistrationOptionsRequest.md) |
| `OnWebAuthnRegistrationOptionsResponse` | [TsgcWebAuthnOnRegistrationOptionsResponse](../types/TsgcWebAuthnOnRegistrationOptionsResponse.md) |
| `OnWebAuthnRegistrationSuccessful` | [TsgcWebAuthnOnRegistrationSuccessful](../types/TsgcWebAuthnOnRegistrationSuccessful.md) |
| `OnWebAuthnRegistrationValidateCertificate` | [TsgcWebAuthnOnRegistrationValidateCertificate](../types/TsgcWebAuthnOnRegistrationValidateCertificate.md) |
| `OnWebAuthnRegistrationValidateCredentialId` | [TsgcWebAuthnOnRegistrationValidateCredentialId](../types/TsgcWebAuthnOnRegistrationValidateCredentialId.md) |
| `OnWebAuthnUnauthorized` | [TsgcWebAuthnOnUnauthorizedEvent](../types/TsgcWebAuthnOnUnauthorizedEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddCredential(TsgcWebAuthn_CredentialRecord aCredential)` | `void` |
| `void AddCredential(string aJSON)` | `void` |
| `void Dispose()` | `void` |
| `bool DoHTTPRequestAPI(TsgcHTTPRequest aRequest, TsgcHTTPResponse aResponse)` | `bool` |
| `bool DoProcessHTTP(TsgcWSConnection aConnection, List<string> aHeaders)` | `bool` |
| `string GetAuthenticationOptionsResponse(string aPayload)` | `string` |
| `string GetRegistrationOptionsResponse(string aPayload)` | `string` |
| `void GetWebAuthnResponseError(TsgcWSConnection aConnection, ref int aResponseCode, ref string aResponseText, ref List<string> aHeaders)` | `void` |
| `bool IsValidAuthenticationToken(string aToken)` | `bool` |
| `bool IsWebAuthnRequest(List<string> aHeaders)` | `bool` |
| `bool IsWebAuthnTokenValid(TsgcWSConnection aConnection, List<string> aHeaders)` | `bool` |
| `bool IsWebAuthnTokenValid(TsgcWSConnection aConnection, string aToken)` | `bool` |
| `bool IsWebAuthnUnauthorized(TsgcWSConnection aConnection)` | `bool` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `string ValidateAuthenticationOptions(string aPayload)` | `string` |
| `string ValidateRegistrationOptions(string aPayload)` | `string` |

