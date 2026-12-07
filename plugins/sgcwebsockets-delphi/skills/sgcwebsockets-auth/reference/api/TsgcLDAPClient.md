# TsgcLDAPClient

unit: sgcAuth_LDAP_Client
Edition: Enterprise

Add `sgcAuth_LDAP_Client` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

```pascal
oLDAP := TsgcLDAPClient.Create(nil);
oLDAP.Host := 'dc01.contoso.com';
oLDAP.Security := ldapsecLDAPS; // Port changes to 636
oLDAP.TLSOptions.VerifyCertificate := True;
oLDAP.TLSOptions.RootCertFile := 'contoso-root-ca.pem';
oLDAP.BaseDN := 'DC=contoso,DC=com';
oLDAP.Connect;
```

### Active Directory authentication

**Authenticate** validates the credentials of a user with a simple bind. **AuthenticationMode** selects how the user name is turned into the bind name. After every call the connection is bound again with **BindDN** and **Password** (the service account, or an anonymous bind when both are empty), so the connection never stays bound as the user.

**UPN** (`ldapamUPN`): the user signs in with a user principal name such as `john@contoso.com`. When the name has no `@`, **UPNSuffix** is appended.

```pascal
oLDAP.AuthenticationMode := ldapamUPN;
oLDAP.UPNSuffix := 'contoso.com';
if oLDAP.Authenticate('john', vPassword, vUserDN) then // binds as john@contoso.com
  ShowMessage('Welcome ' + vUserDN);
```

**DownLevel** (`ldapamDownLevel`): the classic `DOMAIN\user` logon name. When the name has no `\`, **Domain** is prepended.

```pascal
oLDAP.AuthenticationMode := ldapamDownLevel;
oLDAP.Domain := 'CONTOSO';
if oLDAP.Authenticate('john', vPassword, vUserDN) then // binds as CONTOSO\john
  ShowMessage('Welcome ' + vUserDN);
```

**SearchThenBind** (`ldapamSearchThenBind`, the default): the client binds with the service account (**BindDN**, **Password**), searches **UserSearchFilter** under **BaseDN** and binds with the DN it found. The search must return exactly one entry. This mode works with any directory and lets the user sign in with the `sAMAccountName`, or any attribute you put in the filter.

```pascal
oLDAP.AuthenticationMode := ldapamSearchThenBind;
oLDAP.BindDN := 'CN=svc-ldap,OU=Service Accounts,DC=contoso,DC=com';
oLDAP.Password := vServicePassword;
oLDAP.BaseDN := 'DC=contoso,DC=com';
// default: (&(objectCategory=person)(objectClass=user)(sAMAccountName=%s))
if oLDAP.Authenticate('john', vPassword, vUserDN) then
  ShowMessage('Welcome ' + vUserDN);
```

**DN** (`ldapamDN`): the user name is already the full distinguished name.

```pascal
oLDAP.AuthenticationMode := ldapamDN;
if oLDAP.Authenticate('CN=John Smith,OU=Users,DC=contoso,DC=com', vPassword, vUserDN) then
  ShowMessage('Valid credentials');
```

With UPN and DownLevel, when **BaseDN** is set, the DN of the user entry is searched after the bind and returned in `aUserDN`. Otherwise `aUserDN` returns the bind name.

### Empty passwords are rejected

RFC 4513 section 5.1.2 defines a bind with a name and an empty password as an *unauthenticated bind*, and many servers answer it with success. A login form which forwards an empty password would accept any user name. **Authenticate** and **Bind** refuse a name with an empty password without contacting the server: they return False with **LastResultCode** = 48 (inappropriateAuthentication). An empty DN with an empty password is still an anonymous **Bind**.

### Search with paging

**Search** returns the entries in a **TsgcLDAPEntries** list. When **PageSize** is greater than 0 (500 by default) the client uses the Simple Paged Results control (RFC 2696) and requests the next pages automatically, so searches return more entries than the page limit of the server (1000 in Active Directory). Continuation references and referrals are collected in **Referrals**, they are never followed.

```pascal
oAttributes := TStringList.Create;
oEntries := TsgcLDAPEntries.Create;
try
  oAttributes.Add('cn');
  oAttributes.Add('mail');
  oLDAP.Search('OU=Users,DC=contoso,DC=com', '(&(objectClass=user)(mail=*))',
    ldapscWholeSubtree, oAttributes, oEntries);
  for i := 0 to oEntries.Count - 1 do
  begin
    oAttribute := oEntries[i].Attributes.Find('mail');
    if Assigned(oAttribute) then
      Memo1.Lines.Add(oEntries[i].DN + ': ' + oAttribute.Values.Text);
  end;
finally
  oEntries.Free;
  oAttributes.Free;
