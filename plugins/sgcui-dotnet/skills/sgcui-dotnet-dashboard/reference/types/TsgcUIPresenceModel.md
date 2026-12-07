# TsgcUIPresenceModel

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore

## Properties

| Property | Type |
| --- | --- |
| `string CurrentUserId { get; set; }` | `string` |
| `TsgcUIPresenceUserEvent OnAvatarRequest { get; set; }` | [TsgcUIPresenceUserEvent](TsgcUIPresenceUserEvent.md) |
| `TsgcUIPresenceChangeEvent OnChange { get; set; }` | [TsgcUIPresenceChangeEvent](TsgcUIPresenceChangeEvent.md) |
| `TsgcUIPresenceStatusEvent OnStatusChange { get; set; }` | [TsgcUIPresenceStatusEvent](TsgcUIPresenceStatusEvent.md) |
| `TsgcUIPresenceUsers Users { get; }` | [TsgcUIPresenceUsers](TsgcUIPresenceUsers.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddObserver(TsgcUIPresenceChangeEvent aEvent)` | `void` |
| `TsgcUIPresenceCustomUser AddOrUpdate(string aId, string aName, TsgcUIPresenceStatus aStatus, string aStatusText)` | [TsgcUIPresenceCustomUser](TsgcUIPresenceCustomUser.md) |
| `bool ApplyLiveMessage(TsgcUIJSONNode aNode)` | `bool` |
| `bool ApplyMessage(string aJSON)` | `bool` |
| `bool ApplyMessageNode(TsgcUIJSONNode aNode)` | `bool` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `int CountOf(TsgcUIPresenceStatus aStatus)` | `int` |
| `void EndUpdate()` | `void` |
| `TsgcUIPresenceCustomUser Find(string aId)` | [TsgcUIPresenceCustomUser](TsgcUIPresenceCustomUser.md) |
| `void LoadFromFile(string aFileName)` | `void` |
| `void LoadFromJSON(string aJSON)` | `void` |
| `int ObserverCount()` | `int` |
| `int OnlineCount()` | `int` |
| `bool Remove(string aId)` | `bool` |
| `void RemoveObserver(TsgcUIPresenceChangeEvent aEvent)` | `void` |
| `void RequestAvatar(TsgcUIPresenceCustomUser aUser)` | `void` |
| `void SaveToFile(string aFileName)` | `void` |
| `string SaveToJSON()` | `string` |
| `bool SetStatus(string aId, TsgcUIPresenceStatus aStatus, string aStatusText)` | `bool` |

