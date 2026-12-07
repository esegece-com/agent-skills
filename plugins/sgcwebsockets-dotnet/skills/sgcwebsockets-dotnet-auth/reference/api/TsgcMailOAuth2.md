# TsgcMailOAuth2

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAuth_Mail_OAuth2

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

OAuth 2.0 tokens and SASL XOAUTH2 / OAUTHBEARER strings for SMTP, IMAP and POP3 with Microsoft 365 and Gmail.

The **TsgcMailOAuth2** component obtains and refreshes the OAuth 2.0 access tokens needed to send and read mail with **Microsoft 365** (Exchange Online) and **Gmail**, and builds the SASL **XOAUTH2** and **OAUTHBEARER** (RFC 7628) strings used by SMTP, IMAP and POP3. Both providers have disabled basic authentication with a password for most accounts, so a mail client needs OAuth2 to sign in.

The component is transport agnostic, it never talks to the mail server. Use it with Indy `TIdSMTP`, `TIdIMAP4`, `TIdPOP3` or any other mail library which can send a raw SASL command.

### Availability

TsgcMailOAuth2 is included in **sgcWebSockets Enterprise** and in the **sgcAuth** pack. The unit is `sgcAuth_Mail_OAuth2`.

### Microsoft 365 setup

1. In the Azure portal open **Microsoft Entra ID** › **App registrations** › **New registration** and register the application.
2. In **Authentication** add the platform **Mobile and desktop applications** with the loopback redirect URI of **LocalServerOptions** (for example `http://localhost`). For the device code flow enable **Allow public client flows**.
3. In **API permissions** add the delegated permissions for the protocols you use: `SMTP.Send`, `IMAP.AccessAsUser.All`, `POP.AccessAsUser.All`, plus `offline_access`.
4. Copy the **Application (client) ID** to **ClientId**. For a single tenant application copy the **Directory (tenant) ID** to **TenantId**, otherwise keep `common`.
5. SMTP AUTH must be enabled for the mailbox, for example with the Exchange Online PowerShell command `Set-CASMailbox -Identity user@contoso.com -SmtpClientAuthenticationDisabled $false`.

Servers: SMTP `smtp.office365.com:587` (STARTTLS), IMAP `outlook.office365.com:993`, POP3 `outlook.office365.com:995`.

### Gmail setup

1. In the Google Cloud Console create a project and configure the **OAuth consent screen** with the scope `https://mail.google.com/`. While the application is in testing mode, add the accounts which will sign in as test users.
2. In **Credentials** create an **OAuth client ID** of type **Desktop app**.
3. Copy the client ID to **ClientId** and the client secret to **ClientSecret**.
4. Use the authorization code flow with PKCE. Google does not allow the mail scope with the device code flow, **Start** raises an exception for that combination.

Servers: SMTP `smtp.gmail.com:587` (STARTTLS), IMAP `imap.gmail.com:993`, POP3 `pop.gmail.com:995`.

### Flows

- `mofAuthorizationCodePKCE` (default): **Start** opens the browser on the sign in page of the provider and a local HTTP server, configured in **LocalServerOptions**, receives the redirect. The tokens are then requested and **OnTokensChanged** is fired.
- `mofDeviceCode`: for applications without a browser, services or consoles. **Start** fires **OnDeviceCode** with a short user code and a verification URI. Show them to the user, who signs in on any other device. When the sign in is complete **OnTokensChanged** is fired, and if the code expires first **OnError** is fired with `expired_token`. Microsoft 365 only.

With `mopCustom` the endpoints and the scope come from **CustomAuthURL**, **CustomTokenURL**, **CustomDeviceAuthorizationURL** and **CustomScope**.

### Token persistence and OnTokensChanged

The user signs in only once. **OnTokensChanged** is fired every time new tokens are received, after **Start** and after every **Refresh**, with the access token, the refresh token and the UTC expiry time. Save the **RefreshToken** encrypted: it gives access to the mailbox. In the next session assign it to the **RefreshToken** property and call **Refresh**, which is synchronous, to get a new access token without user interaction. Access tokens are short lived (about one hour), refresh before **ExpiresAt**.

The token events can be fired in a secondary thread (the thread of the local HTTP server), synchronize any access to the user interface.

### SASL XOAUTH2 and OAUTHBEARER

**GetXOAuth2** returns the Base64 initial client response of the XOAUTH2 mechanism, `user={user}^Aauth=Bearer {token}^A^A`, supported by Microsoft 365 and Gmail. **GetOAuthBearer** returns the standard OAUTHBEARER response of RFC 7628, `n,a={user},^Ahost={host}^Aport={port}^Aauth=Bearer {token}^A^A`, supported by Gmail. The **Raw** variants return the same strings without Base64 encoding, for libraries which encode them. Send them as:

- SMTP: `AUTH XOAUTH2 {GetXOAuth2}`, success reply 235.
- IMAP: `AUTHENTICATE XOAUTH2 {GetXOAuth2}` or `AUTHENTICATE OAUTHBEARER {GetOAuthBearer}`.
- POP3: `AUTH XOAUTH2`, then the string when the server answers `+`.

