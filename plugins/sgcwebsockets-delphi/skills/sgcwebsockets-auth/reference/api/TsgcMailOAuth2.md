# TsgcMailOAuth2

unit: sgcAuth_Mail_OAuth2
Edition: Enterprise

Add `sgcAuth_Mail_OAuth2` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

```pascal
uses
  IdSMTP, IdMessage, IdSSLOpenSSL, IdExplicitTLSClientServerBase, sgcAuth_Mail_OAuth2;

procedure TForm1.FormCreate(Sender: TObject);
begin
  oMail := TsgcMailOAuth2.Create(Self);
  oMail.Provider := mopMicrosoft365;
  oMail.Protocols := [mpSMTP];
  oMail.TenantId := 'contoso.onmicrosoft.com';
  oMail.ClientId := '00000000-0000-0000-0000-000000000000';
  oMail.OnTokensChanged := OnMailTokensChanged;
  oMail.OnError := OnMailError;
  // next sessions: reuse the stored refresh token
  oMail.RefreshToken := LoadRefreshToken; // decrypted from your store
  if (oMail.RefreshToken = '') or not oMail.Refresh then
    oMail.Start; // opens the browser, the tokens arrive in OnTokensChanged
end;

procedure TForm1.OnMailTokensChanged(Sender: TObject; const AccessToken,
  RefreshToken: String; const ExpiresAt: TDateTime);
begin
  SaveRefreshToken(RefreshToken); // encrypt it
end;

procedure TForm1.OnMailError(Sender: TObject; const Error, ErrorDescription: String);
begin
  Log('OAuth2 error: ' + Error + ' ' + ErrorDescription);
end;

procedure TForm1.SendMail;
var
  oSMTP: TIdSMTP;
  oSSL: TIdSSLIOHandlerSocketOpenSSL;
  oMessage: TIdMessage;
begin
  oSMTP := TIdSMTP.Create(nil);
  oMessage := TIdMessage.Create(nil);
  try
    oSSL := TIdSSLIOHandlerSocketOpenSSL.Create(oSMTP);
    oSMTP.IOHandler := oSSL;
    oSMTP.Host := 'smtp.office365.com';
    oSMTP.Port := 587;
    oSMTP.UseTLS := utUseExplicitTLS;
    oSMTP.AuthType := satNone;
    oSMTP.Connect; // sends EHLO and STARTTLS
    oSMTP.SendCmd('AUTH XOAUTH2 ' + oMail.GetXOAuth2('user@contoso.com'), 235);
    oMessage.From.Address := 'user@contoso.com';
    oMessage.Recipients.EMailAddresses := 'john@example.com';
    oMessage.Subject := 'Hello';
    oMessage.Body.Text := 'Sent with OAuth2.';
    oSMTP.Send(oMessage);
    oSMTP.Disconnect;
  finally
    oMessage.Free;
    oSMTP.Free;
  end;
end;
```

