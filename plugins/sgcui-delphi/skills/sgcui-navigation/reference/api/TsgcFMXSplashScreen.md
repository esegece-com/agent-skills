# TsgcFMXSplashScreen

unit: sgcNavigation_Busy_FMX

Add `sgcNavigation_Busy_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Busy_FMX. **Package:** sgcNavigationFMX (runtime), on the **SGC Navigation** palette page. .NET: TsgcWpfSplashScreen and TsgcAvaloniaSplashScreen.

The FireMonkey splash screen: a non visual component that shows a themed window with a logo, a title, a version, a message and a progress bar while the application starts, and fades it out. See Splash Screen for the behaviour in detail.

The splash screen is in every edition of sgcNavigation, Community included.

On the desktop the splash is a borderless transparent form centred on the main screen. On Android and iOS it is a full screen form that shows after the launch screen of the system. With AutoShow the splash shows while the owner form is created and hides through the OnShow event of that form, which it chains, so an OnShow handler of the form still runs.

### Example

```pascal
procedure TMainForm.FormCreate(Sender: TObject);
begin
  // sgcSplash, a TsgcFMXSplashScreen with AutoShow True, is on screen here
  sgcSplash.ShowProgress := True;
  sgcSplash.Message := 'Opening the database';
  sgcSplash.Progress := 40;
  OpenDatabase;
  sgcSplash.Message := 'Loading the settings';
  sgcSplash.Progress := 90;
  LoadSettings;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Controller: TsgcSplashController (read-only)` | [TsgcSplashController](../types/TsgcSplashController.md) | `__property TsgcSplashController * Controller /* read-only */;` | Public, read only. The framework neutral controller and the window while it shows. |
| `Window: TsgcFMXSplashWindow (read-only)` | [TsgcFMXSplashWindow](../types/TsgcFMXSplashWindow.md) | `__property TsgcFMXSplashWindow * Window /* read-only */;` | Public, read only. The framework neutral controller and the window while it shows. |
| `AutoShow: Boolean` | `Boolean` | `__property bool AutoShow;` | Shows the splash at run time while the owner form is created and hides it once the form is shown. True by default. |
| `Logo: TBitmap` | `TBitmap` | `__property TBitmap * Logo;` | The image at the top, up to 96 by 96 pixels. |
| `Title: string` | `string` | `__property UnicodeString Title;` | The texts. An empty Message shows "Loading". |
| `Version: string` | `string` | `__property UnicodeString Version;` | The texts. An empty Message shows "Loading". |
| `Message: string` | `string` | `__property UnicodeString Message;` | The texts. An empty Message shows "Loading". |
| `Footer: string` | `string` | `__property UnicodeString Footer;` | The texts. An empty Message shows "Loading". |
| `ShowProgress: Boolean` | `Boolean` | `__property bool ShowProgress;` | The progress bar, hidden by default. Progress -1 (default) slides a segment, 0 to 100 fills the bar. |
| `Progress: Integer` | `Integer` | `__property int Progress;` | The progress bar, hidden by default. Progress -1 (default) slides a segment, 0 to 100 fills the bar. |
| `Width: Integer` | `Integer` | `__property int Width;` | 480 by 300 by default. |
| `Height: Integer` | `Integer` | `__property int Height;` | 480 by 300 by default. |
| `MinimumTime: Integer` | `Integer` | `__property int MinimumTime;` | The minimum time on screen in milliseconds, 1000 by default. |
| `Animate: Boolean` | `Boolean` | `__property bool Animate;` | Fades out in 200 ms. True by default. |
| `Topmost: Boolean` | `Boolean` | `__property bool Topmost;` | Keeps the splash above the windows of other applications. False by default. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default) follows the application theme and preset. |

## Methods

Delphi

```pascal
procedure Show;
procedure Hide;
function Showing: Boolean;
function RightToLeft: Boolean;
```

C++Builder

```cpp
void __fastcall Show();
void __fastcall Hide();
bool __fastcall Showing();
bool __fastcall RightToLeft();
```

| Methods | Description |
| --- | --- |
| `Show` | Shows the splash. |
| `Hide` | Hides the splash once MinimumTime has passed, with a fade. |
| `Showing` | True while the splash is on screen. |
| `RightToLeft` | True when the splash is mirrored. |

## Method details

### Show

Shows the splash.

```pascal
procedure Show;
```

```cpp
void __fastcall Show();
```

### Hide

Hides the splash once MinimumTime has passed, with a fade.

```pascal
procedure Hide;
```

```cpp
void __fastcall Hide();
```

### Showing

True while the splash is on screen.

```pascal
function Showing: Boolean;
```

```cpp
bool __fastcall Showing();
```

### RightToLeft

True when the splash is mirrored.

```pascal
function RightToLeft: Boolean;
```

```cpp
bool __fastcall RightToLeft();
```

