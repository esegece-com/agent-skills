# TsgcHTMLAuth

kind: class
unit: sgcHTML_Auth

## Properties

| Delphi | Type |
| --- | --- |
| `SessionStore: TsgcHTMLSessionStore` | [TsgcHTMLSessionStore](./TsgcHTMLSessionStore.md) |
| `CookieName: string` | `string` |
| `CookiePath: string` | `string` |
| `CookieDomain: string` | `string` |
| `CookieSecure: Boolean` | `Boolean` |
| `CookieHttpOnly: Boolean` | `Boolean` |
| `CookieSameSite: TsgcHTMLCookieSameSite` | [TsgcHTMLCookieSameSite](./TsgcHTMLCookieSameSite.md) |
| `IdleTimeout: Integer` | `Integer` |
| `AbsoluteTimeout: Integer` | `Integer` |
| `RememberMeDays: Integer` | `Integer` |
| `RememberCookieName: string` | `string` |
| `LoginPath: string` | `string` |
| `LogoutPath: string` | `string` |
| `AfterLoginPath: string` | `string` |
| `CSRFProtection: Boolean` | `Boolean` |
| `CSRFFieldName: string` | `string` |
| `CSRFHeaderName: string` | `string` |
| `LoginRateLimit: TsgcHTMLAuthRateLimit_Options` | [TsgcHTMLAuthRateLimit_Options](./TsgcHTMLAuthRateLimit_Options.md) |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnAuthenticate: TsgcHTMLAuthenticateEvent` | [TsgcHTMLAuthenticateEvent](./TsgcHTMLAuthenticateEvent.md) |
| `OnLoadUser: TsgcHTMLLoadUserEvent` | [TsgcHTMLLoadUserEvent](./TsgcHTMLLoadUserEvent.md) |
| `OnSignIn: TsgcHTMLSessionEvent` | [TsgcHTMLSessionEvent](./TsgcHTMLSessionEvent.md) |
| `OnSignOut: TsgcHTMLSessionEvent` | [TsgcHTMLSessionEvent](./TsgcHTMLSessionEvent.md) |

## Methods

```pascal
class function GetCookieValue(const aCookieHeader, aName: string): string;
class function BuildSetCookie(const aName, aValue, aPath, aDomain: string; aMaxAge: Integer; aSecure, aHttpOnly: Boolean; aSameSite: TsgcHTMLCookieSameSite; aNowUTC: TDateTime = 0): string;
function CurrentSession(const aCookieHeader, aRemoteIP, aUserAgent: string; const aSetCookies: TStrings): TsgcHTMLSession;
function Authenticate(const aUser, aPassword, aRemoteIP: string; var aUserID, aDisplayName: string; const aRoles: TStrings): Boolean;
function SignIn(const aUserID, aDisplayName: string; const aRoles: TStrings; aRemember: Boolean; const aOldSessionID, aRemoteIP, aUserAgent: string; const aSetCookies: TStrings): TsgcHTMLSession;
procedure SignOut(const aSessionID: string; const aSetCookies: TStrings);
procedure SignOutEverywhere(const aUserID: string);
function IssueCSRF(const aSession: TsgcHTMLSession): string;
function ValidateCSRF(const aSession: TsgcHTMLSession; const aToken: string): Boolean;
function IsLoginLocked(const aRemoteIP, aUser: string): Boolean;
```

