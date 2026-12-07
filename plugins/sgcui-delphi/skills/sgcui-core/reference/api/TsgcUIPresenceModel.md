# TsgcUIPresenceModel

unit: sgcUICore_Presence

Add `sgcUICore_Presence` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `CurrentUserId: string` | `string` | `__property UnicodeString CurrentUserId;` |
| `Users: TsgcUIPresenceUsers` | [TsgcUIPresenceUsers](../types/TsgcUIPresenceUsers.md) | `__property TsgcUIPresenceUsers * Users;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnChange: TsgcUIPresenceChangeEvent` | [TsgcUIPresenceChangeEvent](../types/TsgcUIPresenceChangeEvent.md) | `__property TsgcUIPresenceChangeEvent OnChange;` |
| `OnStatusChange: TsgcUIPresenceStatusEvent` | [TsgcUIPresenceStatusEvent](../types/TsgcUIPresenceStatusEvent.md) | `__property TsgcUIPresenceStatusEvent OnStatusChange;` |
| `OnAvatarRequest: TsgcUIPresenceUserEvent` | [TsgcUIPresenceUserEvent](../types/TsgcUIPresenceUserEvent.md) | `__property TsgcUIPresenceUserEvent OnAvatarRequest;` |

## Methods

Delphi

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

C++Builder

```cpp
void __fastcall AddObserver(const TsgcUIPresenceChangeEvent aEvent);
void __fastcall RemoveObserver(const TsgcUIPresenceChangeEvent aEvent);
int __fastcall ObserverCount();
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
void __fastcall Clear();
TsgcUIPresenceCustomUser * __fastcall Find(const UnicodeString aId);
TsgcUIPresenceCustomUser * __fastcall AddOrUpdate(const UnicodeString aId, const TsgcUIPresenceString aName, TsgcUIPresenceStatus aStatus = uprOnline, const TsgcUIPresenceString aStatusText = '');
bool __fastcall SetStatus(const UnicodeString aId, TsgcUIPresenceStatus aStatus, const TsgcUIPresenceString aStatusText = '');
bool __fastcall Remove(const UnicodeString aId);
int __fastcall OnlineCount();
int __fastcall CountOf(TsgcUIPresenceStatus aStatus);
void __fastcall RequestAvatar(TsgcUIPresenceCustomUser * aUser);
UnicodeString __fastcall SaveToJSON();
void __fastcall LoadFromJSON(const UnicodeString aJSON);
void __fastcall SaveToFile(const UnicodeString aFileName);
void __fastcall LoadFromFile(const UnicodeString aFileName);
bool __fastcall ApplyMessage(const UnicodeString aJSON);
bool __fastcall ApplyMessageNode(TsgcUIJSONNode * aNode);
bool __fastcall ApplyLiveMessage(TsgcUIJSONNode * aNode);
```

