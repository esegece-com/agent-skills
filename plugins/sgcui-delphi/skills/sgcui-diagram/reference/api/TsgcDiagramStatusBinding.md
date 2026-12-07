# TsgcDiagramStatusBinding

unit: sgcDiagram_Status

Add `sgcDiagram_Status` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcDiagramStatusBinding (unit sgcDiagram_Status) paints live values over the nodes and connectors of a diagram view: colours, badges, blinking, transparency, hidden items, dashed or animated connectors, the process state of P&ID equipment and the flow of pipes. It never changes the document. The component is part of the Registered edition (SGC_DIAGRAM_ADVANCED). See Live Status for the concepts.

### Rules

| TsgcDiagramStatusRule | Meaning |
| --- | --- |
| Field | The field the rule tests. |
| Operator, Value, Value2 | dsoEqual (default), dsoNotEqual, dsoLess, dsoLessEqual, dsoGreater, dsoGreaterEqual, dsoBetween (Value to Value2), dsoContains, dsoEmpty. |
| Priority | Rules are tried from the highest Priority down, then in collection order. For each effect the first matching rule that sets it wins. |
| Fill, Stroke, StrokeWidth, TextColor | Colours (0 keeps the item colour) and the line width (0 keeps it). Stroke and StrokeWidth apply to connectors too. |
| BadgeText, BadgeColor | A badge drawn on the node. {value}, {field} and {key} in the text are replaced. |
| Blink | The effects alternate with the plain item every 500 ms. |
| Opacity | Percent, 100 (default) unchanged. |
| Hide | Hides the item. |
| Dash, Animate | Connectors: dsdUnchanged (default), dsdSolid, dsdDash, dsdDot or dsdDashDot, and moving dashes. |
| State | Nodes: the process state, dsqUnchanged (default), dsqOff, dsqOn, dsqFault, dsqOpen, dsqClosed or dsqTransit. It sets the state colours, the stencil parts with the condition state=... and, for dsqFault, the fault mark. See Process States and Animated Pipes. |
| Flow | Connectors: the pipe flow, dswUnchanged (default), dswStopped, dswForward or dswReverse. A forward or reverse flow draws dashes that move along the pipe. |

### Threading

Values set from another thread are queued and applied in the main thread, coalesced. In Delphi a console application or a service must call CheckSynchronize. In .NET the values are posted to the SynchronizationContext of the thread that created the binding; without one, call Flush and Tick from the main thread. The view OnChange event fires with dgkStyle when the status repaints an item.

### Fill level

Tanks, silos, vessels and level bars on P&ID and HMI screens show how full they are with the node properties FillLevel, FillLevelColor and FillLevelVisible, see TsgcDiagramNode. For a live level, set FillLevelField to the field that carries the percent: the binding draws the level from that value as an overlay, from the bottom up and clipped to the outline of the shape, and leaves the node as it is. When the source sends a raw value, such as litres, set aEffects.FillLevel in OnEvaluate to the percent. TsgcDiagramStatusEffects.FillLevel is -1 when the level does not change.

```pascal
uses
  Variants, sgcDiagram_Model, sgcDiagram_Status;

procedure TfrmMain.FormCreate(Sender: TObject);
begin
  sgcDiagramStatusBinding1.View := sgcDiagramView1;
  // the field 'level' holds a percent from 0 to 100
  sgcDiagramStatusBinding1.FillLevelField := 'level';
  sgcDiagramStatusBinding1.OnEvaluate := DoEvaluate;
  // any thread
  sgcDiagramStatusBinding1.SetValue('tank1', 'level', 72.5);
  sgcDiagramStatusBinding1.SetValue('tank2', 'litres', 3600);
end;

procedure TfrmMain.DoEvaluate(Sender: TObject; aItem: TsgcDiagramItem;
  const aKey: string; var aEffects: TsgcDiagramStatusEffects);
var
  vValue: Variant;
begin
  // tank2 reports litres: scale them to a percent of 5000 litres
  vValue := sgcDiagramStatusBinding1.ValueOf(aKey, 'litres');
  if VarIsNumeric(vValue) then
    aEffects.FillLevel := vValue * 100 / 5000;
end;
```

