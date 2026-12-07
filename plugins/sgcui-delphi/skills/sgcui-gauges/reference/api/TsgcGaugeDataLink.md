# TsgcGaugeDataLink

unit: sgcGauges_DB

Add `sgcGauges_DB` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcGauges_DB (.NET: namespace esegece.sgcGauges; the WinForms TsgcWinFormsGaugeDataLink is in the esegece.sgcGauges.WinForms package)

A non visual component that binds the value of a gauge to a field of a dataset. It depends on the DB unit only, so one component serves the VCL and the FireMonkey gauges, and GaugeModel binds a headless model. It reads the field in every edition and writes the user changes of an input gauge back to the field in the Registered and Trial editions. The rules are described in Data binding. The component is on the **SGC Gauges** palette page.

### Example

A headless tank gauge that follows the Level field and counts its reads:

```pascal
uses
  SysUtils, Classes, DB,
  sgcGauges_Model, sgcGauges_Linear, sgcGauges_DB;

type
  TTankLink = class(TComponent)
  public
    Tank: TsgcLinearGauge;
    Link: TsgcGaugeDataLink;
    Reads: Integer;
    procedure LinkDataChange(Sender: TObject);
    destructor Destroy; override;
  end;

procedure TTankLink.LinkDataChange(Sender: TObject);
begin
  Inc(Reads);
end;

destructor TTankLink.Destroy;
begin
  // GaugeModel is not a component: clear it before the model is freed
  Link.GaugeModel := nil;
  Tank.Free;
  inherited;
end;

function CreateTankLink(aOwner: TComponent; aSource: TDataSource): TTankLink;
begin
  Result := TTankLink.Create(aOwner);
  // a headless gauge: GaugeModel wins over Gauge
  Result.Tank := TsgcLinearGauge.Create;
  Result.Link := TsgcGaugeDataLink.Create(Result);
  Result.Link.GaugeModel := Result.Tank;
  Result.Link.Animate := False;
  Result.Link.DataSource := aSource;
  Result.Link.DataField := 'Level';
  Result.Link.OnDataChange := Result.LinkDataChange;
  // a display gauge never writes back
  Result.Link.ReadOnly := True;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `GaugeModel: TsgcCustomGauge` | [TsgcCustomGauge](../types/TsgcCustomGauge.md) | `__property TsgcCustomGauge * GaugeModel;` | Public. A model bound directly, such as a headless gauge. It wins over Gauge. It is not a component: clear it before the model is freed. |
| `Animate: Boolean` | `Boolean` | `__property bool Animate;` | Moves the pointer with the gauge Animation. Default True. |
| `DataField: string` | `string` | `__property UnicodeString DataField;` | The name of the field, not case sensitive. |
| `DataSource: TDataSource` | `TDataSource` | `__property TDataSource * DataSource;` | The data source of the dataset. |
| `Gauge: TComponent` | `TComponent` | `__property TComponent * Gauge;` | The gauge control: any component that implements IsgcGaugeHost (the VCL and FireMonkey gauges). Other components are rejected. Released when the control is freed. |
| `PointerIndex: Integer` | `Integer` | `__property int PointerIndex;` | The pointer written. Default 0. |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` | User changes are never written and return to the field. Default False. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnBeforeWriteBack: TsgcGaugeBeforeWriteBackEvent` | [TsgcGaugeBeforeWriteBackEvent](../types/TsgcGaugeBeforeWriteBackEvent.md) | `__property TsgcGaugeBeforeWriteBackEvent OnBeforeWriteBack;` | Before a user change is written. Change aValue, or set aAllow False to refuse it: the gauge returns to the field. Type TsgcGaugeBeforeWriteBackEvent. |
| `OnDataChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChange;` | After every read of the field. |
| `OnWriteBack: TsgcGaugeWriteBackEvent` | [TsgcGaugeWriteBackEvent](../types/TsgcGaugeWriteBackEvent.md) | `__property TsgcGaugeWriteBackEvent OnWriteBack;` | After a value is written. Type TsgcGaugeWriteBackEvent. |
| `OnWriteBackError: TsgcGaugeWriteBackErrorEvent` | [TsgcGaugeWriteBackErrorEvent](../types/TsgcGaugeWriteBackErrorEvent.md) | `__property TsgcGaugeWriteBackErrorEvent OnWriteBackError;` | An exception while writing. The edit started by the link is cancelled and the gauge returns to the field. Without a handler, or with aHandled False, the exception is raised again. Type TsgcGaugeWriteBackErrorEvent. |

## Methods

Delphi

```pascal
function ResolveGauge: TsgcCustomGauge;
function Field: TField;
function CanModify: Boolean;
procedure Refresh;
```

C++Builder

```cpp
TsgcCustomGauge * __fastcall ResolveGauge();
TField * __fastcall Field();
bool __fastcall CanModify();
void __fastcall Refresh();
```

| Methods | Description |
| --- | --- |
| `ResolveGauge` | The model the link writes to: GaugeModel when assigned, else the model of Gauge, else nil. |
| `Field` | The bound field, nil when the dataset is closed or DataField is empty. |
| `CanModify` | True when a user change can be written to the field now. |
| `Refresh` | Reads the field into the gauge now. |

## Method details

### ResolveGauge

The model the link writes to: GaugeModel when assigned, else the model of Gauge, else nil.

```pascal
function ResolveGauge: TsgcCustomGauge;
```

```cpp
TsgcCustomGauge * __fastcall ResolveGauge();
```

### Field

The bound field, nil when the dataset is closed or DataField is empty.

```pascal
function Field: TField;
```

```cpp
TField * __fastcall Field();
```

### CanModify

True when a user change can be written to the field now.

```pascal
function CanModify: Boolean;
```

```cpp
bool __fastcall CanModify();
```

### Refresh

Reads the field into the gauge now.

```pascal
procedure Refresh;
```

```cpp
void __fastcall Refresh();
```