The strings are built from the current **AccessToken**. When there is no access token, **GetXOAuth2** and **GetOAuthBearer** raise "There is no access token, call Start or Refresh first.".

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `AccessToken: String (read-only)` | `String` | `__property UnicodeString AccessToken /* read-only */;` | Current access token, read-only. |
| `RefreshToken: String` | `String` | `__property UnicodeString RefreshToken;` | Refresh token, assign the stored value before calling Refresh. |
| `ExpiresAt: TDateTime (read-only)` | `TDateTime` | `__property System::TDateTime ExpiresAt /* read-only */;` | UTC date and time when the access token expires, 0 when unknown. |
| `Provider: TsgcMailOAuth2Provider` | [TsgcMailOAuth2Provider](../types/TsgcMailOAuth2Provider.md) | `__property TsgcMailOAuth2Provider Provider;` | Mail provider: Microsoft 365, Gmail or a custom OAuth2 server. |
| `Protocols: TsgcMailOAuth2Protocols` | `TsgcMailOAuth2Protocols` | `__property TsgcMailOAuth2Protocols Protocols;` | Mail protocols the access token is requested for (Microsoft 365). |
| `Flow: TsgcMailOAuth2Flow` | [TsgcMailOAuth2Flow](../types/TsgcMailOAuth2Flow.md) | `__property TsgcMailOAuth2Flow Flow;` | OAuth2 flow used by Start: authorization code with PKCE or device code. |
| `TenantId: String` | `String` | `__property UnicodeString TenantId;` | Microsoft Entra tenant used in the Microsoft 365 endpoints. |
| `ClientId: String` | `String` | `__property UnicodeString ClientId;` | Client ID of the application registered with the provider. |
| `ClientSecret: String` | `String` | `__property UnicodeString ClientSecret;` | Client secret of the application, when the provider issued one. |
| `CustomAuthURL: String` | `String` | `__property UnicodeString CustomAuthURL;` | Authorization endpoint used when Provider is mopCustom. |
| `CustomTokenURL: String` | `String` | `__property UnicodeString CustomTokenURL;` | Token endpoint used when Provider is mopCustom. |
| `CustomDeviceAuthorizationURL: String` | `String` | `__property UnicodeString CustomDeviceAuthorizationURL;` | Device authorization endpoint used when Provider is mopCustom and Flow is mofDeviceCode. |
| `CustomScope: String` | `String` | `__property UnicodeString CustomScope;` | Space separated scopes requested when Provider is mopCustom. |
| `LocalServerOptions: TsgcHTTPOAuth_LocalServerOptions` | [TsgcHTTPOAuth_LocalServerOptions](../types/TsgcHTTPOAuth_LocalServerOptions.md) | `__property TsgcHTTPOAuth_LocalServerOptions * LocalServerOptions;` | Local HTTP server which receives the redirect of the authorization code flow. |
| `HTTPClientOptions: TsgcHTTPClient_Options` | [TsgcHTTPClient_Options](../types/TsgcHTTPClient_Options.md) | `__property TsgcHTTPClient_Options * HTTPClientOptions;` | Options of the internal HTTP client which calls the token endpoint. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string exposing the sgcWebSockets library version. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnTokensChanged: TsgcMailOAuth2TokensEvent` | [TsgcMailOAuth2TokensEvent](../types/TsgcMailOAuth2TokensEvent.md) | `__property TsgcMailOAuth2TokensEvent OnTokensChanged;` | Fired when new tokens are received, after Start and after every Refresh. |
| `OnDeviceCode: TsgcMailOAuth2DeviceCodeEvent` | [TsgcMailOAuth2DeviceCodeEvent](../types/TsgcMailOAuth2DeviceCodeEvent.md) | `__property TsgcMailOAuth2DeviceCodeEvent OnDeviceCode;` | Fired by the device code flow with the code the user must enter on the verification page. |
| `OnError: TsgcMailOAuth2ErrorEvent` | [TsgcMailOAuth2ErrorEvent](../types/TsgcMailOAuth2ErrorEvent.md) | `__property TsgcMailOAuth2ErrorEvent OnError;` | Fired when the provider returns an OAuth2 error or the device code expires. |

## Methods

Delphi

```pascal
procedure Start;
procedure Stop;
function Refresh: Boolean;
function GetScope: String;
function GetAuthURL: String;
function GetTokenURL: String;
function GetDeviceAuthorizationURL: String;
function GetXOAuth2Raw(const aUser: String): String;
function GetXOAuth2(const aUser: String): String;
function GetOAuthBearerRaw(const aUser, aHost: String; aPort: Integer): String;
function GetOAuthBearer(const aUser, aHost: String; aPort: Integer): String;
```

C++Builder

```cpp
void __fastcall Start();
void __fastcall Stop();
bool __fastcall Refresh();
UnicodeString __fastcall GetScope();
UnicodeString __fastcall GetAuthURL();
UnicodeString __fastcall GetTokenURL();
UnicodeString __fastcall GetDeviceAuthorizationURL();
UnicodeString __fastcall GetXOAuth2Raw(const UnicodeString aUser);
UnicodeString __fastcall GetXOAuth2(const UnicodeString aUser);
UnicodeString __fastcall GetOAuthBearerRaw(const UnicodeString aUser, const UnicodeString aHost, int aPort);
UnicodeString __fastcall GetOAuthBearer(const UnicodeString aUser, const UnicodeString aHost, int aPort);
```

| Methods | Description |
| --- | --- |
| `Start` | Starts the configured flow: opens the browser (PKCE) or requests a device code. |
| `Stop` | Stops a running flow and the local HTTP server. |
| `Refresh` | Requests a new access token with the RefreshToken, synchronously. |
| `GetScope` | Returns the scope requested for the current Provider and Protocols. |
| `GetAuthURL` | Returns the authorization endpoint for the current Provider. |
| `GetTokenURL` | Returns the token endpoint for the current Provider. |
| `GetDeviceAuthorizationURL` | Returns the device authorization endpoint for the current Provider. |
| `GetXOAuth2Raw` | Returns the SASL XOAUTH2 initial response without Base64 encoding. |
| `GetXOAuth2` | Returns the Base64 SASL XOAUTH2 initial response for a user and the current access token. |
| `GetOAuthBearerRaw` | Returns the SASL OAUTHBEARER initial response without Base64 encoding. |
| `GetOAuthBearer` | Returns the Base64 SASL OAUTHBEARER (RFC 7628) initial response. |

## Method details

### Start

Starts the configured flow: opens the browser (PKCE) or requests a device code.

```pascal
procedure Start;
```

```cpp
void __fastcall Start();
```

**Remarks**

Validates the configuration first and raises an exception when **ClientId** is empty, when Gmail is used with the device code flow, when **Protocols** is empty for Microsoft 365, or when a required endpoint is empty. The flow runs asynchronously: the tokens arrive in **OnTokensChanged** and the errors in **OnError**.

**Example**

```pascal
oMail.Start;
```

### Stop

Stops a running flow and the local HTTP server.

```pascal
procedure Stop;
```

```cpp
void __fastcall Stop();
```

**Remarks**

Call it when the user cancels the sign in. It is also called when the component is destroyed.

**Example**

```pascal
oMail.Stop;
```

### Refresh

Requests a new access token with the RefreshToken, synchronously.

```pascal
function Refresh: Boolean;
```

```cpp
bool __fastcall Refresh();
```

**Returns:** True when new tokens were received (`Boolean`).

**Remarks**

Raises "There is no refresh token, call Start first." when **RefreshToken** is empty. On success **OnTokensChanged** is fired before the method returns. When the server refuses the refresh token (expired or revoked), **OnError** is fired and the result is False: call **Start** so the user signs in again.

**Example**

```pascal
oMail.RefreshToken := LoadRefreshToken;
if not oMail.Refresh then
  oMail.Start;