### Example

```pascal
uses
  sgcDiagram_Status, sgcDiagram_VCL;

procedure TfrmMain.FormCreate(Sender: TObject);
begin
  sgcDiagramStatusBinding1.View := sgcDiagramView1;
  sgcDiagramStatusBinding1.KeySource := dskData;
  with sgcDiagramStatusBinding1.Rules.Add do
  begin
    Field := 'temperature';
    Operator := dsoBetween;
    Value := '70';
    Value2 := '90';
    Fill := $FFFDE68A;
    BadgeText := '{value} C';
  end;
end;

procedure TfrmMain.OnReading(const aSensor: string; aValue: Double);
begin
  // any thread
  sgcDiagramStatusBinding1.SetValue(aSensor, 'temperature', aValue);
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Document: TsgcDiagramDocument (read-only)` | [TsgcDiagramDocument](../types/TsgcDiagramDocument.md) | `__property TsgcDiagramDocument * Document /* read-only */;` |  |
| `Phase: Boolean (read-only)` | `Boolean` | `__property bool Phase /* read-only */;` | Public, read only. The blink phase, the flushes and the accessibility events raised so far. |
| `AccEvents: Integer (read-only)` | `Integer` | `__property int AccEvents /* read-only */;` | Public, read only. The blink phase, the flushes and the accessibility events raised so far. |
| `FlushCount: Integer (read-only)` | `Integer` | `__property int FlushCount /* read-only */;` | Public, read only. The blink phase, the flushes and the accessibility events raised so far. |
| `FlowStep: Integer (read-only)` | `Integer` | `__property int FlowStep /* read-only */;` | Public, read only. The step of the pipe flow animation, 0 to 9. FlowTick advances it. |
| `ReduceMotion: Boolean` | `Boolean` | `__property bool ReduceMotion;` | Public. No Blink and no Animate, and the dashes of a flowing pipe stand still with a direction chevron; starts from the system setting. |
| `View: TComponent` | `TComponent` | `__property TComponent * View;` | A component that implements IsgcDiagramDocumentOwner: TsgcVCLDiagramView or TsgcFMXDiagramView (in .NET the WinForms, WPF and Avalonia views). |
| `Table: TComponent` | `TComponent` | `__property TComponent * Table;` | Optional. A component that implements IsgcUITable; each row is a key, each column other than KeyColumn a field. |
| `KeyColumn: string` | `string` | `__property UnicodeString KeyColumn;` | The key column of Table. |
| `KeySource: TsgcDiagramStatusKeySource` | [TsgcDiagramStatusKeySource](../types/TsgcDiagramStatusKeySource.md) | `__property TsgcDiagramStatusKeySource KeySource;` | How an item finds its key: dskNodeId (default, the Id), dskData (the Data) or dskProp (the node property KeyProp). |
| `KeyProp: string` | `string` | `__property UnicodeString KeyProp;` | The node property of dskProp. |
| `Rules: TsgcDiagramStatusRules` | [TsgcDiagramStatusRules](../types/TsgcDiagramStatusRules.md) | `__property TsgcDiagramStatusRules * Rules;` | The collection of TsgcDiagramStatusRule. |
| `ShowValueText: Boolean` | `Boolean` | `__property bool ShowValueText;` | False by default. True shows the value as badge when no rule gives a badge. |
| `IncludeStatus: Boolean` | `Boolean` | `__property bool IncludeStatus;` | True by default: the status is drawn in exports and prints too. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnEvaluate: TsgcDiagramStatusEvaluateEvent` | [TsgcDiagramStatusEvaluateEvent](../types/TsgcDiagramStatusEvaluateEvent.md) | `__property TsgcDiagramStatusEvaluateEvent OnEvaluate;` | Fires after the rules for an item; change aEffects to apply logic the rules cannot express. aEffects.FillLevel is the fill level of a node in percent, -1 when it does not change; set it to scale a raw value. |
| `OnStatusChanged: TsgcDiagramStatusChangedEvent` | [TsgcDiagramStatusChangedEvent](../types/TsgcDiagramStatusChangedEvent.md) | `__property TsgcDiagramStatusChangedEvent OnStatusChanged;` | Fires when the status of an item changed. |

## Methods

Delphi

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

C++Builder

```cpp
void __fastcall SetValue(const UnicodeString aKey, const UnicodeString aField, const System::Variant &aValue);
void __fastcall SetValues(const UnicodeString aJSON);
void __fastcall Flush();
void __fastcall Clear();
void __fastcall Refresh();
void __fastcall Tick();
void __fastcall FlowTick();
bool __fastcall EffectsOf(TsgcDiagramItem * aItem, TsgcDiagramStatusEffects &aEffects);
System::Variant __fastcall ValueOf(const UnicodeString aKey, const UnicodeString aField);
```

| Methods | Description |
| --- | --- |
| `SetValue` | Any thread. Sets one value. |
| `SetValues` | Any thread. An object of keys, each an object of fields and values: {"router1": {"state": "down", "load": 93}}. |
| `Flush` | Main thread. Applies the pending values now. |
| `Clear` | Main thread. Forgets every value and status. |
| `Refresh` | Main thread. Evaluates every key again; call it after changing the rules, the key settings or the document. |
| `Tick` | Main thread. One Blink and Animate half period; the binding calls it itself, except in a .NET program without a SynchronizationContext. |
| `FlowTick` | Main thread. One pipe flow step: advances FlowStep and repaints the flowing pipes. The ticker calls it every 100 ms while a pipe flows; it does nothing while ReduceMotion is True. |
| `EffectsOf` | The current effects of an item, False when it has no status. |
| `ValueOf` | The current value of a field, Unassigned (null in .NET) when unknown. |

## Method details

### SetValue

Any thread. Sets one value.

```pascal
procedure SetValue(const aKey, aField: string; const aValue: Variant);
```

```cpp
void __fastcall SetValue(const UnicodeString aKey, const UnicodeString aField, const System::Variant &aValue);
```

### SetValues

Any thread. An object of keys, each an object of fields and values: {"router1": {"state": "down", "load": 93}}.

```pascal
procedure SetValues(const aJSON: string);
```

```cpp
void __fastcall SetValues(const UnicodeString aJSON);
```

### Flush

Main thread. Applies the pending values now.

```pascal
procedure Flush;
```

```cpp
void __fastcall Flush();
```

### Clear

Main thread. Forgets every value and status.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### Refresh

Main thread. Evaluates every key again; call it after changing the rules, the key settings or the document.

```pascal
procedure Refresh;
```

```cpp
void __fastcall Refresh();
```

### Tick

Main thread. One Blink and Animate half period; the binding calls it itself, except in a .NET program without a SynchronizationContext.

```pascal
procedure Tick;
```

```cpp
void __fastcall Tick();
```

### FlowTick

Main thread. One pipe flow step: advances FlowStep and repaints the flowing pipes. The ticker calls it every 100 ms while a pipe flows; it does nothing while ReduceMotion is True.

```pascal
procedure FlowTick;
```

```cpp
void __fastcall FlowTick();
```

### EffectsOf

The current effects of an item, False when it has no status.

```pascal
function EffectsOf(aItem: TsgcDiagramItem; out aEffects: TsgcDiagramStatusEffects): Boolean;
```

```cpp
bool __fastcall EffectsOf(TsgcDiagramItem * aItem, TsgcDiagramStatusEffects &aEffects);
```

### ValueOf

The current value of a field, Unassigned (null in .NET) when unknown.

```pascal
function ValueOf(const aKey, aField: string): Variant;
```

```cpp
System::Variant __fastcall ValueOf(const UnicodeString aKey, const UnicodeString aField);
```

