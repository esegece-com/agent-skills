# TsgcHTTPServer_Users

unit: sgcHTTP_REST_Server_Users
Edition: Professional

Add `sgcHTTP_REST_Server_Users` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

User store component that keeps usernames, salted password hashes and roles, and resolves the credentials of any sgcWebSockets HTTP server assigned to its Authentication.Users property.

TsgcHTTPServer_Users is a stand-alone user store. It holds a list of accounts, each one with an Id, a username, a password hash, a per-account random salt, a comma separated list of roles, an enabled flag, the creation and last login timestamps and a free metadata field, and it answers one question: are these credentials valid, and what roles does this account hold. It does not listen on a socket and it does not parse HTTP.

Assign it to the `Authentication.Users` property of a server, for example TsgcHTTPRESTServer, and the built-in HTTP Basic gate resolves every incoming credential against this store by itself. No `OnAuthentication` handler is required. The same `Authentication.Users` property is published by the other sgcWebSockets HTTP servers, such as TsgcHTTPServer and TsgcWebSocketHTTPServer, so a single store can serve several endpoints.

Passwords are never kept in clear text. Every account gets its own random salt, the password is hashed with SHA-512 (or SHA-256) over the configured number of iterations, and the candidate hash is compared in constant time so a wrong password cannot be discovered by timing the answer.

Follow the steps below to configure this component:

**1.** Drop a TsgcHTTPServer_Users component in the form.

**2.** Choose where the accounts live with Storage. Leave `StorageType = ustMemory` for a store that lives only while the application runs, set `ustFile` and a `FileName` to persist it to disk, or set `ustCustom` to keep the accounts in your own database.

**3.** Optionally protect the file at rest with `Storage.EncryptAtRest` and `Storage.EncryptionKey`, and tune Hashing: the `Algorithm`, the number of `Iterations` and the optional pepper in `Hashing.Salt`.

**4.** Create the accounts with AddUser and grant permissions with AddRole.

oUsers.AddUser('admin', 'secret', 'admin,reader');

**5.** Assign the store to the server and enable authentication.

oServer.Authentication.Users := oUsers; oServer.Authentication.Enabled := True; oServer.Active := True;

* The server resolves an incoming HTTP Basic credential in a fixed order: the `Authentication.AuthUsers` list first, so an existing deployment behaves exactly as it did, then this user store, and finally the `OnAuthentication` event, which stays the last word.

* A disabled account is rejected by the store itself, so nothing has to be checked again in the server.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` | Master switch of the user store; when False, ValidateCredentials rejects every credential without touching the accounts. |
| `Storage: TsgcUserStorage` | [TsgcUserStorage](../types/TsgcUserStorage.md) | `__property TsgcUserStorage * Storage;` | Selects where the accounts live (memory, file or your own code) and how and when they are persisted. |
| `Hashing: TsgcUserHashing` | [TsgcUserHashing](../types/TsgcUserHashing.md) | `__property TsgcUserHashing * Hashing;` | Password hash settings: algorithm, iteration count and the optional pepper mixed into every hash. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnLoadUsers: TsgcUserOnLoadUsers` | [TsgcUserOnLoadUsers](../types/TsgcUserOnLoadUsers.md) | `__property TsgcUserOnLoadUsers OnLoadUsers;` | Fires when a custom store is asked to load, so the application can supply the serialized accounts. |
| `OnSaveUsers: TsgcUserOnSaveUsers` | [TsgcUserOnSaveUsers](../types/TsgcUserOnSaveUsers.md) | `__property TsgcUserOnSaveUsers OnSaveUsers;` | Fires when a custom store is asked to save, so the application can persist the serialized accounts. |
| `OnValidateCredentials: TsgcUserOnValidateCredentials` | [TsgcUserOnValidateCredentials](../types/TsgcUserOnValidateCredentials.md) | `__property TsgcUserOnValidateCredentials OnValidateCredentials;` | Fires on a custom store so the application validates the username and password itself. |
| `OnFindUser: TsgcUserOnFindUser` | [TsgcUserOnFindUser](../types/TsgcUserOnFindUser.md) | `__property TsgcUserOnFindUser OnFindUser;` | Fires when an account is not found in the internal list, so the application can supply the record. |
| `OnException: TsgcUserOnException` | [TsgcUserOnException](../types/TsgcUserOnException.md) | `__property TsgcUserOnException OnException;` | Fires when persisting the store raises an exception, so the failure is not lost. |

