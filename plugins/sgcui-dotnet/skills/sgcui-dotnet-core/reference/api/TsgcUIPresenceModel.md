# TsgcUIPresenceModel

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore
host: none (model, shared by every host)
delphi: TsgcUIPresenceModel (unit sgcUICore_Presence)

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string CurrentUserId { get; set; }` | `string` |
| `TsgcUIPresenceUserEvent OnAvatarRequest { get; set; }` | [TsgcUIPresenceUserEvent](../types/TsgcUIPresenceUserEvent.md) |
| `TsgcUIPresenceChangeEvent OnChange { get; set; }` | [TsgcUIPresenceChangeEvent](../types/TsgcUIPresenceChangeEvent.md) |
| `TsgcUIPresenceStatusEvent OnStatusChange { get; set; }` | [TsgcUIPresenceStatusEvent](../types/TsgcUIPresenceStatusEvent.md) |
| `TsgcUIPresenceUsers Users { get; }` | [TsgcUIPresenceUsers](../types/TsgcUIPresenceUsers.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddObserver(TsgcUIPresenceChangeEvent aEvent)` | `void` |
| `TsgcUIPresenceCustomUser AddOrUpdate(string aId, string aName, TsgcUIPresenceStatus aStatus, string aStatusText)` | [TsgcUIPresenceCustomUser](../types/TsgcUIPresenceCustomUser.md) |
| `bool ApplyLiveMessage(TsgcUIJSONNode aNode)` | `bool` |
| `bool ApplyMessage(string aJSON)` | `bool` |
| `bool ApplyMessageNode(TsgcUIJSONNode aNode)` | `bool` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `int CountOf(TsgcUIPresenceStatus aStatus)` | `int` |
| `void EndUpdate()` | `void` |
| `TsgcUIPresenceCustomUser Find(string aId)` | [TsgcUIPresenceCustomUser](../types/TsgcUIPresenceCustomUser.md) |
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

