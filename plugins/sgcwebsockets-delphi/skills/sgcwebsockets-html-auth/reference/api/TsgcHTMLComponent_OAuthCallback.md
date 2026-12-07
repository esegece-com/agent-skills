# TsgcHTMLComponent_OAuthCallback

unit: sgcHTML_Component_OAuthCallback
Edition: All-Access

Add `sgcHTML_Component_OAuthCallback` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Status: TsgcHTMLOAuthCallbackStatus` | [TsgcHTMLOAuthCallbackStatus](../types/TsgcHTMLOAuthCallbackStatus.md) | `__property TsgcHTMLOAuthCallbackStatus Status;` |
| `ProviderName: string` | `string` | `__property UnicodeString ProviderName;` |
| `UserName: string` | `string` | `__property UnicodeString UserName;` |
| `UserEmail: string` | `string` | `__property UnicodeString UserEmail;` |
| `UserAvatar: string` | `string` | `__property UnicodeString UserAvatar;` |
| `ErrorMessage: string` | `string` | `__property UnicodeString ErrorMessage;` |
| `RedirectURL: string` | `string` | `__property UnicodeString RedirectURL;` |
| `RedirectDelay: Integer` | `Integer` | `__property int RedirectDelay;` |
| `CallbackID: string` | `string` | `__property UnicodeString CallbackID;` |
| `ShowUserInfo: Boolean` | `Boolean` | `__property bool ShowUserInfo;` |
| `SuccessIconHTML: string` | `string` | `__property UnicodeString SuccessIconHTML;` |
| `ErrorIconHTML: string` | `string` | `__property UnicodeString ErrorIconHTML;` |
| `SuccessIconColor: string` | `string` | `__property UnicodeString SuccessIconColor;` |
| `ErrorIconColor: string` | `string` | `__property UnicodeString ErrorIconColor;` |
| `SuccessIconColorEnum: TsgcHTMLColor` | [TsgcHTMLColor](../types/TsgcHTMLColor.md) | `__property TsgcHTMLColor SuccessIconColorEnum;` |
| `ErrorIconColorEnum: TsgcHTMLColor` | [TsgcHTMLColor](../types/TsgcHTMLColor.md) | `__property TsgcHTMLColor ErrorIconColorEnum;` |
| `SuccessIconText: string` | `string` | `__property UnicodeString SuccessIconText;` |
| `ErrorIconText: string` | `string` | `__property UnicodeString ErrorIconText;` |
| `RedirectMethod: TsgcHTMLOAuthRedirectMethod` | [TsgcHTMLOAuthRedirectMethod](../types/TsgcHTMLOAuthRedirectMethod.md) | `__property TsgcHTMLOAuthRedirectMethod RedirectMethod;` |
| `MaxWidth: string` | `string` | `__property UnicodeString MaxWidth;` |
| `AvatarSize: Integer` | `Integer` | `__property int AvatarSize;` |
| `HTML: string (read-only)` | `string` | `__property UnicodeString HTML /* read-only */;` |
| `ColumnWidthSet: Boolean (read-only)` | `Boolean` | `__property bool ColumnWidthSet /* read-only */;` |
| `PageBuilder: TsgcHTMLPageBuilder` | [TsgcHTMLPageBuilder](../types/TsgcHTMLPageBuilder.md) | `__property TsgcHTMLPageBuilder * PageBuilder;` |
| `Section: string` | `string` | `__property UnicodeString Section;` |
| `SectionTitle: string` | `string` | `__property UnicodeString SectionTitle;` |
| `SectionOrder: Integer` | `Integer` | `__property int SectionOrder;` |
| `ColumnWidth: TsgcHTMLColWidth` | [TsgcHTMLColWidth](../types/TsgcHTMLColWidth.md) | `__property TsgcHTMLColWidth ColumnWidth;` |
| `RowGroup: Integer` | `Integer` | `__property int RowGroup;` |
| `ComponentVisible: Boolean` | `Boolean` | `__property bool ComponentVisible;` |
| `DataSource: TDataSource` | `TDataSource` | `__property TDataSource * DataSource;` |
| `DataAutoRefresh: Boolean` | `Boolean` | `__property bool DataAutoRefresh;` |
| `HTMXEngine: TComponent` | `TComponent` | `__property TComponent * HTMXEngine;` |
| `ElementID: string` | `string` | `__property UnicodeString ElementID;` |
| `CSSClass: string` | `string` | `__property UnicodeString CSSClass;` |
| `Style: string` | `string` | `__property UnicodeString Style;` |
| `Attributes: string` | `string` | `__property UnicodeString Attributes;` |
| `Slot: string` | `string` | `__property UnicodeString Slot;` |
| `AriaLabel: string` | `string` | `__property UnicodeString AriaLabel;` |
| `AriaRole: string` | `string` | `__property UnicodeString AriaRole;` |
| `AriaDescribedBy: string` | `string` | `__property UnicodeString AriaDescribedBy;` |
| `Left` |  | `__property Left;` |
| `Top` |  | `__property Top;` |
| `Width` |  | `__property Width;` |
| `Height` |  | `__property Height;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |

## Methods

Delphi

```pascal
class function BuildSuccess(const aProviderName, aUserName: string; const aRedirectURL: string = '/dashboard'; const aUserEmail: string = ''): string;
class function BuildError(const aProviderName, aErrorMessage : string): string;
class function BuildLoading(const aProviderName: string): string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
static UnicodeString __fastcall BuildSuccess(const UnicodeString aProviderName, const UnicodeString aUserName, const UnicodeString aRedirectURL = '/dashboard', const UnicodeString aUserEmail = '');
static UnicodeString __fastcall BuildError(const UnicodeString aProviderName, const UnicodeString aErrorMessage);
static UnicodeString __fastcall BuildLoading(const UnicodeString aProviderName);
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