## Methods

Delphi

```pascal
function AddUser(const aUsername, aPassword: string; const aRoles: string = ''; const aMetadata: string = ''): string;
function DeleteUser(const aUsername: string): Boolean;
function FindUser(const aUsername: string; var aUser: TsgcUserInfo): Boolean;
function ValidateCredentials(const aUsername, aPassword: string): Boolean;
function SetPassword(const aUsername, aPassword: string): Boolean;
function EnableUser(const aUsername: string; aEnabled: Boolean): Boolean;
function UserExists(const aUsername: string): Boolean;
function Count: Integer;
function GetUserCount: Integer;
function GetUserByIndex(aIndex: Integer; var aUser: TsgcUserInfo): Boolean;
procedure GetUsernames(aList: TStrings);
function AddRole(const aUsername, aRole: string): Boolean;
function RemoveRole(const aUsername, aRole: string): Boolean;
function UserHasRole(const aUsername, aRole: string): Boolean;
function GetUserRoles(const aUsername: string): string;
procedure LoadUsers;
procedure SaveUsers;
procedure SaveToFile(const aFileName: string = '');
procedure LoadFromFile(const aFileName: string = '');
procedure ExportUsers(aStream: TStream);
procedure ImportUsers(aStream: TStream);
procedure Clear;
```

C++Builder

```cpp
UnicodeString __fastcall AddUser(const UnicodeString aUsername, const UnicodeString aPassword, const UnicodeString aRoles = '', const UnicodeString aMetadata = '');
bool __fastcall DeleteUser(const UnicodeString aUsername);
bool __fastcall FindUser(const UnicodeString aUsername, TsgcUserInfo &aUser);
bool __fastcall ValidateCredentials(const UnicodeString aUsername, const UnicodeString aPassword);
bool __fastcall SetPassword(const UnicodeString aUsername, const UnicodeString aPassword);
bool __fastcall EnableUser(const UnicodeString aUsername, bool aEnabled);
bool __fastcall UserExists(const UnicodeString aUsername);
int __fastcall Count();
int __fastcall GetUserCount();
bool __fastcall GetUserByIndex(int aIndex, TsgcUserInfo &aUser);
void __fastcall GetUsernames(TStrings * aList);
bool __fastcall AddRole(const UnicodeString aUsername, const UnicodeString aRole);
bool __fastcall RemoveRole(const UnicodeString aUsername, const UnicodeString aRole);
bool __fastcall UserHasRole(const UnicodeString aUsername, const UnicodeString aRole);
UnicodeString __fastcall GetUserRoles(const UnicodeString aUsername);
void __fastcall LoadUsers();
void __fastcall SaveUsers();
void __fastcall SaveToFile(const UnicodeString aFileName = '');
void __fastcall LoadFromFile(const UnicodeString aFileName = '');
void __fastcall ExportUsers(TStream * aStream);
void __fastcall ImportUsers(TStream * aStream);
void __fastcall Clear();
```

| Methods | Description |
| --- | --- |
| `AddUser` | Creates an account with a hashed password and optional roles, and returns the generated user Id. |
| `DeleteUser` | Removes an account from the store and persists the change. |
| `FindUser` | Reads the stored record of an account into a TsgcUserInfo variable. |
| `ValidateCredentials` | Checks a username and password against the store and stamps LastLoginAt when they match. |
| `SetPassword` | Replaces the password of an account, generating a new per-user salt. |
| `EnableUser` | Enables or disables an account without deleting it. |
| `UserExists` | Returns True when the store holds an account with the given username. |
| `AddRole` | Grants a role to an account. |
| `RemoveRole` | Revokes a role from an account. |
| `UserHasRole` | Returns True when an enabled account holds the given role. |
| `GetUserRoles` | Returns the comma-separated role list of an account. |
| `LoadUsers` | Loads the accounts from the configured storage, file or custom. |
| `SaveUsers` | Writes the accounts to the configured storage, file or custom. |
| `SaveToFile` | Writes the accounts to a file, encrypting them when Storage.EncryptAtRest is enabled. |
| `LoadFromFile` | Reads the accounts from a file previously written by SaveToFile or ExportUsers. |
| `Clear` | Removes every account from the in-memory store. |

## Method details

### AddUser

