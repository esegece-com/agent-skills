# TsgcInboxTab

kind: class
unit: sgcNavigation_Inbox

## Properties

| Delphi | Type |
| --- | --- |
| `Caption: string` | `string` |
| `Kind: TsgcInboxTabKind` | [TsgcInboxTabKind](./TsgcInboxTabKind.md) |
| `ShowCounter: Boolean` | `Boolean` |
| `Groups: TStrings` | `TStrings` |
| `Severities: TsgcNotificationSeverities` | `TsgcNotificationSeverities` |
| `RowButton: TsgcInboxRowButton` | [TsgcInboxRowButton](./TsgcInboxRowButton.md) |

## Methods

```pascal
procedure Assign(aSource: TPersistent);
function DisplayCaption: string;
function EffectiveRowButton: TsgcInboxRowButton;
function Accepts(aItem: TsgcNotificationItem): Boolean;
```

