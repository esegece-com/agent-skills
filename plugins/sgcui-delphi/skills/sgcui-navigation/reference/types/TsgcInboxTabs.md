# TsgcInboxTabs

kind: class
unit: sgcNavigation_Inbox

## Properties

| Delphi | Type |
| --- | --- |
| `Items[aIndex: Integer]: TsgcInboxTab` | [TsgcInboxTab](./TsgcInboxTab.md) |

## Methods

```pascal
function Add: TsgcInboxTab;
function Add(const aCaption: string; aKind: TsgcInboxTabKind; aShowCounter: Boolean = False): TsgcInboxTab;
function IndexOfKind(aKind: TsgcInboxTabKind): Integer;
procedure SetDefault;
function IsDefault: Boolean;
```

