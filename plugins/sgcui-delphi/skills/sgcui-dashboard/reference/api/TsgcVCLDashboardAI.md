# TsgcVCLDashboardAI

unit: sgcDashboard_AI_VCL

Add `sgcDashboard_AI_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Tiles: TsgcDashboardAITiles (read-only)` | [TsgcDashboardAITiles](../types/TsgcDashboardAITiles.md) | `__property TsgcDashboardAITiles * Tiles /* read-only */;` |
| `LastTile: TsgcDashboardAITile (read-only)` | [TsgcDashboardAITile](../types/TsgcDashboardAITile.md) | `__property TsgcDashboardAITile * LastTile /* read-only */;` |
| `Busy: Boolean (read-only)` | `Boolean` | `__property bool Busy /* read-only */;` |
| `LastExplanation: string (read-only)` | `string` | `__property UnicodeString LastExplanation /* read-only */;` |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |
| `LastFilter: string (read-only)` | `string` | `__property UnicodeString LastFilter /* read-only */;` |
| `ApplyFilters: Boolean` | `Boolean` | `__property bool ApplyFilters;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Provider: TsgcUIAIProvider` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) | `__property TsgcUIAIProvider * Provider;` |
| `Dashboard: TComponent` | `TComponent` | `__property TComponent * Dashboard;` |
| `UseRuleBasedFallback: Boolean` | `Boolean` | `__property bool UseRuleBasedFallback;` |
| `Language: string` | `string` | `__property UnicodeString Language;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnBeforeAsk: TsgcUIAIBeforeAskEvent` | [TsgcUIAIBeforeAskEvent](../types/TsgcUIAIBeforeAskEvent.md) | `__property TsgcUIAIBeforeAskEvent OnBeforeAsk;` |
| `OnRoute: TsgcDashboardAIRouteEvent` | [TsgcDashboardAIRouteEvent](../types/TsgcDashboardAIRouteEvent.md) | `__property TsgcDashboardAIRouteEvent OnRoute;` |
| `OnApplied: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnApplied;` |
| `OnError: TsgcUIAIErrorEvent` | [TsgcUIAIErrorEvent](../types/TsgcUIAIErrorEvent.md) | `__property TsgcUIAIErrorEvent OnError;` |

## Methods

Delphi

```pascal
procedure CollectTiles;
function Route(const aQuestion: string; out aIndex: Integer; out aQuestionForTile: string): Boolean;
function Ask(const aQuestion: string): Boolean;
function AskAsync(const aQuestion: string): Boolean;
procedure Cancel;
procedure Undo;
function CanUndo: Boolean;
function GetBusy: Boolean;
function GetLastExplanation: string;
function GetLastError: string;
procedure GetSuggestions(aList: TStrings);
procedure GetFieldCatalog(aList: TStrings);
function GetTargetControl: TComponent;
procedure AddObserver(aObserver: TComponent);
procedure RemoveObserver(aObserver: TComponent);
procedure AIQueryStateChanged(aTarget: TComponent; aState: TsgcUIAIQueryState);
```

C++Builder

```cpp
void __fastcall CollectTiles();
bool __fastcall Route(const UnicodeString aQuestion, int &aIndex, UnicodeString &aQuestionForTile);
bool __fastcall Ask(const UnicodeString aQuestion);
bool __fastcall AskAsync(const UnicodeString aQuestion);
void __fastcall Cancel();
void __fastcall Undo();
bool __fastcall CanUndo();
bool __fastcall GetBusy();
UnicodeString __fastcall GetLastExplanation();
UnicodeString __fastcall GetLastError();
void __fastcall GetSuggestions(TStrings * aList);
void __fastcall GetFieldCatalog(TStrings * aList);
TComponent * __fastcall GetTargetControl();
void __fastcall AddObserver(TComponent * aObserver);
void __fastcall RemoveObserver(TComponent * aObserver);
void __fastcall AIQueryStateChanged(TComponent * aTarget, TsgcUIAIQueryState aState);
```

