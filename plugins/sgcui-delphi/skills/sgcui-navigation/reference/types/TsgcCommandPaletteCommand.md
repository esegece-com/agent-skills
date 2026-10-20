# TsgcCommandPaletteCommand

kind: class
unit: sgcNavigation_Palette

## Properties

| Delphi | Type |
| --- | --- |
| `Caption: string` | `string` |
| `Category: string` | `string` |
| `Keywords: string` | `string` |
| `ShortCutText: string` | `string` |
| `ImageIndex: Integer` | `Integer` |
| `Hint: string` | `string` |
| `Enabled: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `Name: string` | `string` |
| `Action: TBasicAction` | `TBasicAction` |

## Events

| Delphi | Type |
| --- | --- |
| `OnExecute: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function Id: string;
procedure GetInfo(var aInfo: TsgcUICommandInfo);
function Execute: Boolean;
procedure InitiateAction;
```

