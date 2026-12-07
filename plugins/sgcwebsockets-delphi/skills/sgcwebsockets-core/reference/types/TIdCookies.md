# TIdCookies

kind: class
unit: sgcIdCookie

## Properties

| Delphi | Type |
| --- | --- |
| `Cookie[const AName, ADomain: string]: TIdCookie (read-only)` | [TIdCookie](./TIdCookie.md) |
| `Cookies[Index: Integer]: TIdCookie` | [TIdCookie](./TIdCookie.md) |
| `RejectPublicSuffixCookies: Boolean` | `Boolean` |

## Methods

```pascal
function Add: TIdCookie;
function AddCookie(ACookie: TIdCookie; AURI: TIdURI; AReplaceOld: Boolean = True): Boolean;
function AddClientCookie(const ACookie: string): TIdCookie;
procedure AddClientCookies(const ACookie: string);
procedure AddClientCookies(const ACookies: TStrings);
function AddServerCookie(const ACookie: string; AURI: TIdURI): TIdCookie;
procedure AddServerCookies(const ACookies: TStrings; AURI: TIdURI);
procedure AddCookies(ASource: TIdCookies);
procedure Assign(ASource: TPersistent);
procedure Clear;
function GetCookieIndex(const AName: string; FirstIndex: Integer = 0): Integer;
function GetCookieIndex(const AName, ADomain: string; FirstIndex: integer = 0): Integer;
function LockCookieList(AAccessType: TIdCookieAccess): TIdCookieList;
procedure UnlockCookieList(AAccessType: TIdCookieAccess);
```

