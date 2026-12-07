# TsgcUIPresenceUsers

kind: class
unit: sgcUICore_Presence

## Properties

| Delphi | Type |
| --- | --- |
| `Items[aIndex: Integer]: TsgcUIPresenceCustomUser (read-only)` | `TsgcUIPresenceCustomUser` |
| `Model: TsgcUIPresenceModel (read-only)` | `TsgcUIPresenceModel` |

## Methods

```pascal
procedure BeginUpdate;
procedure EndUpdate;
function Add: TsgcUIPresenceCustomUser;
function Add(const aId: string; const aName: TsgcUIPresenceString): TsgcUIPresenceCustomUser;
function IndexOfId(const aId: string): Integer;
function Find(const aId: string): TsgcUIPresenceCustomUser;
```

