# TsgcLDAPClient

unit: sgcAuth_LDAP_Client
Edition: Enterprise

Add `sgcAuth_LDAP_Client` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `LastErrorMessage: string (read-only)` | `string` | `__property UnicodeString LastErrorMessage /* read-only */;` | Diagnostic message of the last operation. |
| `LastMatchedDN: string (read-only)` | `string` | `__property UnicodeString LastMatchedDN /* read-only */;` | Matched DN returned by the server with the last result. |
| `LastResultCode: Integer (read-only)` | `Integer` | `__property int LastResultCode /* read-only */;` | Result code of the last operation, 0 is success. |
| `AuthenticationMode: TsgcLDAPAuthenticationMode` | [TsgcLDAPAuthenticationMode](../types/TsgcLDAPAuthenticationMode.md) | `__property TsgcLDAPAuthenticationMode AuthenticationMode;` | How Authenticate turns the user name into a bind name: UPN, DownLevel, SearchThenBind or DN. |
| `BaseDN: string` | `string` | `__property UnicodeString BaseDN;` | DN where the user and group searches start. |
| `BindDN: string` | `string` | `__property UnicodeString BindDN;` | DN of the service account used by SearchThenBind and restored after every Authenticate. |
| `ConnectTimeout: Integer` | `Integer` | `__property int ConnectTimeout;` | Maximum time in milliseconds to open the TCP connection. |
| `Domain: string` | `string` | `__property UnicodeString Domain;` | NetBIOS domain name prepended to user names without a backslash in the DownLevel mode. |
| `Host: string` | `string` | `__property UnicodeString Host;` | Host name or IP address of the LDAP server or domain controller. |
| `PageSize: Integer` | `Integer` | `__property int PageSize;` | Number of entries requested per page with the Simple Paged Results control, 0 disables paging. |
| `Password: string` | `string` | `__property UnicodeString Password;` | Password of the service account BindDN. |
| `Port: Integer` | `Integer` | `__property int Port;` | TCP port of the LDAP server. |
| `ReadTimeout: Integer` | `Integer` | `__property int ReadTimeout;` | Maximum time in milliseconds to wait for a complete response from the server. |
| `Security: TsgcLDAPSecurity` | [TsgcLDAPSecurity](../types/TsgcLDAPSecurity.md) | `__property TsgcLDAPSecurity Security;` | Transport security: none, LDAPS (implicit TLS) or StartTLS. |
| `SizeLimit: Integer` | `Integer` | `__property int SizeLimit;` | Maximum number of entries the server returns for a search, 0 means no limit. |
| `TimeLimit: Integer` | `Integer` | `__property int TimeLimit;` | Maximum time in seconds the server spends on a search, 0 means no limit. |
| `TLSOptions: TsgcTCPTLS_Options` | [TsgcTCPTLS_Options](../types/TsgcTCPTLS_Options.md) | `__property TsgcTCPTLS_Options * TLSOptions;` | TLS configuration: TLS engine, certificate verification, CA file, client certificate, TLS version and engine options. |
| `UPNSuffix: string` | `string` | `__property UnicodeString UPNSuffix;` | Suffix appended to user names without @ in the UPN mode. |
| `UserSearchFilter: string` | `string` | `__property UnicodeString UserSearchFilter;` | Filter used to find the entry of a user, %s is replaced by the escaped user name. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string exposing the sgcWebSockets library version. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnConnect;` | Fired when the connection, including the TLS handshake, is established. |
| `OnDisconnect: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDisconnect;` | Fired when an established connection is closed. |
| `OnError: TsgcLDAPErrorEvent` | [TsgcLDAPErrorEvent](../types/TsgcLDAPErrorEvent.md) | `__property TsgcLDAPErrorEvent OnError;` | Fired with the message of every error raised by a public method. |

## Methods

Delphi

```pascal
procedure Connect;
procedure Disconnect;
function Connected: Boolean;
function Bind(const aDN, aPassword: string): Boolean;
function Search(const aBaseDN, aFilter: string; aScope: TsgcLDAPSearchScope; const aAttributes: TStrings; const aEntries: TsgcLDAPEntries): Integer;
function WhoAmI: string;
function Authenticate(const aUser, aPassword: string; out aUserDN: string): Boolean;
function GetUserGroups(const aUserDN: string; const aGroups: TStrings; aNested: Boolean): Integer;
```

C++Builder

```cpp
void __fastcall Connect();
void __fastcall Disconnect();
bool __fastcall Connected();
bool __fastcall Bind(const UnicodeString aDN, const UnicodeString aPassword);
int __fastcall Search(const UnicodeString aBaseDN, const UnicodeString aFilter, TsgcLDAPSearchScope aScope, TStrings * const aAttributes, TsgcLDAPEntries * const aEntries);
UnicodeString __fastcall WhoAmI();
bool __fastcall Authenticate(const UnicodeString aUser, const UnicodeString aPassword, UnicodeString &aUserDN);
int __fastcall GetUserGroups(const UnicodeString aUserDN, TStrings * const aGroups, bool aNested);
```

| Methods | Description |
| --- | --- |
| `Connect` | Opens the connection and runs the TLS handshake or StartTLS configured in Security. |
| `Disconnect` | Sends an Unbind request and closes the connection. |
| `Connected` | Returns True when the TCP connection is open. |
| `Bind` | Simple bind with a DN and a password, returns False when the server refuses it. |
| `Search` | Searches the directory and returns the entries, reading all the pages when PageSize is greater than 0. |
| `WhoAmI` | Runs the WhoAmI extended operation (RFC 4532) and returns the identity of the connection. |
| `Authenticate` | Validates the credentials of a user according to AuthenticationMode and returns the DN of the user. |
| `GetUserGroups` | Returns the DNs of the groups of a user, optionally including the nested groups. |