```

### GetScope

Returns the scope requested for the current Provider and Protocols.

```pascal
function GetScope: String;
```

```cpp
UnicodeString __fastcall GetScope();
```

**Returns:** Space separated scopes (`String`).

**Remarks**

Microsoft 365: the scopes of **Protocols** plus `offline_access`. Gmail: `https://mail.google.com/`. Custom: **CustomScope**. Useful to check the permissions to configure in the application registration.

**Example**

```pascal
ShowMessage(oMail.GetScope);
```

### GetAuthURL

Returns the authorization endpoint for the current Provider.

```pascal
function GetAuthURL: String;
```

```cpp
UnicodeString __fastcall GetAuthURL();
```

**Returns:** The authorization endpoint (`String`).

**Remarks**

Microsoft 365: `https://login.microsoftonline.com/{TenantId}/oauth2/v2.0/authorize`. Gmail: `https://accounts.google.com/o/oauth2/v2/auth`. Custom: **CustomAuthURL**.

**Example**

```pascal
ShowMessage(oMail.GetAuthURL);
```

### GetTokenURL

Returns the token endpoint for the current Provider.

```pascal
function GetTokenURL: String;
```

```cpp
UnicodeString __fastcall GetTokenURL();
```

**Returns:** The token endpoint (`String`).

**Remarks**

Microsoft 365: `https://login.microsoftonline.com/{TenantId}/oauth2/v2.0/token`. Gmail: `https://oauth2.googleapis.com/token`. Custom: **CustomTokenURL**.

**Example**

```pascal
ShowMessage(oMail.GetTokenURL);
```

### GetDeviceAuthorizationURL

Returns the device authorization endpoint for the current Provider.

```pascal
function GetDeviceAuthorizationURL: String;
```

