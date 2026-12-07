# TsgcDashboardActivityModel

kind: class
unit: sgcDashboard_Activity

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Items[aIndex: Integer]: TsgcDashboardActivity (read-only)` | [TsgcDashboardActivity](./TsgcDashboardActivity.md) |
| `HasOlder: Boolean` | `Boolean` |
| `LoadingOlder: Boolean (read-only)` | `Boolean` |
| `UpdateCount: Integer (read-only)` | `Integer` |
| `MaxItems: Integer` | `Integer` |
| `Verbs: TsgcDashboardActivityVerbs` | [TsgcDashboardActivityVerbs](./TsgcDashboardActivityVerbs.md) |
| `Presence: TsgcUIPresenceModel` | [TsgcUIPresenceModel](./TsgcUIPresenceModel.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TsgcDashboardActivityChangeEvent` | [TsgcDashboardActivityChangeEvent](./TsgcDashboardActivityChangeEvent.md) |
| `OnLoadOlder: TsgcDashboardActivityLoadOlderEvent` | [TsgcDashboardActivityLoadOlderEvent](./TsgcDashboardActivityLoadOlderEvent.md) |
| `OnGetNow: TsgcDashboardActivityGetNowEvent` | [TsgcDashboardActivityGetNowEvent](./TsgcDashboardActivityGetNowEvent.md) |

## Methods

```pascal
function NowUTC: TDateTime;
function Add(const aActorId, aVerb, aObjectName: string): TsgcDashboardActivity;
function AddActivity(aItem: TsgcDashboardActivity): TsgcDashboardActivity;
function IndexOf(aItem: TsgcDashboardActivity): Integer;
function IndexOfId(const aId: string): Integer;
function FindById(const aId: string): TsgcDashboardActivity;
procedure Delete(aIndex: Integer);
function RemoveById(const aId: string): Boolean;
procedure Clear;
procedure Changed(aItem: TsgcDashboardActivity);
procedure BeginUpdate;
procedure EndUpdate;
procedure RegisterView(aView: TObject; const aOnChange: TsgcDashboardActivityChangeEvent; const aOnActors: TNotifyEvent = nil);
procedure UnregisterView(aView: TObject);
function FindActor(aItem: TsgcDashboardActivity): TsgcUIPresenceCustomUser;
function ResolveActorName(aItem: TsgcDashboardActivity): string;
function ResolveActorInitials(aItem: TsgcDashboardActivity): string;
function ResolveActorColor(aItem: TsgcDashboardActivity; const aDef: TsgcUIThemeDef): TsgcUIColor;
procedure RequestOlder;
procedure BeginLoadOlder;
procedure EndLoadOlder(aHasMore: Boolean);
function SaveToJSON: string;
procedure LoadFromJSON(const aJSON: string);
procedure SaveToStream(aStream: TStream);
procedure LoadFromStream(aStream: TStream);
procedure SaveToFile(const aFileName: string);
procedure LoadFromFile(const aFileName: string);
function ApplyMessage(const aJSON: string): Boolean;
function ApplyMessageNode(aNode: TsgcUIJSONNode): Boolean;
function ApplyLiveMessage(aNode: TsgcUIJSONNode): Boolean;
```

