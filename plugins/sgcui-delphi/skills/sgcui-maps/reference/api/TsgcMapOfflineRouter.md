# TsgcMapOfflineRouter

unit: sgcMaps_OfflineRouter

Add `sgcMaps_OfflineRouter` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |
| `VertexCount: Integer (read-only)` | `Integer` | `__property int VertexCount /* read-only */;` |
| `EdgeCount: Integer (read-only)` | `Integer` | `__property int EdgeCount /* read-only */;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `GraphFile: string` | `string` | `__property UnicodeString GraphFile;` |
| `Profile: TsgcMapOfflineRouterProfile` | [TsgcMapOfflineRouterProfile](../types/TsgcMapOfflineRouterProfile.md) | `__property TsgcMapOfflineRouterProfile Profile;` |

## Methods

Delphi

```pascal
procedure Open;
procedure Close;
function GetRoute(const aWaypoints: array of TsgcMapCoord; aRoute: TsgcMapRoute): Boolean;
```

C++Builder

```cpp
void __fastcall Open();
void __fastcall Close();
bool __fastcall GetRoute(const TsgcMapCoord *aWaypoints, const NativeInt aWaypoints_High, TsgcMapRoute * aRoute);
```

