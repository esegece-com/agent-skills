# TsgcHTTPServer_Users

kind: class
unit: sgcHTTP_REST_Server_Users

## Properties

| Delphi | Type |
| --- | --- |
| `Enabled: Boolean` | `Boolean` |
| `Storage: TsgcUserStorage` | [TsgcUserStorage](./TsgcUserStorage.md) |
| `Hashing: TsgcUserHashing` | [TsgcUserHashing](./TsgcUserHashing.md) |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnLoadUsers: TsgcUserOnLoadUsers` | [TsgcUserOnLoadUsers](./TsgcUserOnLoadUsers.md) |
| `OnSaveUsers: TsgcUserOnSaveUsers` | [TsgcUserOnSaveUsers](./TsgcUserOnSaveUsers.md) |
| `OnValidateCredentials: TsgcUserOnValidateCredentials` | [TsgcUserOnValidateCredentials](./TsgcUserOnValidateCredentials.md) |
| `OnFindUser: TsgcUserOnFindUser` | [TsgcUserOnFindUser](./TsgcUserOnFindUser.md) |
| `OnException: TsgcUserOnException` | [TsgcUserOnException](./TsgcUserOnException.md) |

## Methods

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

