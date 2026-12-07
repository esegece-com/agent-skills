# TsgcLDAPClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAuth_LDAP_Client

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

LDAP v3 and Active Directory client component: authentication, search with paging and group membership.

The **TsgcLDAPClient** component is an LDAP v3 client (RFC 4511, RFC 4513) designed to authenticate users against **Active Directory**, OpenLDAP or any other LDAP directory, search the directory and read the groups of a user. It uses Indy for the transport and the OpenSSL IO handler for TLS.

Only one operation runs at a time, every public method is serialized, so a single instance can be shared by several threads.

### Availability

TsgcLDAPClient is included in **sgcWebSockets Enterprise** and in the **sgcAuth** pack. The unit is `sgcAuth_LDAP_Client`, the protocol types and helper functions are declared in `sgcAuth_LDAP_Classes`.

### Security modes

The **Security** property selects how the connection is protected:

- `ldapsecNone`: plain LDAP on port 389. Passwords travel in clear text, use it only on a trusted network or for tests.
- `ldapsecLDAPS`: implicit TLS, the TLS handshake starts as soon as the TCP connection is open. Selecting it changes **Port** from 389 to 636.
- `ldapsecStartTLS`: the client connects to port 389 and upgrades the connection with the StartTLS extended operation (RFC 4511 section 4.14) before anything else is sent. If the server refuses StartTLS, **Connect** raises an exception and the connection is closed, the client never continues in clear text.

The TLS settings are in **TLSOptions**. **TLSOptions.VerifyCertificate** is **True** by default: the certificate chain of the server is verified by OpenSSL against the CA certificates of **TLSOptions.RootCertFile**, and with the sgcWebSockets Indy library the certificate must also match **Host**. For Active Directory set **RootCertFile** to a PEM file with the root certificate of your enterprise CA. When the handshake fails, the exception message includes the OpenSSL verification error, for example "unable to get local issuer certificate". Only the OpenSSL IO handler is supported.

### Active Directory authentication

**Authenticate** validates the credentials of a user with a simple bind. **AuthenticationMode** selects how the user name is turned into the bind name. After every call the connection is bound again with **BindDN** and **Password** (the service account, or an anonymous bind when both are empty), so the connection never stays bound as the user.

**UPN** (`ldapamUPN`): the user signs in with a user principal name such as `john@contoso.com`. When the name has no `@`, **UPNSuffix** is appended.

