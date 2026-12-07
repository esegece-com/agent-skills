# TsgcHTTPServer_Users

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP_REST_Server_Users

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Enabled { get; set; }` | `bool` |
| `TsgcUserHashing Hashing { get; }` | [TsgcUserHashing](../types/TsgcUserHashing.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcUserStorage Storage { get; }` | [TsgcUserStorage](../types/TsgcUserStorage.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcUserOnException](../types/TsgcUserOnException.md) |
| `OnFindUser` | [TsgcUserOnFindUser](../types/TsgcUserOnFindUser.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnLoadUsers` | [TsgcUserOnLoadUsers](../types/TsgcUserOnLoadUsers.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSaveUsers` | [TsgcUserOnSaveUsers](../types/TsgcUserOnSaveUsers.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |
| `OnValidateCredentials` | [TsgcUserOnValidateCredentials](../types/TsgcUserOnValidateCredentials.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool AddRole(string aUsername, string aRole)` | `bool` |
| `string AddUser(string aUsername, string aPassword, string aRoles, string aMetadata)` | `string` |
| `void Clear()` | `void` |
| `int Count()` | `int` |
| `bool DeleteUser(string aUsername)` | `bool` |
| `void Dispose()` | `void` |
| `bool EnableUser(string aUsername, bool aEnabled)` | `bool` |
| `void ExportUsers(Stream aStream)` | `void` |
| `bool FindUser(string aUsername, ref TsgcUserInfo aUser)` | `bool` |
| `bool GetUserByIndex(int aIndex, ref TsgcUserInfo aUser)` | `bool` |
| `int GetUserCount()` | `int` |
| `string GetUserRoles(string aUsername)` | `string` |
| `void GetUsernames(List<string> aList)` | `void` |
| `void ImportUsers(Stream aStream)` | `void` |
| `void LoadFromFile(string aFileName)` | `void` |
| `void LoadUsers()` | `void` |
| `void QueueClear()` | `void` |
| `bool RemoveRole(string aUsername, string aRole)` | `bool` |
| `void SaveToFile(string aFileName)` | `void` |
| `void SaveUsers()` | `void` |
| `void SetHashing(TsgcUserHashing aValue)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `bool SetPassword(string aUsername, string aPassword)` | `bool` |
| `void SetStorage(TsgcUserStorage aValue)` | `void` |
| `bool UserExists(string aUsername)` | `bool` |
| `bool UserHasRole(string aUsername, string aRole)` | `bool` |
| `bool ValidateCredentials(string aUsername, string aPassword)` | `bool` |

