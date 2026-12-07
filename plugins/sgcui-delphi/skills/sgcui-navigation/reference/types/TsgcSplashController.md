# TsgcSplashController

kind: class
unit: sgcNavigation_Splash

## Properties

| Delphi | Type |
| --- | --- |
| `Opacity: Double (read-only)` | `Double` |
| `Phase: Double (read-only)` | `Double` |
| `Hiding: Boolean (read-only)` | `Boolean` |
| `Showing: Boolean (read-only)` | `Boolean` |
| `Layout: TsgcSplashLayout (read-only)` | [TsgcSplashLayout](./TsgcSplashLayout.md) |
| `TimerInterval: Integer (read-only)` | `Integer` |
| `Title: string` | `string` |
| `Version: string` | `string` |
| `Message: string` | `string` |
| `Footer: string` | `string` |
| `ShowProgress: Boolean` | `Boolean` |
| `Progress: Integer` | `Integer` |
| `Width: Integer` | `Integer` |
| `Height: Integer` | `Integer` |
| `MinimumTime: Integer` | `Integer` |
| `Animate: Boolean` | `Boolean` |

## Methods

```pascal
procedure Shown(aNowMs: Cardinal);
procedure Hide(aNowMs: Cardinal);
procedure Tick(aNowMs: Cardinal);
procedure AssignLayout(const aLayout: TsgcSplashLayout);
function DisplayMessage: string;
function UseAnimation: Boolean;
```

