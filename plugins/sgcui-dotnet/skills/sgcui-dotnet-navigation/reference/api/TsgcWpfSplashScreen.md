# TsgcWpfSplashScreen

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.Wpf
host: Wpf
delphi: TsgcVCLSplashScreen, TsgcFMXSplashScreen (unit sgcNavigation_Busy_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Busy_VCL. **Package:** sgcNavigationVCL (runtime), on the **SGC Navigation** palette page. .NET: TsgcWinFormsSplashScreen.

The VCL splash screen, Windows only: a non visual component that shows a themed window with a logo, a title, a version, a message and a progress bar while the application starts, and fades it out. See Splash Screen for the behaviour in detail.

The splash screen is in every edition of sgcNavigation, Community included.

The splash is a borderless layered tool window with rounded corners, centred on the monitor of the mouse pointer. Dropped on the main form with AutoShow True, it shows at run time while the form is created and hides once the form is visible and MinimumTime has passed. Created in the project file on nil, it shows with Show and hides with Hide; freeing it hides it at once. A change of Message or Progress repaints the splash at once, also before the message loop runs.

### .NET

The WinForms class is **TsgcWinFormsSplashScreen** in the esegece.sgcNavigation namespace, with an Image Logo, Show, Hide and the same splash properties. It has no AutoShow: call Show and Hide. See .NET Classes.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Animate { get; set; }` | `bool` | Fades out in 200 ms. True by default. |
| `TsgcSplashController Controller { get; }` | [TsgcSplashController](../types/TsgcSplashController.md) | Public, read only. The framework neutral controller and the window while it shows. |
| `string Footer { get; set; }` | `string` | The texts. An empty Message shows "Loading". |
| `int Height { get; set; }` | `int` | 480 by 300 logical pixels by default. |
| `ImageSource Logo { get; set; }` | `ImageSource` | The image at the top, up to 96 by 96 pixels. |
| `string Message { get; set; }` | `string` | The texts. An empty Message shows "Loading". |
| `int MinimumTime { get; set; }` | `int` | The minimum time on screen in milliseconds, 1000 by default. |
| `int Progress { get; set; }` | `int` | The progress bar, hidden by default. Progress -1 (default) slides a segment, 0 to 100 fills the bar. |
| `bool ShowProgress { get; set; }` | `bool` | The progress bar, hidden by default. Progress -1 (default) slides a segment, 0 to 100 fills the bar. |
| `Window SplashWindow { get; }` | `Window` | |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault (default) follows the application theme and preset. |
| `string Title { get; set; }` | `string` | The texts. An empty Message shows "Loading". |
| `bool Topmost { get; set; }` | `bool` | Keeps the splash above the windows of other applications. False by default. |
| `string Version { get; set; }` | `string` | The texts. An empty Message shows "Loading". |
| `int Width { get; set; }` | `int` | 480 by 300 logical pixels by default. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `void Hide()` | `void` | Hides the splash once MinimumTime has passed, with a fade. |
| `void Show()` | `void` | Shows the splash. |
| `bool Showing()` | `bool` | True while the splash is on screen. |