end;
```

### Groups

**GetUserGroups** returns the DNs of the groups of a user. Without nesting it reads the `memberOf` attribute of the user entry, which only lists the direct groups. With `aNested` = True it searches under **BaseDN** with the Active Directory matching rule `LDAP_MATCHING_RULE_IN_CHAIN` (`1.2.840.113556.1.4.1941`), which also returns the groups the user belongs to through other groups: `(member:1.2.840.113556.1.4.1941:=<user DN>)`.

```pascal
oGroups := TStringList.Create;
try
  oLDAP.GetUserGroups(vUserDN, oGroups, True);
  vIsAdmin := oGroups.IndexOf('CN=App Admins,OU=Groups,DC=contoso,DC=com') >= 0;
finally
  oGroups.Free;
end;
```

### Escaping helpers against LDAP injection

Never concatenate user input into a filter or a DN. The unit `sgcAuth_LDAP_Classes` declares the escaping functions:

- `sgcLDAPEscapeFilterValue(const aValue: string): string`: escapes `*`, `(`, `)`, `\` and NUL of a filter assertion value (RFC 4515).
- `sgcLDAPEscapeDNValue(const aValue: string): string`: escapes an attribute value used inside a DN (RFC 4514).

**Authenticate** and **GetUserGroups** already escape the values they put in their filters. Use the helpers for your own **Search** calls.

```pascal
vFilter := '(&(objectClass=user)(mail=' + sgcLDAPEscapeFilterValue(edtMail.Text) + '))';
vDN := 'CN=' + sgcLDAPEscapeDNValue(vCommonName) + ',OU=Users,DC=contoso,DC=com';
```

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

```pascal
if not oLDAP.Authenticate(vUser, vPassword, vUserDN) then
begin
  if (oLDAP.LastResultCode = 49) and (Pos('data 775', oLDAP.LastErrorMessage) > 0) then
    Log('Account locked: ' + vUser)
  else
    Log(Format('LDAP login failed (%d %s): %s', [oLDAP.LastResultCode,
      sgcLDAPResultCodeToText(oLDAP.LastResultCode), oLDAP.LastErrorMessage]));
  ShowMessage('Invalid user name or password');
end;
```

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

## Method details

### Connect

Opens the connection and runs the TLS handshake or StartTLS configured in Security.

```pascal
procedure Connect;
```

```cpp
void __fastcall Connect();
```

**Remarks**

Does nothing when the client is already connected. For `ldapsecLDAPS` the TLS handshake starts right away, for `ldapsecStartTLS` the StartTLS operation is sent first. Connect does not bind: call **Bind**, or **Authenticate** which binds by itself. Any failure raises an exception, fires **OnError** and leaves no socket open. **OnConnect** is fired on success.

**Example**

```pascal
oLDAP.Connect;
try
  // operations
finally
  oLDAP.Disconnect;
end;
```

### Disconnect

Sends an Unbind request and closes the connection.

```pascal
procedure Disconnect;
```

```cpp
void __fastcall Disconnect();
```

**Remarks**

The Unbind request is sent on a best effort basis, the socket is closed anyway. **OnDisconnect** is fired when the client was connected.

**Example**

```pascal
oLDAP.Disconnect;
```

### Connected

Returns True when the TCP connection is open.

```pascal
function Connected: Boolean;
```

```cpp
bool __fastcall Connected();
```

**Returns:** True when connected (`Boolean`).

**Remarks**

Every operation raises "LDAP client is not connected." when it is called without a connection.

**Example**

```pascal
if not oLDAP.Connected then
  oLDAP.Connect;
```

### Bind

Simple bind with a DN and a password, returns False when the server refuses it.

```pascal
function Bind(const aDN, aPassword: string): Boolean;
```

```cpp
bool __fastcall Bind(const UnicodeString aDN, const UnicodeString aPassword);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDN` | `const string` | DN, or any name the server accepts for a simple bind (Active Directory also accepts a UPN or DOMAIN\user). Empty for an anonymous bind. |
| `aPassword` | `const string` | Password. Empty only for an anonymous bind. |

**Returns:** True when the bind succeeded (`Boolean`).

**Remarks**

A refused bind returns False and sets **LastResultCode** and **LastErrorMessage**. A non empty `aDN` with an empty password returns False with code 48 without contacting the server, because servers accept it as an unauthenticated bind. An empty DN and an empty password perform an anonymous bind.

**Example**

```pascal
if oLDAP.Bind(oLDAP.BindDN, oLDAP.Password) then
  ShowMessage('Bound as ' + oLDAP.WhoAmI);
