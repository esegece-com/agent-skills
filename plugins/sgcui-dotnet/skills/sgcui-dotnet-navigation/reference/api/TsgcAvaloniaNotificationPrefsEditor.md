# TsgcAvaloniaNotificationPrefsEditor

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.Avalonia
host: Avalonia
delphi: TsgcVCLNotificationPrefsEditor, TsgcFMXNotificationPrefsEditor (unit sgcNavigation_NotifyPrefs_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_NotifyPrefs_VCL. **Package:** sgcNavigationVCL (runtime), on the **SGC Navigation** palette page. .NET: TsgcWinFormsNotificationPrefsEditor.

The VCL notification preferences editor, Windows only: a table that shows and edits a TsgcNotificationPreferences. The header row names the offered channels (In app, Pop-up, Email, Push, as set in Channels), and each category is a row with its Caption, or its Name, and one check box per channel. A click or Space writes the new value into the preferences at once, so there is no Save button, and fires OnToggle. See Notification Preferences.

The preferences editor is in every edition of sgcNavigation, Community included.

The control descends from TsgcUIVCLControl and owns a framework neutral TsgcNotificationPrefsEditorModel, public in EditorModel, with the cells, the layout, the hit test, the focus and the keyboard; TsgcFMXNotificationPrefsEditor uses the same model. The editor does not scroll: rows below its height are clipped, so give it room for every category. It publishes the properties and the event below plus Align, Anchors, BiDiMode, Enabled, Font, ParentBiDiMode, TabOrder, TabStop (True by default) and Visible.

### Mouse and keyboard

A click on a cell focuses and toggles it. The arrow keys move the focus between the cells, Home and End go to the first and the last channel of the row, and Space toggles the focused cell. A key with no focused cell focuses the first cell. The focus ring shows while the editor has the focus, unless a click gave it the focus and no key was used since. In right to left layouts (BiDiMode bdRightToLeft) the base control mirrors the canvas, the mouse and the accessible bounds, and the Left and Right keys keep their visual meaning.

The editor is a UI Automation table whose cells are check boxes named after the category and the channel, and a toggle raises the toggle event on the cell. The channel names and the header come from the sgcNavigation language packs. See Accessibility and Localization.

### .NET

The WinForms class is **TsgcWinFormsNotificationPrefsEditor**, with the editor model TsgcNotificationPrefsEditorModel, in the esegece.sgcNavigation namespace. See .NET Classes.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaNotificationPrefsEditor x:Name="AvaloniaNotificationPrefsEditor1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `RowHeightProperty` | `int` | `TsgcAvaloniaNotificationPrefsEditor` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaNotificationPrefsEditor` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcNotificationPrefsEditorModel EditorModel { get; }` | [TsgcNotificationPrefsEditorModel](../types/TsgcNotificationPrefsEditorModel.md) | Public, read only. RowCount, ColumnCount, RowCategory(aRow), ColumnChannel(aColumn), IsChecked(aRow, aColumn), Toggle(aRow, aColumn), FocusRow, FocusColumn and the rectangles of the last layout. |
| `uint FrameCount { get; }` | `uint` | |
| `int MaxFPS { get; set; }` | `int` | |
| `TsgcNotificationToggleEvent OnToggle { get; set; }` | [TsgcNotificationToggleEvent](../types/TsgcNotificationToggleEvent.md) | TsgcNotificationToggleEvent(Sender, aCategory, aChannel, aValue). A cell was toggled by a click, Space or UI Automation. The new value is already stored in Preferences, which also fires its OnChange. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `TsgcNotificationPreferences Preferences { get; set; }` | `TsgcNotificationPreferences` | The categories, channels and values shown and edited. Not owned. A change made from code, for example LoadFromFile, shows at once. |
| `int RowHeight { get; set; }` | `int` | The height of every row, the header row too, in logical pixels. Default 36. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault by default, the application theme. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `void ContentChanged()` | `void` | |
| `void Dispose()` | `void` | |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `bool HitTest(Point point)` | `bool` | |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |

