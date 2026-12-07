# TsgcLDAPAttributes

kind: class
unit: sgcAuth_LDAP_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Items[Index: Integer]: TsgcLDAPAttribute (read-only)` | `TsgcLDAPAttribute` |

## Methods

```pascal
procedure Clear;
function Add(const aName: string): TsgcLDAPAttribute;
function Find(const aName: string): TsgcLDAPAttribute;
```

