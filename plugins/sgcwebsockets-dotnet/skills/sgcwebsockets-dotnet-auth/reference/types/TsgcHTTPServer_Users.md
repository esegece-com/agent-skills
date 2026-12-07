# TsgcHTTPServer_Users

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool Enabled { get; set; }` | `bool` |
| `TsgcUserHashing Hashing { get; }` | [TsgcUserHashing](TsgcUserHashing.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcUserStorage Storage { get; }` | [TsgcUserStorage](TsgcUserStorage.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcUserOnException](TsgcUserOnException.md) |
| `OnFindUser` | [TsgcUserOnFindUser](TsgcUserOnFindUser.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](TsgcWSFragmentedEvent.md) |
| `OnLoadUsers` | [TsgcUserOnLoadUsers](TsgcUserOnLoadUsers.md) |
| `OnMessage` | [TsgcWSMessageEvent](TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](TsgcWSQueueDrainedEvent.md) |
| `OnSaveUsers` | [TsgcUserOnSaveUsers](TsgcUserOnSaveUsers.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](TsgcWSSendBufferFullEvent.md) |
| `OnValidateCredentials` | [TsgcUserOnValidateCredentials](TsgcUserOnValidateCredentials.md) |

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

