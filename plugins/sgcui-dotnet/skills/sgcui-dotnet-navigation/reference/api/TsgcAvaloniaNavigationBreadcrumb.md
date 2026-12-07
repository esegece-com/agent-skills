# TsgcAvaloniaNavigationBreadcrumb

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.Avalonia
host: Avalonia
delphi: TsgcVCLNavigationBreadcrumb, TsgcFMXNavigationBreadcrumb (unit sgcNavigation_Tabs_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Tabs_VCL

**TsgcVCLNavigationBreadcrumb** is the VCL breadcrumb bar, for Windows, Win32 and Win64, every Delphi version. It owns a TsgcNavigationBreadcrumbModel and its controller. Every segment is a button with an optional icon and a caption, followed by a chevron that lists its children or by a separator. A chevron and the overflow button open a runtime TPopupMenu. Linked to a navigation bar with **NavigationBar**, the segments follow the selected item of the bar and its ancestors. The bar is on the **SGC Navigation** palette page and is aligned to the top by default. See Breadcrumb.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaNavigationBreadcrumb x:Name="AvaloniaNavigationBreadcrumb1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcAvaloniaNavigationBreadcrumb` |
| `AutoTruncateProperty` | `bool` | `TsgcAvaloniaNavigationBreadcrumb` |
| `EditReadOnlyProperty` | `bool` | `TsgcAvaloniaNavigationBreadcrumb` |
| `NavigationBarProperty` | `TsgcAvaloniaNavigationBar` | `TsgcAvaloniaNavigationBreadcrumb` |
| `PathDelimiterProperty` | `string` | `TsgcAvaloniaNavigationBreadcrumb` |
| `PathProperty` | `string` | `TsgcAvaloniaNavigationBreadcrumb` |
| `ShowRootIconProperty` | `bool` | `TsgcAvaloniaNavigationBreadcrumb` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaNavigationBreadcrumb` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | The theme of the bar. AccentColor 0 (default) uses the accent of the theme. |
| `bool AutoTruncate { get; set; }` | `bool` | A click on a segment removes the segments after it, default True. Not used while linked to a bar, where the click selects the item of the segment. |
| `TsgcNavigationBreadcrumbController Controller { get; }` | [TsgcNavigationBreadcrumbController](../types/TsgcNavigationBreadcrumbController.md) | Public. The breadcrumb model, also usable for the headless PNG and SVG output, and the controller with the mouse, keyboard and edit rules. |
| `bool EditReadOnly { get; set; }` | `bool` | When True the edit mode (click on the empty area, F4 or Ctrl+L) still opens so the full path can be selected and copied, but it cannot be edited. Enter or Esc close the editor without firing OnPathEdit. Default False. Registered edition. |
| `TextBox Editor { get; }` | `TextBox` | Public. The popup menu of the last list and the in-place TEdit of the edit mode, nil until first used. |
| `Popup EditorPopup { get; }` | `Popup` | |
| `uint FrameCount { get; }` | `uint` | |
| `IList<IImage> Images { get; set; }` | `IList<IImage>` | The image list of the ImageIndex of the segments. |
| `ContextMenu ListMenu { get; }` | `ContextMenu` | Public. The popup menu of the last list and the in-place TEdit of the edit mode, nil until first used. |
| `int MaxFPS { get; set; }` | `int` | |
| `TsgcNavigationBreadcrumbModel Model { get; }` | [TsgcNavigationBreadcrumbModel](../types/TsgcNavigationBreadcrumbModel.md) | Public. The breadcrumb model, also usable for the headless PNG and SVG output, and the controller with the mouse, keyboard and edit rules. |
| `TsgcAvaloniaNavigationBar NavigationBar { get; set; }` | `TsgcAvaloniaNavigationBar` | A TsgcVCLNavigationBar. The segments follow its selected item and its ancestors, and the children of a segment are the items one level below it. The link is cleared when the bar is freed. |
| `TsgcNavigationBreadcrumbChildrenEvent OnGetChildren { get; set; }` | [TsgcNavigationBreadcrumbChildrenEvent](../types/TsgcNavigationBreadcrumbChildrenEvent.md) | Fills the list of a chevron. aList is empty, or holds the children of the linked bar with the item index in Objects[]. Add, remove or rename lines. |
| `TsgcNavigationBreadcrumbListItemEvent OnListItemClick { get; set; }` | [TsgcNavigationBreadcrumbListItemEvent](../types/TsgcNavigationBreadcrumbListItemEvent.md) | An item of a chevron list was picked. |
| `TsgcNavigationBreadcrumbPathEditEvent OnPathEdit { get; set; }` | [TsgcNavigationBreadcrumbPathEditEvent](../types/TsgcNavigationBreadcrumbPathEditEvent.md) | The user committed a path in the edit mode. Set aAccept to False to refuse it, else the text becomes the Path. Registered edition. |
| `TsgcNavigationBreadcrumbSegmentEvent OnSegmentClick { get; set; }` | [TsgcNavigationBreadcrumbSegmentEvent](../types/TsgcNavigationBreadcrumbSegmentEvent.md) | A segment was clicked or activated with Enter. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `string Path { get; set; }` | `string` | The captions joined by PathDelimiter. Setting it splits the text into new segments, empty parts are skipped. Not stored, the Segments are. |
| `string PathDelimiter { get; set; }` | `string` | The delimiter of Path, '\' by default. |
| `TsgcNavigationBreadcrumbSegments Segments { get; }` | [TsgcNavigationBreadcrumbSegments](../types/TsgcNavigationBreadcrumbSegments.md) | The segments, a collection of TsgcNavigationBreadcrumbSegment: Caption, ImageIndex, Hint, Tag, Name and HasChildren. Segments.AddSegment(aCaption, aHasChildren) adds one and returns it. |
| `bool ShowRootIcon { get; set; }` | `bool` | The first segment shows its image, or a home glyph when it has none, default True. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | The theme of the bar. AccentColor 0 (default) uses the accent of the theme. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `void ContentChanged()` | `void` | |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `bool HitTest(Point point)` | `bool` | |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |

