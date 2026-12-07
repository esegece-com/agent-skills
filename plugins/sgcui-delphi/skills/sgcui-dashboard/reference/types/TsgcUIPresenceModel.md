# TsgcUIPresenceModel

kind: class
unit: sgcUICore_Presence

## Properties

| Delphi | Type |
| --- | --- |
| `CurrentUserId: string` | `string` |
| `Users: TsgcUIPresenceUsers` | [TsgcUIPresenceUsers](./TsgcUIPresenceUsers.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TsgcUIPresenceChangeEvent` | [TsgcUIPresenceChangeEvent](./TsgcUIPresenceChangeEvent.md) |
| `OnStatusChange: TsgcUIPresenceStatusEvent` | [TsgcUIPresenceStatusEvent](./TsgcUIPresenceStatusEvent.md) |
| `OnAvatarRequest: TsgcUIPresenceUserEvent` | [TsgcUIPresenceUserEvent](./TsgcUIPresenceUserEvent.md) |

## Methods

```pascal
procedure AddObserver(const aEvent: TsgcUIPresenceChangeEvent);
procedure RemoveObserver(const aEvent: TsgcUIPresenceChangeEvent);
function ObserverCount: Integer;
procedure BeginUpdate;
procedure EndUpdate;
procedure Clear;
function Find(const aId: string): TsgcUIPresenceCustomUser;
function AddOrUpdate(const aId: string; const aName: TsgcUIPresenceString; aStatus: TsgcUIPresenceStatus = uprOnline; const aStatusText: TsgcUIPresenceString = ''): TsgcUIPresenceCustomUser;
function SetStatus(const aId: string; aStatus: TsgcUIPresenceStatus; const aStatusText: TsgcUIPresenceString = ''): Boolean;
function Remove(const aId: string): Boolean;
function OnlineCount: Integer;
function CountOf(aStatus: TsgcUIPresenceStatus): Integer;
procedure RequestAvatar(aUser: TsgcUIPresenceCustomUser);
function SaveToJSON: string;
procedure LoadFromJSON(const aJSON: string);
procedure SaveToFile(const aFileName: string);
procedure LoadFromFile(const aFileName: string);
function ApplyMessage(const aJSON: string): Boolean;
function ApplyMessageNode(aNode: TsgcUIJSONNode): Boolean;
function ApplyLiveMessage(aNode: TsgcUIJSONNode): Boolean;
```

