# TsgcHTMLKanbanColumn

kind: class
unit: sgcHTML_Component_KanbanBoard

## Properties

| Delphi | Type |
| --- | --- |
| `Title: string` | `string` |
| `Color: TsgcHTMLColor` | [TsgcHTMLColor](./TsgcHTMLColor.md) |
| `Cards: TsgcHTMLKanbanCards` | [TsgcHTMLKanbanCards](./TsgcHTMLKanbanCards.md) |
| `ColumnID: string` | `string` |
| `WIPLimit: Integer` | `Integer` |
| `Collapsed: Boolean` | `Boolean` |
| `AllowedTargets: string` | `string` |
| `QuickAdd: Boolean` | `Boolean` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure AddCard(const aTitle: string; const aDescription: string = ''; aColor: TsgcHTMLColor = hcLight; const aAssignee: string = ''; const aTag: string = ''; aTagColor: TsgcHTMLBadgeStyle = bgPrimary);
```