Creates an account with a hashed password and optional roles, and returns the generated user Id.

```pascal
function AddUser(const aUsername, aPassword: string; const aRoles: string = ''; const aMetadata: string = ''): string;
```

```cpp
UnicodeString __fastcall AddUser(const UnicodeString aUsername, const UnicodeString aPassword, const UnicodeString aRoles = '', const UnicodeString aMetadata = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUsername` | `const String` | Name of the account. It is trimmed before use and matched case-insensitively, so `Admin` and `admin` are the same account. |
| `aPassword` | `const String` | Clear-text password. It is never stored: a random salt is generated for this account and only the resulting hash is kept. |
| `aRoles` | `const String` | Optional comma-separated list of roles, for example `admin,reader`. A single `*` matches every role. Empty by default. |
| `aMetadata` | `const String` | Optional free-form string stored alongside the account, for an e-mail address, a tenant id or anything else your application needs. Empty by default. |

**Remarks**

AddUser returns the Id generated for the new account, a lowercase GUID without braces. It returns an empty string when the username is blank once trimmed, or when an account with that username already exists; the existing account is left untouched in that case, so AddUser never overwrites a password by accident. Use SetPassword to change the password of an account that already exists.

The account is created enabled, with `CreatedAt` set to the current date and time and `LastLoginAt` left at zero. The password is hashed with the salt of this account and the settings in Hashing, so it is never written down in clear text. Once the account has been added the store is persisted according to Storage: written to the file for `ustFile`, or handed to OnSaveUsers for `ustCustom`. A failure while persisting is reported through OnException and does not abort the call.

**Example**

```pascal
var
  vId: string;
begin
  vId := oUsers.AddUser('admin', 'secret', 'admin,reader', 'admin@company.com');
  if vId = '' then
    ShowMessage('the user already exists or the name is blank')
  else
    ShowMessage('user created with id ' + vId);
end;
```

```cpp
UnicodeString vId = oUsers->AddUser("admin", "secret", "admin,reader",
  "admin@company.com");
if (vId == "")
  ShowMessage("the user already exists or the name is blank");
else
  ShowMessage("user created with id " + vId);
```

### DeleteUser

Removes an account from the store and persists the change.

```pascal
function DeleteUser(const aUsername: string): Boolean;
```

```cpp
bool __fastcall DeleteUser(const UnicodeString aUsername);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUsername` | `const String` | Name of the account to remove. Trimmed and matched case-insensitively. |

**Remarks**

DeleteUser removes the account from the store and returns `True`. It returns `False` when no account with that username is held, which makes it safe to call without checking UserExists first.

Only the internal list is searched, so an account that exists solely because OnFindUser supplies it cannot be deleted here; remove it from your own store instead. When the account is removed the store is persisted according to Storage. Use EnableUser instead when you want to keep the record, the roles and the metadata but block the account from logging in.

**Example**

```pascal
if oUsers.DeleteUser('admin') then
  ShowMessage('user deleted')
else
  ShowMessage('user not found');
```

```cpp
if (oUsers->DeleteUser("admin"))
  ShowMessage("user deleted");
else
  ShowMessage("user not found");
```

### FindUser

Reads the stored record of an account into a TsgcUserInfo variable.

```pascal
function FindUser(const aUsername: string; var aUser: TsgcUserInfo): Boolean;
```

```cpp
bool __fastcall FindUser(const UnicodeString aUsername, TsgcUserInfo &aUser);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUsername` | `const String` | Name of the account to read. Trimmed and matched case-insensitively. |
| `aUser` | `var TsgcUserInfo` | Receives the record of the account. It is initialized before the search, so it is always safe to read even when the function returns `False`. |

**Remarks**

FindUser fills `aUser` with the stored record and returns `True`. The record carries `Id`, `Username`, `PasswordHash`, `Salt`, `Roles`, `Enabled`, `CreatedAt`, `LastLoginAt` and `Metadata`.

When the username is not in the internal list the OnFindUser event is raised so the application can supply the record from its own store. That fallback is what makes UserExists, UserHasRole, GetUserRoles and ValidateCredentials see accounts that this component never stored.

This is the administrative read path and it returns the record exactly as stored, credential fields included. Do not feed its result straight into a page, a log or a REST response. Use `GetUserByIndex`, which blanks `PasswordHash` and `Salt` before returning, or `GetUsernames` when all you need is the list of account names.

