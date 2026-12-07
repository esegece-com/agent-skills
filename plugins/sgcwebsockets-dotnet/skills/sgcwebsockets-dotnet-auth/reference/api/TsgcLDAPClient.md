# TsgcLDAPClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAuth_LDAP_Client

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcLDAPAuthenticationMode AuthenticationMode { get; set; }` | [TsgcLDAPAuthenticationMode](../types/TsgcLDAPAuthenticationMode.md) |
| `string BaseDN { get; set; }` | `string` |
| `string BindDN { get; set; }` | `string` |
| `int ConnectTimeout { get; set; }` | `int` |
| `string Domain { get; set; }` | `string` |
| `string Host { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `string LastErrorMessage { get; }` | `string` |
| `string LastMatchedDN { get; }` | `string` |
| `int LastResultCode { get; }` | `int` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `int PageSize { get; set; }` | `int` |
| `string Password { get; set; }` | `string` |
| `int Port { get; set; }` | `int` |
| `bool QueueMessages { get; set; }` | `bool` |
| `int ReadTimeout { get; set; }` | `int` |
| `TsgcLDAPSecurity Security { get; set; }` | [TsgcLDAPSecurity](../types/TsgcLDAPSecurity.md) |
| `int SizeLimit { get; set; }` | `int` |
| `TsgcTCPTLS_Options TLSOptions { get; set; }` | [TsgcTCPTLS_Options](../types/TsgcTCPTLS_Options.md) |
| `int TimeLimit { get; set; }` | `int` |
| `string UPNSuffix { get; set; }` | `string` |
| `string UserSearchFilter { get; set; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | `EventHandler` |
| `OnDisconnect` | `EventHandler` |
| `OnError` | [TsgcLDAPErrorEvent](../types/TsgcLDAPErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool Authenticate(string aUser, string aPassword, out string aUserDN)` | `bool` |
| `bool Bind(string aDN, string aPassword)` | `bool` |
| `void Connect()` | `void` |
| `bool Connected()` | `bool` |
| `void Disconnect()` | `void` |
| `void Dispose()` | `void` |
| `int GetUserGroups(string aUserDN, List<string> aGroups, bool aNested)` | `int` |
| `void QueueClear()` | `void` |
| `int Search(string aBaseDN, string aFilter, TsgcLDAPSearchScope aScope, List<string> aAttributes, TsgcLDAPEntries aEntries)` | `int` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `string WhoAmI()` | `string` |

