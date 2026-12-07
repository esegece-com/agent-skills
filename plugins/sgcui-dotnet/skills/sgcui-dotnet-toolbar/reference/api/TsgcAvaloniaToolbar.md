# TsgcAvaloniaToolbar

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar.Avalonia
host: Avalonia
delphi: TsgcVCLToolbar, TsgcFMXToolbar (unit sgcToolbar_VCL)

Add `using esegece.sgcToolbar;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcToolbar_VCL

**TsgcVCLToolbar** is the VCL toolbar, Windows only. It is aligned to the top by default and shows its Items from left to right: see Item kinds. It handles the mouse, the keyboard, the hints of the items, the dropdown menus and the overflow menu. Its height follows ButtonSize and Padding, multiplied by PPI / 96.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaToolbar x:Name="AvaloniaToolbar1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcAvaloniaToolbar` |
| `ButtonSizeProperty` | `int` | `TsgcAvaloniaToolbar` |
| `PaddingProperty` | `int` | `TsgcAvaloniaToolbar` |
| `ShowCaptionsProperty` | `bool` | `TsgcAvaloniaToolbar` |
| `SpacingProperty` | `int` | `TsgcAvaloniaToolbar` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaToolbar` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | Colour of the focus ring and of a toggle that is down, as $AARRGGBB. 0 (default) uses the accent of the theme. |
| `int ButtonSize { get; set; }` | `int` | Height of a button, and width of a button without a caption, in logical pixels. Default 32. |
| `uint FrameCount { get; }` | `uint` | |
| `IList<IImage> Images { get; set; }` | `IList<IImage>` | The image list of the item ImageIndex. Every image is converted once to straight ARGB and cached until the list changes. See Images and glyphs. |
| `TsgcToolbarItems Items { get; }` | [TsgcToolbarItems](../types/TsgcToolbarItems.md) | The items, in display order. See TsgcToolbarItems. |
| `int MaxFPS { get; set; }` | `int` | The frame pacing limit of the sgcUICore control base. |
| `TsgcToolbarModel Model { get; }` | [TsgcToolbarModel](../types/TsgcToolbarModel.md) | The model of the bar. See TsgcToolbarModel. |
| `TsgcToolbarItemEvent OnItemClick { get; set; }` | [TsgcToolbarItemEvent](../types/TsgcToolbarItemEvent.md) | An enabled button, toggle or dropdown was clicked, tapped, chosen in the overflow menu or activated with Enter or Space. Down of a toggle has already changed. The item OnClick or its Action runs after this event. |
| `ContextMenu OverflowMenu { get; }` | `ContextMenu` | The menu of the overflow button, rebuilt every time it is shown. Not in the Community edition. See Overflow. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `int Padding { get; set; }` | `int` | Space around the buttons in logical pixels. The height of the bar is ButtonSize plus two times Padding. Default 6. |
| `bool ShowCaptions { get; set; }` | `bool` | Draws the caption next to the icon. When False the buttons with an icon show only the icon and the caption becomes the hint. An item without Glyph and ImageIndex always shows its caption. Default True. |
| `int Spacing { get; set; }` | `int` | Gap between two items in logical pixels. Default 4. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault (default, follows the application theme), utLight, utDark or utCustom, which uses the light colours. See Themes. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ClickItem(int aIndex)` | `void` | Activates an item as a click would: flips a toggle, fires OnItemClick, runs the item OnClick or its Action and shows the menu of a dropdown. |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `int CommandCount()` | `int` | |
| `void ContentChanged()` | `void` | |
| `bool ExecuteCommand(int aIndex)` | `bool` | |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `bool GetCommand(int aIndex, ref TsgcUICommandInfo aInfo)` | `bool` | |
| `bool GetCommandImage(int aIndex, out TsgcUIARGBBuffer aImage)` | `bool` | |
| `bool HitTest(Point point)` | `bool` | |
| `int ItemAtPos(double X, double Y)` | `int` | The index of the item at a point of the control, CS_TOOLBAR_HIT_OVERFLOW (-2) for the overflow button or CS_TOOLBAR_HIT_NONE (-1). Separators and spacers are never hit. |
| `Rect ItemRect(int aIndex)` | `Rect` | The rectangle of an item in control coordinates, or an empty rectangle when the item is not on the bar. |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `Rect OverflowRect()` | `Rect` | The rectangle of the overflow button, empty when there is no overflow. |
| `void OverlayChanged()` | `void` | |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `void UpdateCommands()` | `void` | |