The record is also a snapshot taken under the internal lock and released, so it describes the account as it was when the call was made.

**Example**

```pascal
var
  oUser: TsgcUserInfo;
begin
  if oUsers.FindUser('admin', oUser) then
    ShowMessage(oUser.Username + ' roles: ' + oUser.Roles);
end;
```

```cpp
TsgcUserInfo oUser;
if (oUsers->FindUser("admin", oUser))
  ShowMessage(oUser.Username + " roles: " + oUser.Roles);
```

### ValidateCredentials

Checks a username and password against the store and stamps LastLoginAt when they match.

```pascal
function ValidateCredentials(const aUsername, aPassword: string): Boolean;
```

```cpp
bool __fastcall ValidateCredentials(const UnicodeString aUsername, const UnicodeString aPassword);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUsername` | `const String` | Name of the account. Trimmed and matched case-insensitively. |
| `aPassword` | `const String` | Clear-text password supplied by the client, hashed with the salt of the account before it is compared. |

**Remarks**

ValidateCredentials is the method the HTTP Basic gate calls when this component is assigned to `Authentication.Users` of a server. The server resolves a credential in a fixed order: the `Authentication.AuthUsers` list first, then this store, and finally the `OnAuthentication` event, which stays the last word.

The function returns `False` immediately when Enabled is `False`, and also when the username is blank once trimmed. When `Storage.StorageType` is `ustCustom` and OnValidateCredentials is assigned, that event is authoritative: whatever it leaves in `Valid` is returned and the internal list is never consulted, so the credentials of a custom store never reach the component.

Otherwise the account is looked up through FindUser. A missing account, a disabled account and an account with an empty hash are all rejected. The candidate password is then hashed with the salt of that account and the settings in Hashing, and the two hashes are compared in constant time so the answer cannot be narrowed down by timing it.

On success the `LastLoginAt` field of the account is stamped with the current date and time. That write happens in memory only, it is not persisted on its own, so a store that has not been saved since keeps the previous timestamp on disk.

**Example**

```pascal
if oUsers.ValidateCredentials('admin', 'secret') then
  ShowMessage('credentials accepted')
else
  ShowMessage('credentials rejected');
```

```cpp
if (oUsers->ValidateCredentials("admin", "secret"))
  ShowMessage("credentials accepted");
else
  ShowMessage("credentials rejected");
```

### SetPassword

Replaces the password of an account, generating a new per-user salt.

```pascal
function SetPassword(const aUsername, aPassword: string): Boolean;
```

```cpp
bool __fastcall SetPassword(const UnicodeString aUsername, const UnicodeString aPassword);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUsername` | `const String` | Name of the account whose password is replaced. Trimmed and matched case-insensitively. |
| `aPassword` | `const String` | New clear-text password. Only the resulting hash is stored. |

**Remarks**

SetPassword generates a brand new random salt for the account and rehashes the password with it, so the same password set twice never produces the same stored hash. It returns `False` when the account is not in the internal list, in which case nothing is changed.

It is also the way to rehash an account after changing Hashing. Changing the algorithm, the iteration count or the pepper invalidates every hash already stored, and calling SetPassword for each account with the new settings in place is what brings the store back in line.

When the password is replaced the store is persisted according to Storage.

**Example**

```pascal
if oUsers.SetPassword('admin', 'new-secret') then
  oUsers.SaveUsers;
```

```cpp
if (oUsers->SetPassword("admin", "new-secret"))
  oUsers->SaveUsers();
```

### EnableUser

Enables or disables an account without deleting it.

```pascal
function EnableUser(const aUsername: string; aEnabled: Boolean): Boolean;
```

```cpp
bool __fastcall EnableUser(const UnicodeString aUsername, bool aEnabled);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUsername` | `const String` | Name of the account. Trimmed and matched case-insensitively. |
| `aEnabled` | `Boolean` | `True` to let the account log in again, `False` to block it while keeping the record. |

**Remarks**

EnableUser flips the `Enabled` field of the account and returns `True`. It returns `False` when the account is not in the internal list.

A disabled account keeps its Id, its password hash, its roles, its metadata and its timestamps, but ValidateCredentials rejects it and UserHasRole answers `False` for every role. It is still visible to FindUser, UserExists and GetUserRoles, which is what lets an administration page list it and switch it back on.

