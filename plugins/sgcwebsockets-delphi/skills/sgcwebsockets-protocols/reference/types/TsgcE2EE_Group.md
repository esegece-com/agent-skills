# TsgcE2EE_Group

kind: class
unit: sgcE2EE_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `Admin: string` | `string` |
| `GroupId: string` | `string` |
| `Members: TsgcE2EE_Users` | [TsgcE2EE_Users](./TsgcE2EE_Users.md) |
| `ID: String` | `String` |
| `Order: Int64` | `Int64` |

## Methods

```pascal
procedure AddMember(const aUserId, aPublicKey: string; const aConnection: TsgcWSConnection = nil; const aIdentityPublicKey: string = ''; const aIdentitySignature: string = '');
function RemoveMember(const aUserId: string): Boolean;
function HasMember(const aUserId: string): Boolean;
```

