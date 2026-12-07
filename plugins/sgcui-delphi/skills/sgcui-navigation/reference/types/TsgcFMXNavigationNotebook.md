# TsgcFMXNavigationNotebook

kind: class
unit: sgcNavigation_Tabs_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `Pages[aIndex: Integer]: TsgcFMXNavigationNotebookPage (read-only)` | [TsgcFMXNavigationNotebookPage](./TsgcFMXNavigationNotebookPage.md) |
| `PageCount: Integer (read-only)` | `Integer` |
| `ActivePageIndex: Integer` | `Integer` |
| `TabStrip: TsgcFMXNavigationTabs (read-only)` | [TsgcFMXNavigationTabs](./TsgcFMXNavigationTabs.md) |
| `ActivePage: TsgcFMXNavigationNotebookPage` | [TsgcFMXNavigationNotebookPage](./TsgcFMXNavigationNotebookPage.md) |
| `PageUsesTabColor: Boolean` | `Boolean` |
| `TabPosition: TsgcNavigationTabPosition` | [TsgcNavigationTabPosition](./TsgcNavigationTabPosition.md) |
| `TabTextOrientation: TsgcNavigationTabTextOrientation` | [TsgcNavigationTabTextOrientation](./TsgcNavigationTabTextOrientation.md) |
| `TabHeight: Integer` | `Integer` |
| `MultiLine: Boolean` | `Boolean` |
| `TabSizing: TsgcNavigationTabSizing` | [TsgcNavigationTabSizing](./TsgcNavigationTabSizing.md) |
| `TabMinWidth: Integer` | `Integer` |
| `TabMaxWidth: Integer` | `Integer` |
| `ShowListButton: Boolean` | `Boolean` |
| `Images: TCustomImageList` | `TCustomImageList` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `ActiveTabFont: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `ClipChildren: Boolean` | `Boolean` |
| `Enabled: Boolean` | `Boolean` |
| `Height` |  |
| `HitTest` |  |
| `Margins` |  |
| `Opacity` |  |
| `Padding` |  |
| `PopupMenu` |  |
| `Position` |  |
| `Size` |  |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `TabStop: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `Width` |  |
| `ParentShowHint: Boolean` | `Boolean` |
| `ShowHint: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnPageChanging: TsgcNavigationTabChangingEvent` | [TsgcNavigationTabChangingEvent](./TsgcNavigationTabChangingEvent.md) |
| `OnPageChange: TNotifyEvent` | `TNotifyEvent` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure GetChildren(Proc: TGetChildProc; Root: TComponent);
procedure SelectNextPage(aGoForward: Boolean);
```

