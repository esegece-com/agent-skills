# TsgcHTMLComponent_WebAuthnLogin

unit: sgcHTML_Component_WebAuthnLogin
Edition: All-Access

Add `sgcHTML_Component_WebAuthnLogin` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Mode: TsgcHTMLWebAuthnMode` | [TsgcHTMLWebAuthnMode](../types/TsgcHTMLWebAuthnMode.md) | `__property TsgcHTMLWebAuthnMode Mode;` |
| `RegisterURL: string` | `string` | `__property UnicodeString RegisterURL;` |
| `AuthenticateURL: string` | `string` | `__property UnicodeString AuthenticateURL;` |
| `CallbackURL: string` | `string` | `__property UnicodeString CallbackURL;` |
| `RegisterButtonText: string` | `string` | `__property UnicodeString RegisterButtonText;` |
| `AuthenticateButtonText: string` | `string` | `__property UnicodeString AuthenticateButtonText;` |
| `RegisterButtonStyle: TsgcHTMLButtonStyle` | [TsgcHTMLButtonStyle](../types/TsgcHTMLButtonStyle.md) | `__property TsgcHTMLButtonStyle RegisterButtonStyle;` |
| `AuthenticateButtonStyle: TsgcHTMLButtonStyle` | [TsgcHTMLButtonStyle](../types/TsgcHTMLButtonStyle.md) | `__property TsgcHTMLButtonStyle AuthenticateButtonStyle;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `Description: string` | `string` | `__property UnicodeString Description;` |
| `WebAuthnID: string` | `string` | `__property UnicodeString WebAuthnID;` |
| `ShowPasskeyIcon: Boolean` | `Boolean` | `__property bool ShowPasskeyIcon;` |
| `SuccessAlertClass: string` | `string` | `__property UnicodeString SuccessAlertClass;` |
| `ErrorAlertClass: string` | `string` | `__property UnicodeString ErrorAlertClass;` |
| `SuccessAlertStyle: TsgcHTMLAlertStyle` | [TsgcHTMLAlertStyle](../types/TsgcHTMLAlertStyle.md) | `__property TsgcHTMLAlertStyle SuccessAlertStyle;` |
| `ErrorAlertStyle: TsgcHTMLAlertStyle` | [TsgcHTMLAlertStyle](../types/TsgcHTMLAlertStyle.md) | `__property TsgcHTMLAlertStyle ErrorAlertStyle;` |
| `CustomScript: string` | `string` | `__property UnicodeString CustomScript;` |
| `PasskeyIconSize: string` | `string` | `__property UnicodeString PasskeyIconSize;` |
| `UsernameSelector: string` | `string` | `__property UnicodeString UsernameSelector;` |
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
class function Build(aMode: TsgcHTMLWebAuthnMode = wamBoth; const aRegisterURL: string = '/webauthn/'; const aAuthenticateURL: string = '/webauthn/authenticate'): string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
static UnicodeString __fastcall Build(TsgcHTMLWebAuthnMode aMode = wamBoth, const UnicodeString aRegisterURL = '/webauthn/', const UnicodeString aAuthenticateURL = '/webauthn/authenticate');
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