The functions `sgcGetXOAuth2`, `sgcGetXOAuth2Raw`, `sgcGetOAuthBearer` and `sgcGetOAuthBearerRaw` of the same unit build the strings from an access token obtained in any other way.

### Example: sending mail with Indy TIdSMTP

The strings are built from the current **AccessToken**. When there is no access token, **GetXOAuth2** and **GetOAuthBearer** raise "There is no access token, call Start or Refresh first.".

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AccessToken { get; }` | `string` | Current access token, read-only. |
| `string ClientId { get; set; }` | `string` | Client ID of the application registered with the provider. |
| `string ClientSecret { get; set; }` | `string` | Client secret of the application, when the provider issued one. |
| `string CustomAuthURL { get; set; }` | `string` | Authorization endpoint used when Provider is mopCustom. |
| `string CustomDeviceAuthorizationURL { get; set; }` | `string` | Device authorization endpoint used when Provider is mopCustom and Flow is mofDeviceCode. |
| `string CustomScope { get; set; }` | `string` | Space separated scopes requested when Provider is mopCustom. |
| `string CustomTokenURL { get; set; }` | `string` | Token endpoint used when Provider is mopCustom. |
| `DateTime ExpiresAt { get; }` | `DateTime` | UTC date and time when the access token expires, 0 when unknown. |
| `TsgcMailOAuth2Flow Flow { get; set; }` | [TsgcMailOAuth2Flow](../types/TsgcMailOAuth2Flow.md) | OAuth2 flow used by Start: authorization code with PKCE or device code. |
| `TsgcHTTPClient_Options HTTPClientOptions { get; set; }` | [TsgcHTTPClient_Options](../types/TsgcHTTPClient_Options.md) | Options of the internal HTTP client which calls the token endpoint. |
| `string LastError { get; }` | `string` | |
| `TsgcHTTPOAuth_LocalServerOptions LocalServerOptions { get; set; }` | [TsgcHTTPOAuth_LocalServerOptions](../types/TsgcHTTPOAuth_LocalServerOptions.md) | Local HTTP server which receives the redirect of the authorization code flow. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `TsgcMailOAuth2Protocols Protocols { get; set; }` | [TsgcMailOAuth2Protocols](../types/TsgcMailOAuth2Protocols.md) | Mail protocols the access token is requested for (Microsoft 365). |
| `TsgcMailOAuth2Provider Provider { get; set; }` | [TsgcMailOAuth2Provider](../types/TsgcMailOAuth2Provider.md) | Mail provider: Microsoft 365, Gmail or a custom OAuth2 server. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `string RefreshToken { get; set; }` | `string` | Refresh token, assign the stored value before calling Refresh. |
| `string TenantId { get; set; }` | `string` | Microsoft Entra tenant used in the Microsoft 365 endpoints. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnDeviceCode` | [TsgcMailOAuth2DeviceCodeEvent](../types/TsgcMailOAuth2DeviceCodeEvent.md) | Fired by the device code flow with the code the user must enter on the verification page. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcMailOAuth2ErrorEvent](../types/TsgcMailOAuth2ErrorEvent.md) | Fired when the provider returns an OAuth2 error or the device code expires. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnTokensChanged` | [TsgcMailOAuth2TokensEvent](../types/TsgcMailOAuth2TokensEvent.md) | Fired when new tokens are received, after Start and after every Refresh. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `string GetAuthURL()` | `string` | Returns the authorization endpoint for the current Provider. |
| `string GetDeviceAuthorizationURL()` | `string` | Returns the device authorization endpoint for the current Provider. |
| `string GetOAuthBearer(string aUser, string aHost, int aPort)` | `string` | Returns the Base64 SASL OAUTHBEARER (RFC 7628) initial response. |
| `string GetOAuthBearerRaw(string aUser, string aHost, int aPort)` | `string` | Returns the SASL OAUTHBEARER initial response without Base64 encoding. |
| `string GetScope()` | `string` | Returns the scope requested for the current Provider and Protocols. |
| `string GetTokenURL()` | `string` | Returns the token endpoint for the current Provider. |
| `string GetXOAuth2(string aUser)` | `string` | Returns the Base64 SASL XOAUTH2 initial response for a user and the current access token. |
| `string GetXOAuth2Raw(string aUser)` | `string` | Returns the SASL XOAUTH2 initial response without Base64 encoding. |
| `void QueueClear()` | `void` | |
| `bool Refresh()` | `bool` | Requests a new access token with the RefreshToken, synchronously. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void Start()` | `void` | Starts the configured flow: opens the browser (PKCE) or requests a device code. |
| `void Stop()` | `void` | Stops a running flow and the local HTTP server. |

## Method details

### GetAuthURL

Returns the authorization endpoint for the current Provider.

```csharp
string GetAuthURL();
```

**Returns:** The authorization endpoint (`String`). (`string`)

**Remarks**

