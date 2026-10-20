# TsgcMapLocation

unit: sgcMaps_Location

Add `sgcMaps_Location` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Available: Boolean (read-only)` | `Boolean` | `__property bool Available /* read-only */;` |
| `HasLocation: Boolean (read-only)` | `Boolean` | `__property bool HasLocation /* read-only */;` |
| `LastLatitude: Double (read-only)` | `Double` | `__property double LastLatitude /* read-only */;` |
| `LastLongitude: Double (read-only)` | `Double` | `__property double LastLongitude /* read-only */;` |
| `LastAccuracy: Double (read-only)` | `Double` | `__property double LastAccuracy /* read-only */;` |
| `LastHeading: Double (read-only)` | `Double` | `__property double LastHeading /* read-only */;` |
| `LastSpeed: Double (read-only)` | `Double` | `__property double LastSpeed /* read-only */;` |
| `LastTimestamp: TDateTime (read-only)` | `TDateTime` | `__property System::TDateTime LastTimestamp /* read-only */;` |
| `TrackCount: Integer (read-only)` | `Integer` | `__property int TrackCount /* read-only */;` |
| `TrackIndex: Integer (read-only)` | `Integer` | `__property int TrackIndex /* read-only */;` |
| `TrackIntervalMs: Integer (read-only)` | `Integer` | `__property int TrackIntervalMs /* read-only */;` |
| `TrackAccuracy: Double (read-only)` | `Double` | `__property double TrackAccuracy /* read-only */;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Accuracy: Double` | `Double` | `__property double Accuracy;` |
| `Distance: Double` | `Double` | `__property double Distance;` |
| `FollowMode: TsgcMapLocationFollowMode` | [TsgcMapLocationFollowMode](../types/TsgcMapLocationFollowMode.md) | `__property TsgcMapLocationFollowMode FollowMode;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnLocationChanged: TsgcMapLocationChangedEvent` | [TsgcMapLocationChangedEvent](../types/TsgcMapLocationChangedEvent.md) | `__property TsgcMapLocationChangedEvent OnLocationChanged;` |
| `OnFollow: TsgcMapLocationFollowEvent` | [TsgcMapLocationFollowEvent](../types/TsgcMapLocationFollowEvent.md) | `__property TsgcMapLocationFollowEvent OnFollow;` |
| `OnStateChanged: TsgcMapLocationStateChangedEvent` | [TsgcMapLocationStateChangedEvent](../types/TsgcMapLocationStateChangedEvent.md) | `__property TsgcMapLocationStateChangedEvent OnStateChanged;` |
| `OnError: TsgcMapLocationErrorEvent` | [TsgcMapLocationErrorEvent](../types/TsgcMapLocationErrorEvent.md) | `__property TsgcMapLocationErrorEvent OnError;` |
| `OnPermissionResult: TsgcMapLocationPermissionEvent` | [TsgcMapLocationPermissionEvent](../types/TsgcMapLocationPermissionEvent.md) | `__property TsgcMapLocationPermissionEvent OnPermissionResult;` |

## Methods

Delphi

```pascal
procedure SimulateLocation(aLatitude, aLongitude: Double; aAccuracy: Double = 0; aHeading: Double = -1; aSpeed: Double = -1);
procedure LoadTrack(const aPoints: array of TsgcMapCoord; aIntervalMs: Integer = 1000; aAccuracy: Double = 10);
function StepTrack: Boolean;
procedure ResetTrack;
procedure UpdateMarker(aMarkers: TsgcMapMarkers; aTag: Integer = CS_SGC_MAP_LOCATION_TAG);
procedure UpdateAccuracyCircle(aCircles: TsgcMapCircles; aTag: Integer = CS_SGC_MAP_LOCATION_CIRCLE_TAG);
procedure RequestPermission;
```

C++Builder

```cpp
void __fastcall SimulateLocation(double aLatitude, double aLongitude, double aAccuracy = 0, double aHeading = -1, double aSpeed = -1);
void __fastcall LoadTrack(const TsgcMapCoord *aPoints, const NativeInt aPoints_High, int aIntervalMs = 1000, double aAccuracy = 10);
bool __fastcall StepTrack();
void __fastcall ResetTrack();
void __fastcall UpdateMarker(TsgcMapMarkers * aMarkers, int aTag = CS_SGC_MAP_LOCATION_TAG);
void __fastcall UpdateAccuracyCircle(TsgcMapCircles * aCircles, int aTag = CS_SGC_MAP_LOCATION_CIRCLE_TAG);
void __fastcall RequestPermission();
```

