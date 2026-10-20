# TsgcAvaloniaNavigationBreadcrumb

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.Avalonia
host: Avalonia
delphi: TsgcVCLNavigationBreadcrumb, TsgcFMXNavigationBreadcrumb (unit sgcNavigation_Tabs_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AutoTruncate { get; set; }` | `bool` |
| `TsgcNavigationBreadcrumbController Controller { get; }` | [TsgcNavigationBreadcrumbController](../types/TsgcNavigationBreadcrumbController.md) |
| `bool EditReadOnly { get; set; }` | `bool` |
| `TextBox Editor { get; }` | `TextBox` |
| `Popup EditorPopup { get; }` | `Popup` |
| `uint FrameCount { get; }` | `uint` |
| `IList<IImage> Images { get; set; }` | `IList<IImage>` |
| `ContextMenu ListMenu { get; }` | `ContextMenu` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcNavigationBreadcrumbModel Model { get; }` | [TsgcNavigationBreadcrumbModel](../types/TsgcNavigationBreadcrumbModel.md) |
| `TsgcAvaloniaNavigationBar NavigationBar { get; set; }` | `TsgcAvaloniaNavigationBar` |
| `TsgcNavigationBreadcrumbChildrenEvent OnGetChildren { get; set; }` | [TsgcNavigationBreadcrumbChildrenEvent](../types/TsgcNavigationBreadcrumbChildrenEvent.md) |
| `TsgcNavigationBreadcrumbListItemEvent OnListItemClick { get; set; }` | [TsgcNavigationBreadcrumbListItemEvent](../types/TsgcNavigationBreadcrumbListItemEvent.md) |
| `TsgcNavigationBreadcrumbPathEditEvent OnPathEdit { get; set; }` | [TsgcNavigationBreadcrumbPathEditEvent](../types/TsgcNavigationBreadcrumbPathEditEvent.md) |
| `TsgcNavigationBreadcrumbSegmentEvent OnSegmentClick { get; set; }` | [TsgcNavigationBreadcrumbSegmentEvent](../types/TsgcNavigationBreadcrumbSegmentEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `string Path { get; set; }` | `string` |
| `string PathDelimiter { get; set; }` | `string` |
| `TsgcNavigationBreadcrumbSegments Segments { get; }` | [TsgcNavigationBreadcrumbSegments](../types/TsgcNavigationBreadcrumbSegments.md) |
| `bool ShowRootIcon { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

