# TsgcNavigationBreadcrumbController

kind: class
unit: sgcNavigation_Breadcrumb

## Properties

| Delphi | Type |
| --- | --- |
| `Model: TsgcNavigationBreadcrumbModel (read-only)` | [TsgcNavigationBreadcrumbModel](./TsgcNavigationBreadcrumbModel.md) |
| `Host: IsgcNavigationBreadcrumbHost` | [IsgcNavigationBreadcrumbHost](./IsgcNavigationBreadcrumbHost.md) |
| `Editing: Boolean (read-only)` | `Boolean` |
| `List: TStringList (read-only)` | `TStringList` |
| `ListSegment: Integer (read-only)` | `Integer` |

## Methods

```pascal
procedure MouseDown(aX, aY: Double; aShift: TShiftState);
procedure MouseMove(aX, aY: Double; aShift: TShiftState);
procedure MouseUp(aX, aY: Double; aShift: TShiftState);
procedure MouseLeave;
function KeyDown(aKey: TsgcNavigationBreadcrumbKey; aShift: TShiftState; aRightToLeft: Boolean = False): Boolean;
function OpenChildren(aIndex: Integer): Boolean;
function OpenOverflow: Boolean;
procedure ListItemClick(aItemIndex: Integer);
function BeginEdit: Boolean;
function EndEdit(const aText: string; aAccept: Boolean): Boolean;
procedure CancelEdit;
```

