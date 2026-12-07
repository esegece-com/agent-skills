# TsgcVCLEditorFieldAccProvider

kind: class
unit: sgcEditors_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `Field: TCustomEdit (read-only)` | `TCustomEdit` |
| `Editor: TsgcVCLCustomEditor (read-only)` | [TsgcVCLCustomEditor](./TsgcVCLCustomEditor.md) |
| `Serial: Integer (read-only)` | `Integer` |

## Methods

```pascal
constructor CreateField(aField: TCustomEdit; aEditor: TsgcVCLCustomEditor);
function IsPassword: Boolean;
function Element(const aKey: TsgcUIAccKey): TsgcUIAccElement;
function Root: TsgcUIAccElement;
function Focused: TsgcUIAccElement;
function HitTest(const aPoint: TsgcUIAccPoint): TsgcUIAccElement;
procedure Invalidate;
function Host: IsgcUIAccHost;
procedure DetachHost;
```