**DownLevel** (`ldapamDownLevel`): the classic `DOMAIN\user` logon name. When the name has no `\`, **Domain** is prepended.

**SearchThenBind** (`ldapamSearchThenBind`, the default): the client binds with the service account (**BindDN**, **Password**), searches **UserSearchFilter** under **BaseDN** and binds with the DN it found. The search must return exactly one entry. This mode works with any directory and lets the user sign in with the `sAMAccountName`, or any attribute you put in the filter.

**DN** (`ldapamDN`): the user name is already the full distinguished name.

With UPN and DownLevel, when **BaseDN** is set, the DN of the user entry is searched after the bind and returned in `aUserDN`. Otherwise `aUserDN` returns the bind name.

### Empty passwords are rejected

RFC 4513 section 5.1.2 defines a bind with a name and an empty password as an unauthenticated bind, and many servers answer it with success. A login form which forwards an empty password would accept any user name. **Authenticate** and **Bind** refuse a name with an empty password without contacting the server: they return False with **LastResultCode** = 48 (inappropriateAuthentication). An empty DN with an empty password is still an anonymous **Bind**.

### Search with paging

**Search** returns the entries in a **TsgcLDAPEntries** list. When **PageSize** is greater than 0 (500 by default) the client uses the Simple Paged Results control (RFC 2696) and requests the next pages automatically, so searches return more entries than the page limit of the server (1000 in Active Directory). Continuation references and referrals are collected in **Referrals**, they are never followed.

### Groups

**GetUserGroups** returns the DNs of the groups of a user. Without nesting it reads the `memberOf` attribute of the user entry, which only lists the direct groups. With `aNested` = True it searches under **BaseDN** with the Active Directory matching rule `LDAP_MATCHING_RULE_IN_CHAIN` (`1.2.840.113556.1.4.1941`), which also returns the groups the user belongs to through other groups: `(member:1.2.840.113556.1.4.1941:=<user DN>)`.

### Escaping helpers against LDAP injection

Never concatenate user input into a filter or a DN. The unit `sgcAuth_LDAP_Classes` declares the escaping functions:

- `sgcLDAPEscapeFilterValue(const aValue: string): string`: escapes `*`, `(`, `)`, `\` and NUL of a filter assertion value (RFC 4515).
- `sgcLDAPEscapeDNValue(const aValue: string): string`: escapes an attribute value used inside a DN (RFC 4514).

**Authenticate** and **GetUserGroups** already escape the values they put in their filters. Use the helpers for your own **Search** calls.

### Error handling

A result returned by the server is stored in **LastResultCode**, **LastErrorMessage** (the diagnostic message of the server, or the RFC 4511 name of the code when the server sent none) and **LastMatchedDN**. `sgcLDAPResultCodeToText` converts a code to its name, for example 49 to `invalidCredentials`.

- **Bind** and **Authenticate** return False when the credentials are refused.
- Other server errors, protocol errors, timeouts and TLS failures raise **EsgcLDAPError**, and the **OnError** event is fired with the message. A server side error keeps the connection open, a transport or protocol error closes it.
- An invalid filter raises **EsgcLDAPFilterError**, whose **Position** property is the position of the error in the filter, before anything is sent.

Active Directory returns code 49 for every refused bind and explains the reason in the diagnostic message with a `data` value, for example `80090308: LdapErr: DSID-0C09044E, comment: AcceptSecurityContext error, data 52e, v4563`. The component returns that text unchanged in **LastErrorMessage**, the most common values are:

- `525`: user not found.
- `52e`: invalid credentials (wrong password).
- `530`: logon not permitted at this time. `531`: logon not permitted at this workstation.
- `532`: password expired. `773`: the user must reset the password.
- `533`: account disabled. `701`: account expired. `775`: account locked out.

Do not show these details to the user who is signing in, a generic "invalid user name or password" message does not reveal which accounts exist. Log them for the administrators.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcLDAPAuthenticationMode AuthenticationMode { get; set; }` | [TsgcLDAPAuthenticationMode](../types/TsgcLDAPAuthenticationMode.md) | How Authenticate turns the user name into a bind name: UPN, DownLevel, SearchThenBind or DN. |
| `string BaseDN { get; set; }` | `string` | DN where the user and group searches start. |
| `string BindDN { get; set; }` | `string` | DN of the service account used by SearchThenBind and restored after every Authenticate. |
| `int ConnectTimeout { get; set; }` | `int` | Maximum time in milliseconds to open the TCP connection. |
| `string Domain { get; set; }` | `string` | NetBIOS domain name prepended to user names without a backslash in the DownLevel mode. |
| `string Host { get; set; }` | `string` | Host name or IP address of the LDAP server or domain controller. |
| `string LastError { get; }` | `string` | |
| `string LastErrorMessage { get; }` | `string` | Diagnostic message of the last operation. |
| `string LastMatchedDN { get; }` | `string` | Matched DN returned by the server with the last result. |
| `int LastResultCode { get; }` | `int` | Result code of the last operation, 0 is success. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `int PageSize { get; set; }` | `int` | Number of entries requested per page with the Simple Paged Results control, 0 disables paging. |
| `string Password { get; set; }` | `string` | Password of the service account BindDN. |
| `int Port { get; set; }` | `int` | TCP port of the LDAP server. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `int ReadTimeout { get; set; }` | `int` | Maximum time in milliseconds to wait for a complete response from the server. |
| `TsgcLDAPSecurity Security { get; set; }` | [TsgcLDAPSecurity](../types/TsgcLDAPSecurity.md) | Transport security: none, LDAPS (implicit TLS) or StartTLS. |
| `int SizeLimit { get; set; }` | `int` | Maximum number of entries the server returns for a search, 0 means no limit. |
| `TsgcTCPTLS_Options TLSOptions { get; set; }` | [TsgcTCPTLS_Options](../types/TsgcTCPTLS_Options.md) | TLS configuration: TLS engine, certificate verification, CA file, client certificate, TLS version and engine options. |
| `int TimeLimit { get; set; }` | `int` | Maximum time in seconds the server spends on a search, 0 means no limit. |
| `string UPNSuffix { get; set; }` | `string` | Suffix appended to user names without @ in the UPN mode. |
| `string UserSearchFilter { get; set; }` | `string` | Filter used to find the entry of a user, %s is replaced by the escaped user name. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | `EventHandler` | Fired when the connection, including the TLS handshake, is established. |
| `OnDisconnect` | `EventHandler` | Fired when an established connection is closed. |
| `OnError` | [TsgcLDAPErrorEvent](../types/TsgcLDAPErrorEvent.md) | Fired with the message of every error raised by a public method. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool Authenticate(string aUser, string aPassword, out string aUserDN)` | `bool` | Validates the credentials of a user according to AuthenticationMode and returns the DN of the user. |
| `bool Bind(string aDN, string aPassword)` | `bool` | Simple bind with a DN and a password, returns False when the server refuses it. |
| `void Connect()` | `void` | Opens the connection and runs the TLS handshake or StartTLS configured in Security. |
| `bool Connected()` | `bool` | Returns True when the TCP connection is open. |
| `void Disconnect()` | `void` | Sends an Unbind request and closes the connection. |
| `void Dispose()` | `void` | |
| `int GetUserGroups(string aUserDN, List<string> aGroups, bool aNested)` | `int` | Returns the DNs of the groups of a user, optionally including the nested groups. |
| `void QueueClear()` | `void` | |
| `int Search(string aBaseDN, string aFilter, TsgcLDAPSearchScope aScope, List<string> aAttributes, TsgcLDAPEntries aEntries)` | `int` | Searches the directory and returns the entries, reading all the pages when PageSize is greater than 0. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `string WhoAmI()` | `string` | Runs the WhoAmI extended operation (RFC 4532) and returns the identity of the connection. |

## Method details

### Authenticate

Validates the credentials of a user according to AuthenticationMode and returns the DN of the user.

```csharp
bool Authenticate(string aUser, string aPassword, out string aUserDN);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUser` | `string` | User name as typed by the user, interpreted according to AuthenticationMode. |
| `aPassword` | `string` | Password of the user. |
| `aUserDN` | `out string` | DN of the user entry when it could be resolved, otherwise the bind name. |

**Returns:** True when the credentials are valid (`Boolean`). (`bool`)

**Remarks**

Requires a connection. An empty user name returns False with code 49, an empty password returns False with code 48, the server is not contacted in both cases. In the SearchThenBind mode, no entry returns False with code 32 ("User not found.") and more than one entry returns False with code 4 ("More than one entry matches the user."). A service bind refused by the server raises an exception.

After the user bind, the connection is bound again with **BindDN** and **Password**, and **LastResultCode** keeps the result of the user bind. If that service bind fails the connection is closed and **OnError** is fired.

### Bind

Simple bind with a DN and a password, returns False when the server refuses it.

```csharp
bool Bind(string aDN, string aPassword);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDN` | `string` | DN, or any name the server accepts for a simple bind (Active Directory also accepts a UPN or DOMAIN\user). Empty for an anonymous bind. |
| `aPassword` | `string` | Password. Empty only for an anonymous bind. |

**Returns:** True when the bind succeeded (`Boolean`). (`bool`)

**Remarks**

A refused bind returns False and sets **LastResultCode** and **LastErrorMessage**. A non empty `aDN` with an empty password returns False with code 48 without contacting the server, because servers accept it as an unauthenticated bind. An empty DN and an empty password perform an anonymous bind.

### Connect

Opens the connection and runs the TLS handshake or StartTLS configured in Security.

```csharp
void Connect();
```

**Remarks**

Does nothing when the client is already connected. For `ldapsecLDAPS` the TLS handshake starts right away, for `ldapsecStartTLS` the StartTLS operation is sent first. Connect does not bind: call **Bind**, or **Authenticate** which binds by itself. Any failure raises an exception, fires **OnError** and leaves no socket open. **OnConnect** is fired on success.

### Connected

Returns True when the TCP connection is open.

```csharp
bool Connected();
```

**Returns:** True when connected (`Boolean`). (`bool`)

**Remarks**

Every operation raises "LDAP client is not connected." when it is called without a connection.

### Disconnect

Sends an Unbind request and closes the connection.

```csharp
void Disconnect();
```

**Remarks**

The Unbind request is sent on a best effort basis, the socket is closed anyway. **OnDisconnect** is fired when the client was connected.

### GetUserGroups

Returns the DNs of the groups of a user, optionally including the nested groups.

```csharp
int GetUserGroups(string aUserDN, List<string> aGroups, bool aNested);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUserDN` | `string` | DN of the user, for example the one returned by Authenticate. |
| `aGroups` | `List<string>` | List which receives the group DNs. It is cleared first. |
| `aNested` | `bool` | False reads the memberOf attribute (direct groups). True also returns the groups inherited through other groups. |

**Returns:** Number of groups (`Integer`). (`int`)

**Remarks**

With `aNested` = False the `memberOf` attribute of the user entry is read. It does not include the primary group of the user (Domain Users in Active Directory). With `aNested` = True, **BaseDN** is required and the client searches `(member:1.2.840.113556.1.4.1941:=<user DN>)` in the whole subtree, the LDAP_MATCHING_RULE_IN_CHAIN rule of Active Directory, using **SizeLimit** and **PageSize**. The DN is escaped by the component.

### Search

Searches the directory and returns the entries, reading all the pages when PageSize is greater than 0.

```csharp
int Search(string aBaseDN, string aFilter, TsgcLDAPSearchScope aScope, List<string> aAttributes, TsgcLDAPEntries aEntries);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aBaseDN` | `string` | DN where the search starts. |
| `aFilter` | `string` | RFC 4515 filter, for example `(&(objectClass=user)(sn=Smith))`. Escape user input with sgcLDAPEscapeFilterValue. |
| `aScope` | `TsgcLDAPSearchScope` | Only the base entry, one level below it, or the whole subtree. |
| `aAttributes` | `List<string>` | Attributes to return. nil or empty returns all the user attributes, `1.1` returns none. |
| `aEntries` | `TsgcLDAPEntries` | List which receives the entries. It is cleared first and must be assigned. |

**Returns:** Number of entries returned (`Integer`). (`int`)

**Remarks**

**TsgcLDAPEntries** owns its **TsgcLDAPEntry** items (`Count`, `Items[]`, `Referrals`). Every entry has a `DN` and `Attributes`, a list of **TsgcLDAPAttribute** with `Name`, `Values` (decoded from UTF-8) and `RawValues[]` (the bytes, for binary attributes such as `objectGUID`). `Attributes.Find(name)` returns nil when the attribute is not present.

**SizeLimit**, **TimeLimit** and **PageSize** apply. Search result references and referrals are added to `aEntries.Referrals` and not followed. A size limit exceeded keeps the entries and sets **LastResultCode** to 4. Any other error returned by the server raises **EsgcLDAPError** ("LDAP search failed: ..."), and an invalid filter raises **EsgcLDAPFilterError** before the request is sent.

### WhoAmI

Runs the WhoAmI extended operation (RFC 4532) and returns the identity of the connection.

```csharp
string WhoAmI();
```

**Returns:** The authorization identity, for example `u:CONTOSO\john` or `dn:CN=John Smith,OU=Users,DC=contoso,DC=com`, empty for an anonymous connection (`string`). (`string`)

**Remarks**

Useful to check which account the connection is bound with. An error returned by the server raises **EsgcLDAPError**.