Use this instead of DeleteUser when the account must stop working but the record has to survive, for auditing or for a later reinstatement. The change is persisted according to Storage.

**Example**

```pascal
// block the account without losing the record
if oUsers.EnableUser('admin', False) then
  ShowMessage('account disabled');
```

```cpp
// block the account without losing the record
if (oUsers->EnableUser("admin", false))
  ShowMessage("account disabled");
```

### UserExists

Returns True when the store holds an account with the given username.

```pascal
function UserExists(const aUsername: string): Boolean;
```

```cpp
bool __fastcall UserExists(const UnicodeString aUsername);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUsername` | `const String` | Name of the account to look for. Trimmed and matched case-insensitively. |

**Remarks**

UserExists is built on FindUser, so it also sees accounts supplied by the OnFindUser event and not only the ones held in the internal list.

It answers about existence, not about access: a disabled account still exists, so this function returns `True` for it. Use ValidateCredentials to decide whether a client may log in.

Call it before AddUser when you want to tell an occupied username apart from a blank one, since AddUser returns an empty string in both cases.

**Example**

```pascal
if not oUsers.UserExists('admin') then
  oUsers.AddUser('admin', 'secret', 'admin');
```

```cpp
if (!oUsers->UserExists("admin"))
  oUsers->AddUser("admin", "secret", "admin");
```

### AddRole

Grants a role to an account.

```pascal
function AddRole(const aUsername, aRole: string): Boolean;
```

```cpp
bool __fastcall AddRole(const UnicodeString aUsername, const UnicodeString aRole);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUsername` | `const String` | Name of the account. Trimmed and matched case-insensitively. |
| `aRole` | `const String` | Role to grant, for example `admin`. It is trimmed before being appended. |

**Remarks**

AddRole appends the role to the comma-separated `Roles` list of the account and returns `True`. It returns `False` when the role is blank once trimmed, when the account is not in the internal list, and when the account already holds the role. Roles are compared case-insensitively, so granting `Admin` to an account that already holds `admin` changes nothing and returns `False`.

An account whose role list contains a single `*` already matches every role, so AddRole returns `False` for it too. Granting a specific role to such an account is a no-op by design.

The change is persisted according to Storage.

**Example**

```pascal
oUsers.AddUser('editor', 'secret');
oUsers.AddRole('editor', 'articles');
oUsers.AddRole('editor', 'comments');
ShowMessage(oUsers.GetUserRoles('editor'));
```

```cpp
oUsers->AddUser("editor", "secret");
oUsers->AddRole("editor", "articles");
oUsers->AddRole("editor", "comments");
ShowMessage(oUsers->GetUserRoles("editor"));
```

### RemoveRole

Revokes a role from an account.

```pascal
function RemoveRole(const aUsername, aRole: string): Boolean;
```

```cpp
bool __fastcall RemoveRole(const UnicodeString aUsername, const UnicodeString aRole);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUsername` | `const String` | Name of the account. Trimmed and matched case-insensitively. |
| `aRole` | `const String` | Role to revoke. Trimmed and compared case-insensitively against the role list. |

**Remarks**

RemoveRole rebuilds the `Roles` list of the account without the given role and returns `True`. It returns `False` when the role is blank once trimmed, when the account is not in the internal list, and when the account did not hold the role, so nothing was removed.

Revoking a role does not disable the account. An account with no roles left is still a valid account and ValidateCredentials keeps accepting it; use EnableUser to block it.

The change is persisted according to Storage.

**Example**

```pascal
if oUsers.RemoveRole('editor', 'comments') then
  ShowMessage('role revoked, roles left: ' + oUsers.GetUserRoles('editor'));
```

```cpp
if (oUsers->RemoveRole("editor", "comments"))
  ShowMessage("role revoked, roles left: " + oUsers->GetUserRoles("editor"));
```

### UserHasRole

Returns True when an enabled account holds the given role.

```pascal
function UserHasRole(const aUsername, aRole: string): Boolean;
```

```cpp
bool __fastcall UserHasRole(const UnicodeString aUsername, const UnicodeString aRole);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUsername` | `const String` | Name of the account. Trimmed and matched case-insensitively. |
| `aRole` | `const String` | Role to test. Trimmed and compared case-insensitively. An empty role means no role is required. |

**Remarks**

UserHasRole is the check to call before serving a protected resource. It returns `False` when the account does not exist and when the account is disabled, so a revoked account loses every permission at once without its roles having to be edited.

