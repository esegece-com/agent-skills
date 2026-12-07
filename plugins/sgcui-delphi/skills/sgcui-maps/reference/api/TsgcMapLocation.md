# TsgcMapLocation

unit: sgcMaps_Location

Add `sgcMaps_Location` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcMaps_Location

The position of the device. It wraps the TLocationSensor of System.Sensors, so it needs Delphi XE6 or later and works in VCL and FireMonkey applications: Windows uses the Windows Location API, and Android, iOS and macOS (Delphi 10.4 or later, see Platforms) use their native location services. It is not available on Linux, where System.Sensors has no implementation and the unit compiles empty.

The component knows no map. **OnLocationChanged** reports every reading, and **UpdateMarker** and **UpdateAccuracyCircle** keep a position marker and an accuracy circle in the collections of a map. With **FollowMode** set to mfmCenter every reading also raises **OnFollow**, where the application centers its map.

### Permissions

- Android: declare ACCESS_FINE_LOCATION in the Uses Permissions of the project options, and request it at runtime before setting Active to True, with **RequestPermission** or with PermissionsService.RequestPermissions.
- iOS and macOS: add the location usage description keys to the version information of the project.

### Example: Showing and following the position

```pascal
procedure TForm1.chkFollowClick(Sender: TObject);
begin
  if chkFollow.Checked then
    sgcMapLocation1.FollowMode := mfmCenter
  else
    sgcMapLocation1.FollowMode := mfmNone;
  sgcMapLocation1.Active := True;
end;

procedure TForm1.sgcMapLocation1LocationChanged(Sender: TObject;
  aLatitude, aLongitude, aAccuracy, aHeading, aSpeed: Double);
begin
  // keeps a "my location" marker and its accuracy circle on the map
  sgcMapLocation1.UpdateMarker(sgcVCLMap1.Markers);
  sgcMapLocation1.UpdateAccuracyCircle(sgcVCLMap1.Circles);
end;

procedure TForm1.sgcMapLocation1Follow(Sender: TObject;
  aLatitude, aLongitude: Double);
begin
  sgcVCLMap1.SetCenter(aLatitude, aLongitude);
end;

procedure TForm1.btnSimulateClick(Sender: TObject);
begin
  // a fixed position with an accuracy of 15 meters, for testing
  sgcMapLocation1.SimulateLocation(40.4168, -3.7038, 15);
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Available: Boolean (read-only)` | `Boolean` | `__property bool Available /* read-only */;` | Whether the device has a location sensor. Read only. |
| `HasLocation: Boolean (read-only)` | `Boolean` | `__property bool HasLocation /* read-only */;` | Whether a reading has arrived. Read only. |
| `LastLatitude: Double (read-only)` | `Double` | `__property double LastLatitude /* read-only */;` | The last reading. Read only. |
| `LastLongitude: Double (read-only)` | `Double` | `__property double LastLongitude /* read-only */;` | The last reading. Read only. |
| `LastAccuracy: Double (read-only)` | `Double` | `__property double LastAccuracy /* read-only */;` | The last reading. Read only. |
| `LastHeading: Double (read-only)` | `Double` | `__property double LastHeading /* read-only */;` | The last reading. Read only. |
| `LastSpeed: Double (read-only)` | `Double` | `__property double LastSpeed /* read-only */;` | The last reading. Read only. |
| `LastTimestamp: TDateTime (read-only)` | `TDateTime` | `__property System::TDateTime LastTimestamp /* read-only */;` | The last reading. Read only. |
| `TrackCount: Integer (read-only)` | `Integer` | `__property int TrackCount /* read-only */;` | State of the simulated track loaded with LoadTrack. Read only. |
| `TrackIndex: Integer (read-only)` | `Integer` | `__property int TrackIndex /* read-only */;` | State of the simulated track loaded with LoadTrack. Read only. |
| `TrackIntervalMs: Integer (read-only)` | `Integer` | `__property int TrackIntervalMs /* read-only */;` | State of the simulated track loaded with LoadTrack. Read only. |
| `TrackAccuracy: Double (read-only)` | `Double` | `__property double TrackAccuracy /* read-only */;` | State of the simulated track loaded with LoadTrack. Read only. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Starts or stops the location sensor. |
| `Accuracy: Double` | `Double` | `__property double Accuracy;` | Desired accuracy of the sensor, in meters. |
| `Distance: Double` | `Double` | `__property double Distance;` | Minimum movement, in meters, between two reported readings. |
| `FollowMode: TsgcMapLocationFollowMode` | [TsgcMapLocationFollowMode](../types/TsgcMapLocationFollowMode.md) | `__property TsgcMapLocationFollowMode FollowMode;` | mfmCenter raises OnFollow after every reading. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnLocationChanged: TsgcMapLocationChangedEvent` | [TsgcMapLocationChangedEvent](../types/TsgcMapLocationChangedEvent.md) | `__property TsgcMapLocationChangedEvent OnLocationChanged;` | A new reading: latitude, longitude, accuracy, heading and speed. |
| `OnFollow: TsgcMapLocationFollowEvent` | [TsgcMapLocationFollowEvent](../types/TsgcMapLocationFollowEvent.md) | `__property TsgcMapLocationFollowEvent OnFollow;` | With FollowMode = mfmCenter, raised after OnLocationChanged with the position to center on. |
| `OnStateChanged: TsgcMapLocationStateChangedEvent` | [TsgcMapLocationStateChangedEvent](../types/TsgcMapLocationStateChangedEvent.md) | `__property TsgcMapLocationStateChangedEvent OnStateChanged;` | The sensor was started or stopped. |
| `OnError: TsgcMapLocationErrorEvent` | [TsgcMapLocationErrorEvent](../types/TsgcMapLocationErrorEvent.md) | `__property TsgcMapLocationErrorEvent OnError;` | The sensor reported an error. |
| `OnPermissionResult: TsgcMapLocationPermissionEvent` | [TsgcMapLocationPermissionEvent](../types/TsgcMapLocationPermissionEvent.md) | `__property TsgcMapLocationPermissionEvent OnPermissionResult;` | The answer to RequestPermission. |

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

| Methods | Description |
| --- | --- |
| `SimulateLocation` | Reports a position as if the sensor had read it, for testing. |
| `LoadTrack` | Loads a list of points, for example the points of a route, to simulate a journey. |
| `StepTrack` | Reports the next point of the loaded track. False at the end of the track. |
| `ResetTrack` | Goes back to the first point of the track. |
| `UpdateMarker` | Adds or moves the position marker, identified by its Tag. |
| `UpdateAccuracyCircle` | Adds or updates a circle with the radius of the accuracy. |
| `RequestPermission` | Requests the location permission on Android. The answer arrives in OnPermissionResult. |

## Method details

### SimulateLocation

Reports a position as if the sensor had read it, for testing.

```pascal
procedure SimulateLocation(aLatitude, aLongitude: Double; aAccuracy: Double = 0; aHeading: Double = -1; aSpeed: Double = -1);
```

```cpp
void __fastcall SimulateLocation(double aLatitude, double aLongitude, double aAccuracy = 0, double aHeading = -1, double aSpeed = -1);
```

### LoadTrack

Loads a list of points, for example the points of a route, to simulate a journey.

```pascal
procedure LoadTrack(const aPoints: array of TsgcMapCoord; aIntervalMs: Integer = 1000; aAccuracy: Double = 10);
```

```cpp
void __fastcall LoadTrack(const TsgcMapCoord *aPoints, const NativeInt aPoints_High, int aIntervalMs = 1000, double aAccuracy = 10);
```

### StepTrack

Reports the next point of the loaded track. False at the end of the track.

```pascal
function StepTrack: Boolean;
```

```cpp
bool __fastcall StepTrack();
```

### ResetTrack

Goes back to the first point of the track.

```pascal
procedure ResetTrack;
```

```cpp
void __fastcall ResetTrack();
```

### UpdateMarker

Adds or moves the position marker, identified by its Tag.

```pascal
procedure UpdateMarker(aMarkers: TsgcMapMarkers; aTag: Integer = CS_SGC_MAP_LOCATION_TAG);
```

```cpp
void __fastcall UpdateMarker(TsgcMapMarkers * aMarkers, int aTag = CS_SGC_MAP_LOCATION_TAG);
```

### UpdateAccuracyCircle

Adds or updates a circle with the radius of the accuracy.

```pascal
procedure UpdateAccuracyCircle(aCircles: TsgcMapCircles; aTag: Integer = CS_SGC_MAP_LOCATION_CIRCLE_TAG);
```

```cpp
void __fastcall UpdateAccuracyCircle(TsgcMapCircles * aCircles, int aTag = CS_SGC_MAP_LOCATION_CIRCLE_TAG);
```

### RequestPermission

Requests the location permission on Android. The answer arrives in OnPermissionResult.

```pascal
procedure RequestPermission;
```

```cpp
void __fastcall RequestPermission();
```