```cpp
UnicodeString __fastcall GetDeviceAuthorizationURL();
```

**Returns:** The device authorization endpoint, empty for Gmail (`String`).

**Remarks**

Microsoft 365: `https://login.microsoftonline.com/{TenantId}/oauth2/v2.0/devicecode`. Gmail: empty. Custom: **CustomDeviceAuthorizationURL**.

**Example**

```pascal
ShowMessage(oMail.GetDeviceAuthorizationURL);
```

### GetXOAuth2Raw

Returns the SASL XOAUTH2 initial response without Base64 encoding.

```pascal
function GetXOAuth2Raw(const aUser: String): String;
```

```cpp
UnicodeString __fastcall GetXOAuth2Raw(const UnicodeString aUser);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUser` | `const String` | Email address of the mailbox. |

**Returns:** `user={aUser}^Aauth=Bearer {AccessToken}^A^A`, where ^A is the character 0x01 (`String`).

**Remarks**

For mail libraries which apply the Base64 encoding themselves. Same checks as **GetXOAuth2**.

**Example**

```pascal
vRaw := oMail.GetXOAuth2Raw('user@contoso.com');
```

### GetXOAuth2

Returns the Base64 SASL XOAUTH2 initial response for a user and the current access token.

```pascal
function GetXOAuth2(const aUser: String): String;
```

```cpp
UnicodeString __fastcall GetXOAuth2(const UnicodeString aUser);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUser` | `const String` | Email address of the mailbox. |

**Returns:** Base64 of `user={aUser}^Aauth=Bearer {AccessToken}^A^A` (`String`).

**Remarks**

Send it with `AUTH XOAUTH2` (SMTP, POP3) or `AUTHENTICATE XOAUTH2` (IMAP). Raises an exception when there is no access token, or when a value contains the `^A` (0x01) separator.

**Example**

```pascal
oSMTP.SendCmd('AUTH XOAUTH2 ' + oMail.GetXOAuth2('user@contoso.com'), 235);
```

### GetOAuthBearerRaw

Returns the SASL OAUTHBEARER initial response without Base64 encoding.

```pascal
function GetOAuthBearerRaw(const aUser, aHost: String; aPort: Integer): String;
```

```cpp
UnicodeString __fastcall GetOAuthBearerRaw(const UnicodeString aUser, const UnicodeString aHost, int aPort);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUser` | `const String` | Email address, optional. |
| `aHost` | `const String` | Host name of the mail server, optional. |
| `aPort` | `Integer` | Port of the mail server, omitted when 0. |

**Returns:** The OAUTHBEARER response, where ^A is the character 0x01 (`String`).

**Remarks**

For mail libraries which apply the Base64 encoding themselves. Same checks as **GetOAuthBearer**.

**Example**

```pascal
vRaw := oMail.GetOAuthBearerRaw('user@gmail.com', 'imap.gmail.com', 993);
```

### GetOAuthBearer

Returns the Base64 SASL OAUTHBEARER (RFC 7628) initial response.

```pascal
function GetOAuthBearer(const aUser, aHost: String; aPort: Integer): String;
```

```cpp
UnicodeString __fastcall GetOAuthBearer(const UnicodeString aUser, const UnicodeString aHost, int aPort);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUser` | `const String` | Email address, sent as the authorization identity. Optional. |
| `aHost` | `const String` | Host name of the mail server. Optional, omitted when empty. |
| `aPort` | `Integer` | Port of the mail server. Omitted when 0. |

**Returns:** Base64 of `n,a={aUser},^Ahost={aHost}^Aport={aPort}^Aauth=Bearer {AccessToken}^A^A` (`String`).

**Remarks**

The user name is escaped as a SASL name (`,` as `=2C`, `=` as `=3D`). Send it with `AUTHENTICATE OAUTHBEARER` (IMAP) or `AUTH OAUTHBEARER` (SMTP). Gmail supports OAUTHBEARER, Microsoft 365 uses XOAUTH2. Raises an exception when there is no access token.

**Example**

```pascal
vAuth := oMail.GetOAuthBearer('user@gmail.com', 'imap.gmail.com', 993);
// IMAP command: AUTHENTICATE OAUTHBEARER + vAuth
```

