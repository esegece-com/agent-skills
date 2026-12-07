# TsgcVCLSplashView

kind: class
unit: sgcNavigation_Busy_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `Splash: TsgcVCLSplashScreen (read-only)` | `TsgcVCLSplashScreen` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `MaxFPS: Integer` | `Integer` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Methods

```pascal
procedure Announce(const aText: string);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

