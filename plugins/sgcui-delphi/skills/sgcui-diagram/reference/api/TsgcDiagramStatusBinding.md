# TsgcDiagramStatusBinding

unit: sgcDiagram_Status

Add `sgcDiagram_Status` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Document: TsgcDiagramDocument (read-only)` | [TsgcDiagramDocument](../types/TsgcDiagramDocument.md) | `__property TsgcDiagramDocument * Document /* read-only */;` |
| `Phase: Boolean (read-only)` | `Boolean` | `__property bool Phase /* read-only */;` |
| `AccEvents: Integer (read-only)` | `Integer` | `__property int AccEvents /* read-only */;` |
| `FlushCount: Integer (read-only)` | `Integer` | `__property int FlushCount /* read-only */;` |
| `ReduceMotion: Boolean` | `Boolean` | `__property bool ReduceMotion;` |
| `View: TComponent` | `TComponent` | `__property TComponent * View;` |
| `Table: TComponent` | `TComponent` | `__property TComponent * Table;` |
| `KeyColumn: string` | `string` | `__property UnicodeString KeyColumn;` |
| `KeySource: TsgcDiagramStatusKeySource` | [TsgcDiagramStatusKeySource](../types/TsgcDiagramStatusKeySource.md) | `__property TsgcDiagramStatusKeySource KeySource;` |
| `KeyProp: string` | `string` | `__property UnicodeString KeyProp;` |
| `Rules: TsgcDiagramStatusRules` | [TsgcDiagramStatusRules](../types/TsgcDiagramStatusRules.md) | `__property TsgcDiagramStatusRules * Rules;` |
| `ShowValueText: Boolean` | `Boolean` | `__property bool ShowValueText;` |
| `IncludeStatus: Boolean` | `Boolean` | `__property bool IncludeStatus;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnEvaluate: TsgcDiagramStatusEvaluateEvent` | [TsgcDiagramStatusEvaluateEvent](../types/TsgcDiagramStatusEvaluateEvent.md) | `__property TsgcDiagramStatusEvaluateEvent OnEvaluate;` |
| `OnStatusChanged: TsgcDiagramStatusChangedEvent` | [TsgcDiagramStatusChangedEvent](../types/TsgcDiagramStatusChangedEvent.md) | `__property TsgcDiagramStatusChangedEvent OnStatusChanged;` |

## Methods

Delphi

```pascal
procedure SetValue(const aKey, aField: string; const aValue: Variant);
procedure SetValues(const aJSON: string);
procedure Flush;
procedure Clear;
procedure Refresh;
procedure Tick;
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
bool __fastcall EffectsOf(TsgcDiagramItem * aItem, TsgcDiagramStatusEffects &aEffects);
System::Variant __fastcall ValueOf(const UnicodeString aKey, const UnicodeString aField);
```