Microsoft 365: `https://login.microsoftonline.com/{TenantId}/oauth2/v2.0/authorize`. Gmail: `https://accounts.google.com/o/oauth2/v2/auth`. Custom: **CustomAuthURL**.

### GetDeviceAuthorizationURL

Returns the device authorization endpoint for the current Provider.

```csharp
string GetDeviceAuthorizationURL();
```

**Returns:** The device authorization endpoint, empty for Gmail (`String`). (`string`)

**Remarks**

Microsoft 365: `https://login.microsoftonline.com/{TenantId}/oauth2/v2.0/devicecode`. Gmail: empty. Custom: **CustomDeviceAuthorizationURL**.

### GetOAuthBearer

Returns the Base64 SASL OAUTHBEARER (RFC 7628) initial response.

```csharp
string GetOAuthBearer(string aUser, string aHost, int aPort);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUser` | `string` | Email address, sent as the authorization identity. Optional. |
| `aHost` | `string` | Host name of the mail server. Optional, omitted when empty. |
| `aPort` | `int` | Port of the mail server. Omitted when 0. |

**Returns:** Base64 of `n,a={aUser},^Ahost={aHost}^Aport={aPort}^Aauth=Bearer {AccessToken}^A^A` (`String`). (`string`)

**Remarks**

The user name is escaped as a SASL name (`,` as `=2C`, `=` as `=3D`). Send it with `AUTHENTICATE OAUTHBEARER` (IMAP) or `AUTH OAUTHBEARER` (SMTP). Gmail supports OAUTHBEARER, Microsoft 365 uses XOAUTH2. Raises an exception when there is no access token.

### GetOAuthBearerRaw

Returns the SASL OAUTHBEARER initial response without Base64 encoding.

```csharp
string GetOAuthBearerRaw(string aUser, string aHost, int aPort);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUser` | `string` | Email address, optional. |
| `aHost` | `string` | Host name of the mail server, optional. |
| `aPort` | `int` | Port of the mail server, omitted when 0. |

**Returns:** The OAUTHBEARER response, where ^A is the character 0x01 (`String`). (`string`)

**Remarks**

For mail libraries which apply the Base64 encoding themselves. Same checks as **GetOAuthBearer**.

### GetScope

Returns the scope requested for the current Provider and Protocols.

```csharp
string GetScope();
```

**Returns:** Space separated scopes (`String`). (`string`)

**Remarks**

Microsoft 365: the scopes of **Protocols** plus `offline_access`. Gmail: `https://mail.google.com/`. Custom: **CustomScope**. Useful to check the permissions to configure in the application registration.

### GetTokenURL

Returns the token endpoint for the current Provider.

```csharp
string GetTokenURL();
```

**Returns:** The token endpoint (`String`). (`string`)

**Remarks**

Microsoft 365: `https://login.microsoftonline.com/{TenantId}/oauth2/v2.0/token`. Gmail: `https://oauth2.googleapis.com/token`. Custom: **CustomTokenURL**.

### GetXOAuth2

Returns the Base64 SASL XOAUTH2 initial response for a user and the current access token.

```csharp
string GetXOAuth2(string aUser);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUser` | `string` | Email address of the mailbox. |

**Returns:** Base64 of `user={aUser}^Aauth=Bearer {AccessToken}^A^A` (`String`). (`string`)

**Remarks**

Send it with `AUTH XOAUTH2` (SMTP, POP3) or `AUTHENTICATE XOAUTH2` (IMAP). Raises an exception when there is no access token, or when a value contains the `^A` (0x01) separator.

### GetXOAuth2Raw

Returns the SASL XOAUTH2 initial response without Base64 encoding.

```csharp
string GetXOAuth2Raw(string aUser);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUser` | `string` | Email address of the mailbox. |

**Returns:** `user={aUser}^Aauth=Bearer {AccessToken}^A^A`, where ^A is the character 0x01 (`String`). (`string`)

**Remarks**

For mail libraries which apply the Base64 encoding themselves. Same checks as **GetXOAuth2**.

### Refresh

Requests a new access token with the RefreshToken, synchronously.

```csharp
bool Refresh();
```

**Returns:** True when new tokens were received (`Boolean`). (`bool`)

**Remarks**

Raises "There is no refresh token, call Start first." when **RefreshToken** is empty. On success **OnTokensChanged** is fired before the method returns. When the server refuses the refresh token (expired or revoked), **OnError** is fired and the result is False: call **Start** so the user signs in again.

### Start

Starts the configured flow: opens the browser (PKCE) or requests a device code.

```csharp
void Start();
```

**Remarks**

Validates the configuration first and raises an exception when **ClientId** is empty, when Gmail is used with the device code flow, when **Protocols** is empty for Microsoft 365, or when a required endpoint is empty. The flow runs asynchronously: the tokens arrive in **OnTokensChanged** and the errors in **OnError**.

### Stop

Stops a running flow and the local HTTP server.

```csharp
void Stop();
```

**Remarks**

Call it when the user cancels the sign in. It is also called when the component is destroyed.

