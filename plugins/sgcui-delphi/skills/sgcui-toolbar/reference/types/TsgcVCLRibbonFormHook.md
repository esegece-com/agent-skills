# TsgcVCLRibbonFormHook

kind: class
unit: sgcToolbar_Ribbon_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `Form: TCustomForm (read-only)` | `TCustomForm` |
| `Ribbon: TsgcVCLRibbon (read-only)` | [TsgcVCLRibbon](./TsgcVCLRibbon.md) |

## Methods

```pascal
function HasParent: Boolean;
constructor CreateHook(aForm: TCustomForm; aRibbon: TsgcVCLRibbon);
function IsCurrent: Boolean;
procedure ReleaseHook;
```

