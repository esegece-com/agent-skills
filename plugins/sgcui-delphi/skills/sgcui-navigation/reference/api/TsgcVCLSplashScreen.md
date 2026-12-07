# TsgcVCLSplashScreen

unit: sgcNavigation_Busy_VCL

Add `sgcNavigation_Busy_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Busy_VCL. **Package:** sgcNavigationVCL (runtime), on the **SGC Navigation** palette page. .NET: TsgcWinFormsSplashScreen.

The VCL splash screen, Windows only: a non visual component that shows a themed window with a logo, a title, a version, a message and a progress bar while the application starts, and fades it out. See Splash Screen for the behaviour in detail.

The splash screen is in every edition of sgcNavigation, Community included.

The splash is a borderless layered tool window with rounded corners, centred on the monitor of the mouse pointer. Dropped on the main form with AutoShow True, it shows at run time while the form is created and hides once the form is visible and MinimumTime has passed. Created in the project file on nil, it shows with Show and hides with Hide; freeing it hides it at once. A change of Message or Progress repaints the splash at once, also before the message loop runs.

### Example

```pascal
procedure TMainForm.FormCreate(Sender: TObject);
begin
  // sgcSplash, a TsgcVCLSplashScreen with AutoShow True, is on screen here
  sgcSplash.ShowProgress := True;
  sgcSplash.Message := 'Opening the database';
  sgcSplash.Progress := 40;
  OpenDatabase;
  sgcSplash.Message := 'Loading the settings';
  sgcSplash.Progress := 90;
  LoadSettings;
end;
```

```cpp
void __fastcall TMainForm::FormCreate(TObject *Sender)
{
  // sgcSplash, a TsgcVCLSplashScreen with AutoShow True, is on screen here
  sgcSplash->ShowProgress = true;
  sgcSplash->Message = "Opening the database";
  sgcSplash->Progress = 40;
  OpenDatabase();
  sgcSplash->Message = "Loading the settings";
  sgcSplash->Progress = 90;
  LoadSettings();
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Controller: TsgcSplashController (read-only)` | [TsgcSplashController](../types/TsgcSplashController.md) | `__property TsgcSplashController * Controller /* read-only */;` | Public, read only. The framework neutral controller and the window while it shows. |
| `Window: TsgcVCLSplashWindow (read-only)` | [TsgcVCLSplashWindow](../types/TsgcVCLSplashWindow.md) | `__property TsgcVCLSplashWindow * Window /* read-only */;` | Public, read only. The framework neutral controller and the window while it shows. |
| `Animate: Boolean` | `Boolean` | `__property bool Animate;` | Fades out in 200 ms. True by default. |
| `AutoShow: Boolean` | `Boolean` | `__property bool AutoShow;` | Shows the splash at run time while the owner form is created and hides it once the form is shown. True by default. |
| `Footer: string` | `string` | `__property UnicodeString Footer;` | The texts. An empty Message shows "Loading". |
| `Height: Integer` | `Integer` | `__property int Height;` | 480 by 300 logical pixels by default. |
| `Logo: TPicture` | `TPicture` | `__property TPicture * Logo;` | The image at the top, up to 96 by 96 pixels. |
| `Message: string` | `string` | `__property UnicodeString Message;` | The texts. An empty Message shows "Loading". |
| `MinimumTime: Integer` | `Integer` | `__property int MinimumTime;` | The minimum time on screen in milliseconds, 1000 by default. |
| `Progress: Integer` | `Integer` | `__property int Progress;` | The progress bar, hidden by default. Progress -1 (default) slides a segment, 0 to 100 fills the bar. |
| `ShowProgress: Boolean` | `Boolean` | `__property bool ShowProgress;` | The progress bar, hidden by default. Progress -1 (default) slides a segment, 0 to 100 fills the bar. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default) follows the application theme and preset. |
| `Title: string` | `string` | `__property UnicodeString Title;` | The texts. An empty Message shows "Loading". |
| `Topmost: Boolean` | `Boolean` | `__property bool Topmost;` | Keeps the splash above the windows of other applications. False by default. |
| `Version: string` | `string` | `__property UnicodeString Version;` | The texts. An empty Message shows "Loading". |
| `Width: Integer` | `Integer` | `__property int Width;` | 480 by 300 logical pixels by default. |

## Methods

Delphi

```pascal
procedure Show;
procedure Hide;
function Showing: Boolean;
```

C++Builder

```cpp
void __fastcall Show();
void __fastcall Hide();
bool __fastcall Showing();
```

| Methods | Description |
| --- | --- |
| `Show` | Shows the splash. |
| `Hide` | Hides the splash once MinimumTime has passed, with a fade. |
| `Showing` | True while the splash is on screen. |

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

