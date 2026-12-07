# TsgcGaugeDataLink

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges
host: none (model, shared by every host)
delphi: TsgcGaugeDataLink (unit sgcGauges_DB)

Add `using esegece.sgcGauges;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcGauges_DB (.NET: namespace esegece.sgcGauges; the WinForms TsgcWinFormsGaugeDataLink is in the esegece.sgcGauges.WinForms package)

A non visual component that binds the value of a gauge to a field of a dataset. It depends on the DB unit only, so one component serves the VCL and the FireMonkey gauges, and GaugeModel binds a headless model. It reads the field in every edition and writes the user changes of an input gauge back to the field in the Registered and Trial editions. The rules are described in Data binding. The component is on the **SGC Gauges** palette page.

### .NET

TsgcGaugeDataLink is a Component with the same properties, methods and events. The events take a DataColumn instead of a TField, and OnDataChange is a delegate property of type TsgcUINotifyEvent.

| Member | Description |
| --- | --- |
| DataSource | A DataTable (its DefaultView) or a DataView. TsgcWinFormsGaugeDataLink also takes a BindingSource. |
| Gauge | Any WinForms, WPF or Avalonia gauge control (IsgcGaugeHost), released when it is disposed. |
| Position | The index of the current row in the view, 0 after binding, -1 when the view is empty. It keeps the current row over inserts and sorts, and keeps the index when the row leaves the view. |
| CurrentRow, View | The current DataRowView and the bound DataView. |

The link reads on DataView.ListChanged and on a column change of the current row. A DBNull shows the scale minimum; bool, numeric, DateTime (OADate), TimeSpan (days) and numeric strings in the current culture are read. System.Data raises no event for a CancelEdit of a row edited in code: call Refresh after it. The WinForms link follows CurrencyManager.ItemChanged, so it sees a CancelCurrentEdit.

**TsgcWinFormsGaugeDataLink** follows a CurrencyManager: **BindingContext** (explicit, else the one of the Gauge control), **CurrencyManager** (read only) and Position, which moves the CurrencyManager.

```csharp
using System.Data;
using System.Windows.Forms;
using esegece.sgcGauges;

public static class DataLinkWinFormsSample
{
    public static TsgcWinFormsGaugeDataLink Bind(Form aForm, TsgcWinFormsKnobGauge aKnob, DataTable aTable)
    {
        BindingSource oSource = new BindingSource { DataSource = aTable };
        TsgcWinFormsGaugeDataLink oLink = new TsgcWinFormsGaugeDataLink();
        oLink.Gauge = aKnob;
        oLink.DataSource = oSource;   // follows the current row of the BindingSource
        oLink.DataField = "Setpoint";
        oLink.OnWriteBackError = delegate (object Sender, DataColumn aField, System.Exception E, ref bool aHandled)
        {
            aHandled = true;              // the knob shows the column again
        };
        oSource.MoveLast();
        return oLink;
    }
}
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Animate { get; set; }` | `bool` | Moves the pointer with the gauge Animation. Default True. |
| `DataRowView CurrentRow { get; }` | `DataRowView` | The current DataRowView and the bound DataView. |
| `string DataField { get; set; }` | `string` | The name of the field, not case sensitive. |
| `object DataSource { get; set; }` | `object` | The data source of the dataset. |
| `object Gauge { get; set; }` | `object` | The gauge control: any component that implements IsgcGaugeHost (the VCL and FireMonkey gauges). Other components are rejected. Released when the control is freed. |
| `TsgcCustomGauge GaugeModel { get; set; }` | [TsgcCustomGauge](../types/TsgcCustomGauge.md) | Public. A model bound directly, such as a headless gauge. It wins over Gauge. It is not a component: clear it before the model is freed. |
| `TsgcGaugeBeforeWriteBackEvent OnBeforeWriteBack { get; set; }` | [TsgcGaugeBeforeWriteBackEvent](../types/TsgcGaugeBeforeWriteBackEvent.md) | Before a user change is written. Change aValue, or set aAllow False to refuse it: the gauge returns to the field. Type TsgcGaugeBeforeWriteBackEvent. |
| `TsgcUINotifyEvent OnDataChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | After every read of the field. |
| `TsgcGaugeWriteBackEvent OnWriteBack { get; set; }` | [TsgcGaugeWriteBackEvent](../types/TsgcGaugeWriteBackEvent.md) | After a value is written. Type TsgcGaugeWriteBackEvent. |
| `TsgcGaugeWriteBackErrorEvent OnWriteBackError { get; set; }` | [TsgcGaugeWriteBackErrorEvent](../types/TsgcGaugeWriteBackErrorEvent.md) | An exception while writing. The edit started by the link is cancelled and the gauge returns to the field. Without a handler, or with aHandled False, the exception is raised again. Type TsgcGaugeWriteBackErrorEvent. |
| `int PointerIndex { get; set; }` | `int` | The pointer written. Default 0. |
| `int Position { get; set; }` | `int` | The index of the current row in the view, 0 after binding, -1 when the view is empty. It keeps the current row over inserts and sorts, and keeps the index when the row leaves the view. |
| `bool ReadOnly { get; set; }` | `bool` | User changes are never written and return to the field. Default False. |
| `DataView View { get; }` | `DataView` | The current DataRowView and the bound DataView. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool CanModify()` | `bool` | True when a user change can be written to the field now. |
| `DataColumn Field()` | `DataColumn` | The bound field, nil when the dataset is closed or DataField is empty. |
| `void Refresh()` | `void` | Reads the field into the gauge now. |
| `TsgcCustomGauge ResolveGauge()` | [TsgcCustomGauge](../types/TsgcCustomGauge.md) | The model the link writes to: GaugeModel when assigned, else the model of Gauge, else nil. |