The role list is parsed as comma-separated values and each entry is trimmed before it is compared, so `admin, reader` and `admin,reader` behave the same. An entry equal to `*` matches every role, which is the way to model a superuser. An empty `aRole` returns `True` for any enabled account, so it can be used to mean that a resource needs a valid login but no particular role.

The lookup goes through FindUser, so accounts supplied by OnFindUser are tested too.

**Example**

```pascal
if oUsers.UserHasRole('admin', 'admin') then
  AResponseInfo.ContentText := '<html><body>welcome</body></html>'
else
begin
  AResponseInfo.ResponseNo := 403;
  AResponseInfo.ContentText := 'forbidden';
end;
```

```cpp
if (oUsers->UserHasRole("admin", "admin"))
  AResponseInfo->ContentText = "<html><body>welcome</body></html>";
else
{
  AResponseInfo->ResponseNo = 403;
  AResponseInfo->ContentText = "forbidden";
}
```

### GetUserRoles

Returns the comma-separated role list of an account.

```pascal
function GetUserRoles(const aUsername: string): string;
```

```cpp
UnicodeString __fastcall GetUserRoles(const UnicodeString aUsername);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUsername` | `const String` | Name of the account. Trimmed and matched case-insensitively. |

**Remarks**

GetUserRoles returns the `Roles` field of the account as it is stored, a comma-separated list such as `admin,reader`. It returns an empty string when the account does not exist and when the account holds no role, so an empty result is not proof that the account is missing; call UserExists when you need to tell the two apart.

Unlike UserHasRole, this function does not look at the enabled flag: a disabled account still reports the roles it was granted, which is what an administration page needs in order to display them. Do not use it as an authorization check.

To walk the roles one by one, load the result into the `CommaText` of a `TStringList`.

**Example**

```pascal
var
  oRoles: TStringList;
  I: Integer;
begin
  oRoles := TStringList.Create;
  Try
    oRoles.CommaText := oUsers.GetUserRoles('admin');
    for I := 0 to oRoles.Count - 1 do
      Memo1.Lines.Add(oRoles[I]);
  Finally
    oRoles.Free;
  End;
end;
```

```cpp
TStringList *oRoles = new TStringList();
try
{
  oRoles->CommaText = oUsers->GetUserRoles("admin");
  for (int I = 0; I < oRoles->Count; I++)
    Memo1->Lines->Add(oRoles->Strings[I]);
}
__finally
{
  oRoles->Free();
}
```

### LoadUsers

Loads the accounts from the configured storage, file or custom.

```pascal
procedure LoadUsers;
```

```cpp
void __fastcall LoadUsers();
```

**Remarks**

LoadUsers reads the accounts back from whatever Storage describes, and it is the call to make once at startup, before the server is activated.

With `StorageType = ustFile` it forwards to LoadFromFile using `Storage.FileName`. With `ustCustom` it raises OnLoadUsers with a `TStrings` that already carries the store header on its first line; append the account lines you persisted earlier and the store is rebuilt from them when the event returns. Nothing happens when the event is not assigned. With `ustMemory`, the default, the call does nothing at all, because there is nowhere to read from.

The load replaces the whole in-memory list. A file whose header is not recognized is ignored and the accounts already in memory are left untouched.

**Example**

```pascal
oUsers := TsgcHTTPServer_Users.Create(nil);
oUsers.Storage.StorageType := ustFile;
oUsers.Storage.FileName := 'users.dat';
oUsers.LoadUsers;
oServer.Authentication.Users := oUsers;
oServer.Active := True;
```

```cpp
TsgcHTTPServer_Users *oUsers = new TsgcHTTPServer_Users(this);
oUsers->Storage->StorageType = ustFile;
oUsers->Storage->FileName = "users.dat";
oUsers->LoadUsers();
oServer->Authentication->Users = oUsers;
oServer->Active = true;
```

### SaveUsers

Writes the accounts to the configured storage, file or custom.

```pascal
procedure SaveUsers;
```

```cpp
void __fastcall SaveUsers();
```

**Remarks**

SaveUsers writes the accounts to whatever Storage describes. With `StorageType = ustFile` it forwards to SaveToFile using `Storage.FileName`. With `ustCustom` it serializes the store and raises OnSaveUsers so the application can persist the lines; nothing happens when the event is not assigned. With `ustMemory` the call does nothing.

