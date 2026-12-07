# TsgcUIPresenceCustomUser

kind: class
unit: sgcUICore_Presence

## Properties

| Delphi | Type |
| --- | --- |
| `Id: string` | `string` |
| `Name: TsgcUIPresenceString` | `TsgcUIPresenceString` |
| `Initials: TsgcUIPresenceString` | `TsgcUIPresenceString` |
| `Color: TsgcUIColor` | `TsgcUIColor` |
| `Status: TsgcUIPresenceStatus` | [TsgcUIPresenceStatus](./TsgcUIPresenceStatus.md) |
| `StatusText: TsgcUIPresenceString` | `TsgcUIPresenceString` |
| `AvatarUrl: string` | `string` |
| `AvatarImage: TsgcUIImage` | `TsgcUIImage` |
| `LastSeen: TDateTime` | `TDateTime` |
| `Data: Pointer` | `Pointer` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function DisplayInitials: TsgcUIPresenceString;
function StatusName: string;
function Model: TsgcUIPresenceModel;
procedure WriteJSON(aWriter: TsgcUIJSONWriter);
procedure ReadJSON(aNode: TsgcUIJSONNode; aMerge: Boolean);
```

