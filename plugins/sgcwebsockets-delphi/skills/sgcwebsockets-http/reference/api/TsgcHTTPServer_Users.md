# TsgcHTTPServer_Users

unit: sgcHTTP_REST_Server_Users
Edition: Standard

Add `sgcHTTP_REST_Server_Users` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
| `OnLoadUsers: TsgcUserOnLoadUsers` | [TsgcUserOnLoadUsers](../types/TsgcUserOnLoadUsers.md) | `__property TsgcUserOnLoadUsers * OnLoadUsers;` | Fires when a custom store is asked to load, so the application can supply the serialized accounts. |
| `OnSaveUsers: TsgcUserOnSaveUsers` | [TsgcUserOnSaveUsers](../types/TsgcUserOnSaveUsers.md) | `__property TsgcUserOnSaveUsers * OnSaveUsers;` | Fires when a custom store is asked to save, so the application can persist the serialized accounts. |
| `OnValidateCredentials: TsgcUserOnValidateCredentials` | [TsgcUserOnValidateCredentials](../types/TsgcUserOnValidateCredentials.md) | `__property TsgcUserOnValidateCredentials * OnValidateCredentials;` | Fires on a custom store so the application validates the username and password itself. |
| `OnFindUser: TsgcUserOnFindUser` | [TsgcUserOnFindUser](../types/TsgcUserOnFindUser.md) | `__property TsgcUserOnFindUser * OnFindUser;` | Fires when an account is not found in the internal list, so the application can supply the record. |
| `OnException: TsgcUserOnException` | [TsgcUserOnException](../types/TsgcUserOnException.md) | `__property TsgcUserOnException * OnException;` | Fires when persisting the store raises an exception, so the failure is not lost. |

## Methods

Delphi

```pascal
function AddUser(const aUsername, aPassword: string; const aRoles: string = ''; const aMetadata: string = ''): string;
function DeleteUser(const aUsername: string): Boolean;
function FindUser(const aUsername: string; var aUser: TsgcUserInfo) : Boolean;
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
bool __fastcall FindUser(const UnicodeString aUsername, TsgcUserInfo * &aUser);
bool __fastcall ValidateCredentials(const UnicodeString aUsername, const UnicodeString aPassword);
bool __fastcall SetPassword(const UnicodeString aUsername, const UnicodeString aPassword);
bool __fastcall EnableUser(const UnicodeString aUsername, bool aEnabled);
bool __fastcall UserExists(const UnicodeString aUsername);
int __fastcall Count();
int __fastcall GetUserCount();
bool __fastcall GetUserByIndex(int aIndex, TsgcUserInfo * &aUser);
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

