# TsgcLDAPEntries

kind: class
unit: sgcAuth_LDAP_Client

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Items[Index: Integer]: TsgcLDAPEntry (read-only)` | [TsgcLDAPEntry](./TsgcLDAPEntry.md) |
| `Referrals: TStrings (read-only)` | `TStrings` |

## Methods

```pascal
procedure Clear;
function Add(const aDN: string): TsgcLDAPEntry;
```