```

### Search

Searches the directory and returns the entries, reading all the pages when PageSize is greater than 0.

```pascal
function Search(const aBaseDN, aFilter: string; aScope: TsgcLDAPSearchScope; const aAttributes: TStrings; const aEntries: TsgcLDAPEntries): Integer;
```

```cpp
int __fastcall Search(const UnicodeString aBaseDN, const UnicodeString aFilter, TsgcLDAPSearchScope aScope, TStrings * const aAttributes, TsgcLDAPEntries * const aEntries);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aBaseDN` | `const string` | DN where the search starts. |
| `aFilter` | `const string` | RFC 4515 filter, for example `(&(objectClass=user)(sn=Smith))`. Escape user input with sgcLDAPEscapeFilterValue. |
| `aScope` | `TsgcLDAPSearchScope` | Only the base entry, one level below it, or the whole subtree. |
| `aAttributes` | `const TStrings` | Attributes to return. nil or empty returns all the user attributes, `1.1` returns none. |
| `aEntries` | `const TsgcLDAPEntries` | List which receives the entries. It is cleared first and must be assigned. |

**Returns:** Number of entries returned (`Integer`).

**Remarks**

**TsgcLDAPEntries** owns its **TsgcLDAPEntry** items (`Count`, `Items[]`, `Referrals`). Every entry has a `DN` and `Attributes`, a list of **TsgcLDAPAttribute** with `Name`, `Values` (decoded from UTF-8) and `RawValues[]` (the bytes, for binary attributes such as `objectGUID`). `Attributes.Find(name)` returns nil when the attribute is not present.

**SizeLimit**, **TimeLimit** and **PageSize** apply. Search result references and referrals are added to `aEntries.Referrals` and not followed. A size limit exceeded keeps the entries and sets **LastResultCode** to 4. Any other error returned by the server raises **EsgcLDAPError** ("LDAP search failed: ..."), and an invalid filter raises **EsgcLDAPFilterError** before the request is sent.

**Example**

```pascal
oEntries := TsgcLDAPEntries.Create;
try
  oLDAP.Search('DC=contoso,DC=com', '(objectClass=group)', ldapscWholeSubtree, nil, oEntries);
  for i := 0 to oEntries.Count - 1 do
    Memo1.Lines.Add(oEntries[i].DN);
finally
  oEntries.Free;
end;
```

### WhoAmI

Runs the WhoAmI extended operation (RFC 4532) and returns the identity of the connection.

```pascal
function WhoAmI: string;
```

```cpp
UnicodeString __fastcall WhoAmI();
```

**Returns:** The authorization identity, for example `u:CONTOSO\john` or `dn:CN=John Smith,OU=Users,DC=contoso,DC=com`, empty for an anonymous connection (`string`).

**Remarks**

Useful to check which account the connection is bound with. An error returned by the server raises **EsgcLDAPError**.

**Example**

```pascal
ShowMessage(oLDAP.WhoAmI);
```

### Authenticate

Validates the credentials of a user according to AuthenticationMode and returns the DN of the user.

```pascal
function Authenticate(const aUser, aPassword: string; out aUserDN: string): Boolean;
```

```cpp
bool __fastcall Authenticate(const UnicodeString aUser, const UnicodeString aPassword, UnicodeString &aUserDN);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUser` | `const string` | User name as typed by the user, interpreted according to AuthenticationMode. |
| `aPassword` | `const string` | Password of the user. |
| `aUserDN` | `out string` | DN of the user entry when it could be resolved, otherwise the bind name. |

**Returns:** True when the credentials are valid (`Boolean`).

**Remarks**

Requires a connection. An empty user name returns False with code 49, an empty password returns False with code 48, the server is not contacted in both cases. In the SearchThenBind mode, no entry returns False with code 32 ("User not found.") and more than one entry returns False with code 4 ("More than one entry matches the user."). A service bind refused by the server raises an exception.

After the user bind, the connection is bound again with **BindDN** and **Password**, and **LastResultCode** keeps the result of the user bind. If that service bind fails the connection is closed and **OnError** is fired.

**Example**

```pascal
if oLDAP.Authenticate(edtUser.Text, edtPassword.Text, vUserDN) then
  Login(vUserDN)
else
  ShowMessage('Invalid user name or password');
```

### GetUserGroups

Returns the DNs of the groups of a user, optionally including the nested groups.

```pascal
function GetUserGroups(const aUserDN: string; const aGroups: TStrings; aNested: Boolean): Integer;
```

```cpp
int __fastcall GetUserGroups(const UnicodeString aUserDN, TStrings * const aGroups, bool aNested);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUserDN` | `const string` | DN of the user, for example the one returned by Authenticate. |
| `aGroups` | `const TStrings` | List which receives the group DNs. It is cleared first. |
| `aNested` | `Boolean` | False reads the memberOf attribute (direct groups). True also returns the groups inherited through other groups. |

**Returns:** Number of groups (`Integer`).

**Remarks**

With `aNested` = False the `memberOf` attribute of the user entry is read. It does not include the primary group of the user (Domain Users in Active Directory). With `aNested` = True, **BaseDN** is required and the client searches `(member:1.2.840.113556.1.4.1941:=<user DN>)` in the whole subtree, the LDAP_MATCHING_RULE_IN_CHAIN rule of Active Directory, using **SizeLimit** and **PageSize**. The DN is escaped by the component.

**Example**

```pascal
oGroups := TStringList.Create;
try
  oLDAP.GetUserGroups(vUserDN, oGroups, True);
  Memo1.Lines.Assign(oGroups);
finally
  oGroups.Free;
end;
```

