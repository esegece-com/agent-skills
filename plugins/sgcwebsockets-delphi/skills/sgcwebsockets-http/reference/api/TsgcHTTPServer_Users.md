# TsgcHTTPServer_Users

unit: sgcHTTP_REST_Server_Users
Edition: Standard

Add `sgcHTTP_REST_Server_Users` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Storage: TsgcUserStorage` | [TsgcUserStorage](../types/TsgcUserStorage.md) | `__property TsgcUserStorage * Storage;` |
| `Hashing: TsgcUserHashing` | [TsgcUserHashing](../types/TsgcUserHashing.md) | `__property TsgcUserHashing * Hashing;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnLoadUsers: TsgcUserOnLoadUsers` | [TsgcUserOnLoadUsers](../types/TsgcUserOnLoadUsers.md) | `__property TsgcUserOnLoadUsers * OnLoadUsers;` |
| `OnSaveUsers: TsgcUserOnSaveUsers` | [TsgcUserOnSaveUsers](../types/TsgcUserOnSaveUsers.md) | `__property TsgcUserOnSaveUsers * OnSaveUsers;` |
| `OnValidateCredentials: TsgcUserOnValidateCredentials` | [TsgcUserOnValidateCredentials](../types/TsgcUserOnValidateCredentials.md) | `__property TsgcUserOnValidateCredentials * OnValidateCredentials;` |
| `OnFindUser: TsgcUserOnFindUser` | [TsgcUserOnFindUser](../types/TsgcUserOnFindUser.md) | `__property TsgcUserOnFindUser * OnFindUser;` |
| `OnException: TsgcUserOnException` | [TsgcUserOnException](../types/TsgcUserOnException.md) | `__property TsgcUserOnException * OnException;` |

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

