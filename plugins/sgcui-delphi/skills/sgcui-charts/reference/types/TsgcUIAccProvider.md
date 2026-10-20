# TsgcUIAccProvider

kind: class
unit: sgcUICore_Access

## Properties

| Delphi | Type |
| --- | --- |
| `Serial: Integer (read-only)` | `Integer` |

## Methods

```pascal
function Element(const aKey: TsgcUIAccKey): TsgcUIAccElement;
function Root: TsgcUIAccElement;
function Focused: TsgcUIAccElement;
function HitTest(const aPoint: TsgcUIAccPoint): TsgcUIAccElement;
procedure Invalidate;
function Host: IsgcUIAccHost;
procedure DetachHost;
```

