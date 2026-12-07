# TsgcHTMLContainer

kind: class
unit: sgcHTML_Nodes

## Properties

| Delphi | Type |
| --- | --- |
| `Children: TsgcHTMLNodeList (read-only)` | [TsgcHTMLNodeList](./TsgcHTMLNodeList.md) |
| `Tag: string` | `string` |
| `CSSClass: string` | `string` |
| `Style: string` | `string` |
| `ID: string` | `string` |
| `Attributes: string` | `string` |
| `Void: Boolean` | `Boolean` |
| `HTML: string (read-only)` | `string` |

## Methods

```pascal
function Add(aNode: TsgcHTMLNode): TsgcHTMLNode;
function Add(aComponent: TsgcHTMLComponent): TsgcHTMLComponent;
function AddRaw(const aHTML: string): TsgcHTMLRaw;
function AddText(const aText: string): TsgcHTMLText;
```

