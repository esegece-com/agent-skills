# TsgcVCLNavigationNotebook

kind: class
unit: sgcNavigation_Tabs_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `Pages[aIndex: Integer]: TsgcVCLNavigationNotebookPage (read-only)` | [TsgcVCLNavigationNotebookPage](./TsgcVCLNavigationNotebookPage.md) |
| `PageCount: Integer (read-only)` | `Integer` |
| `ActivePageIndex: Integer` | `Integer` |
| `TabStrip: TsgcVCLNavigationTabs (read-only)` | [TsgcVCLNavigationTabs](./TsgcVCLNavigationTabs.md) |
| `ActivePage: TsgcVCLNavigationNotebookPage` | [TsgcVCLNavigationNotebookPage](./TsgcVCLNavigationNotebookPage.md) |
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
| `TabStop: Boolean` | `Boolean` |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |
| `Enabled: Boolean` | `Boolean` |
| `ParentShowHint: Boolean` | `Boolean` |
| `PopupMenu` |  |
| `ShowHint: Boolean` | `Boolean` |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `Visible: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnPageChanging: TsgcNavigationTabChangingEvent` | [TsgcNavigationTabChangingEvent](./TsgcNavigationTabChangingEvent.md) |
| `OnPageChange: TNotifyEvent` | `TNotifyEvent` |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure GetChildren(Proc: TGetChildProc; Root: TComponent);
procedure SelectNextPage(aGoForward: Boolean);
```