You rarely need to call it. Every method that changes an account already persists the store on its own, and `Storage.AutoSaveSeconds` can add a periodic save on top of that. SaveUsers is the explicit checkpoint, useful after a bulk import, after Clear, which does not persist by itself, or right before the application shuts down.

When `Storage.EncryptAtRest` is enabled and `Storage.EncryptionKey` is empty, the call raises an exception instead of writing the accounts in clear text.

**Example**

```pascal
oUsers.Clear;
oUsers.AddUser('admin', 'secret', 'admin');
oUsers.SaveUsers;
```

```cpp
oUsers->Clear();
oUsers->AddUser("admin", "secret", "admin");
oUsers->SaveUsers();
```

### SaveToFile

Writes the accounts to a file, encrypting them when Storage.EncryptAtRest is enabled.

```pascal
procedure SaveToFile(const aFileName: string = '');
```

```cpp
void __fastcall SaveToFile(const UnicodeString aFileName = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `const String` | Target file. When it is empty, `Storage.FileName` is used instead; when both are empty the call does nothing. |

**Remarks**

SaveToFile writes the whole store to disk. The file is recreated on every call, so it always holds exactly the accounts in memory at that moment, and it can be read back with LoadFromFile.

When `Storage.EncryptAtRest` is `True` the content is encrypted with `Storage.EncryptionKey` and an authentication tag is written alongside it. When the key is empty the call raises an exception, and it does so before the target file is created, so a misconfigured store never truncates the file it was supposed to protect and never leaves the accounts in clear text on disk.

Passing a file name is how you take a backup or export a store to another machine without disturbing `Storage.FileName`. Remember that the file holds the password hashes and the per-account salts, so it deserves the same protection as any credential store.

**Example**

```pascal
// snapshot without touching Storage.FileName
oUsers.SaveToFile('users.backup.dat');
```

```cpp
// snapshot without touching Storage.FileName
oUsers->SaveToFile("users.backup.dat");
```

### LoadFromFile

Reads the accounts from a file previously written by SaveToFile or ExportUsers.

```pascal
procedure LoadFromFile(const aFileName: string = '');
```

```cpp
void __fastcall LoadFromFile(const UnicodeString aFileName = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `const String` | File to read. When it is empty, `Storage.FileName` is used instead; when both are empty, or the file does not exist, the call does nothing. |

**Remarks**

LoadFromFile replaces the whole in-memory store with the accounts read from the file. The file is opened for reading with write access denied to other processes while it is being read.

The first line of the file selects the format, it is never guessed from the payload, and a file whose header is not recognized is ignored without an error and without disturbing the accounts already in memory. For an encrypted store the authentication tag is verified before a single byte is decrypted, so a tampered file or a wrong `Storage.EncryptionKey` raises an exception and the store in memory survives intact. A missing key on an encrypted file raises as well.

A store written by an earlier release in clear text keeps loading unchanged; the next save rewrites it in the current format.

**Example**

```pascal
oUsers.Storage.EncryptionKey := GetEnvironmentVariable('SGC_USERS_KEY');
Try
  oUsers.LoadFromFile('users.dat');
Except
  on E: Exception do
    ShowMessage('the user store could not be read: ' + E.Message);
End;
```

```cpp
oUsers->Storage->EncryptionKey = GetEnvironmentVariable("SGC_USERS_KEY");
try
{
  oUsers->LoadFromFile("users.dat");
}
catch (Exception &E)
{
  ShowMessage("the user store could not be read: " + E.Message);
}
```

### Clear

Removes every account from the in-memory store.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

**Remarks**

Clear empties the in-memory list under the internal lock. Every account, with its hash, its salt, its roles and its metadata, is dropped at once.

It does not persist. A store configured with `StorageType = ustFile` still holds the previous accounts on disk after this call, and the next LoadUsers would bring them all back. Call SaveUsers or SaveToFile afterwards when the removal has to be permanent.

Clearing before a bulk import is unnecessary, because importing a store replaces the whole list on its own.

**Example**

```pascal
oUsers.Clear;
oUsers.AddUser('admin', 'secret', 'admin');
oUsers.SaveUsers;
```

```cpp
oUsers->Clear();
oUsers->AddUser("admin", "secret", "admin");
oUsers->SaveUsers();
```

