# TsgcDiagramStatusBinding

kind: class
unit: sgcDiagram_Status

## Properties

| Delphi | Type |
| --- | --- |
| `Document: TsgcDiagramDocument (read-only)` | [TsgcDiagramDocument](./TsgcDiagramDocument.md) |
| `Phase: Boolean (read-only)` | `Boolean` |
| `AccEvents: Integer (read-only)` | `Integer` |
| `FlushCount: Integer (read-only)` | `Integer` |
| `FlowStep: Integer (read-only)` | `Integer` |
| `ReduceMotion: Boolean` | `Boolean` |
| `View: TComponent` | `TComponent` |
| `Table: TComponent` | `TComponent` |
| `KeyColumn: string` | `string` |
| `KeySource: TsgcDiagramStatusKeySource` | [TsgcDiagramStatusKeySource](./TsgcDiagramStatusKeySource.md) |
| `KeyProp: string` | `string` |
| `Rules: TsgcDiagramStatusRules` | [TsgcDiagramStatusRules](./TsgcDiagramStatusRules.md) |
| `ShowValueText: Boolean` | `Boolean` |
| `IncludeStatus: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnEvaluate: TsgcDiagramStatusEvaluateEvent` | [TsgcDiagramStatusEvaluateEvent](./TsgcDiagramStatusEvaluateEvent.md) |
| `OnStatusChanged: TsgcDiagramStatusChangedEvent` | [TsgcDiagramStatusChangedEvent](./TsgcDiagramStatusChangedEvent.md) |

## Methods

```pascal
procedure SetValue(const aKey, aField: string; const aValue: Variant);
procedure SetValues(const aJSON: string);
procedure Flush;
procedure Clear;
procedure Refresh;
procedure Tick;
procedure FlowTick;
function EffectsOf(aItem: TsgcDiagramItem; out aEffects: TsgcDiagramStatusEffects): Boolean;
function ValueOf(const aKey, aField: string): Variant;
```

