# TsgcPlannerICalSubscription

unit: sgcPlannerWS_ICal

Add `sgcPlannerWS_ICal` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Busy: Boolean (read-only)` | `Boolean` | `__property bool Busy /* read-only */;` |
| `HTTPClient: TsgcHTTP1Client (read-only)` | `TsgcHTTP1Client` | `__property TsgcHTTP1Client * HTTPClient /* read-only */;` |
| `LastRefreshTime: TDateTime (read-only)` | `TDateTime` | `__property System::TDateTime LastRefreshTime /* read-only */;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Data: TsgcPlannerData` | [TsgcPlannerData](../types/TsgcPlannerData.md) | `__property TsgcPlannerData * Data;` |
| `IdPrefix: string` | `string` | `__property UnicodeString IdPrefix;` |
| `MaxSize: Integer` | `Integer` | `__property int MaxSize;` |
| `RefreshInterval: Integer` | `Integer` | `__property int RefreshInterval;` |
| `TLSOptions: TsgcHTTPTLS_Options` | `TsgcHTTPTLS_Options` | `__property TsgcHTTPTLS_Options * TLSOptions;` |
| `URL: string` | `string` | `__property UnicodeString URL;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnError: TsgcPlannerWSErrorEvent` | [TsgcPlannerWSErrorEvent](../types/TsgcPlannerWSErrorEvent.md) | `__property TsgcPlannerWSErrorEvent OnError;` |
| `OnImportWarning: TsgcPlannerICalWarningEvent` | [TsgcPlannerICalWarningEvent](../types/TsgcPlannerICalWarningEvent.md) | `__property TsgcPlannerICalWarningEvent OnImportWarning;` |
| `OnRefreshed: TsgcPlannerICalRefreshedEvent` | [TsgcPlannerICalRefreshedEvent](../types/TsgcPlannerICalRefreshedEvent.md) | `__property TsgcPlannerICalRefreshedEvent OnRefreshed;` |

## Methods

Delphi

```pascal
function Refresh: Boolean;
function RefreshAsync: Boolean;
function IsSubscriptionItem(aItem: TsgcPlannerItem): Boolean;
```

C++Builder

```cpp
bool __fastcall Refresh();
bool __fastcall RefreshAsync();
bool __fastcall IsSubscriptionItem(TsgcPlannerItem * aItem);
```

