# TsgcWinFormsGaugeDataLink

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges.WinForms
host: WinForms

Add `using esegece.sgcGauges;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Animate { get; set; }` | `bool` |
| `BindingContext BindingContext { get; set; }` | `BindingContext` |
| `CurrencyManager CurrencyManager { get; }` | `CurrencyManager` |
| `DataRowView CurrentRow { get; }` | `DataRowView` |
| `string DataField { get; set; }` | `string` |
| `object DataSource { get; set; }` | `object` |
| `object Gauge { get; set; }` | `object` |
| `TsgcCustomGauge GaugeModel { get; set; }` | [TsgcCustomGauge](../types/TsgcCustomGauge.md) |
| `TsgcGaugeBeforeWriteBackEvent OnBeforeWriteBack { get; set; }` | [TsgcGaugeBeforeWriteBackEvent](../types/TsgcGaugeBeforeWriteBackEvent.md) |
| `TsgcUINotifyEvent OnDataChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcGaugeWriteBackEvent OnWriteBack { get; set; }` | [TsgcGaugeWriteBackEvent](../types/TsgcGaugeWriteBackEvent.md) |
| `TsgcGaugeWriteBackErrorEvent OnWriteBackError { get; set; }` | [TsgcGaugeWriteBackErrorEvent](../types/TsgcGaugeWriteBackErrorEvent.md) |
| `int PointerIndex { get; set; }` | `int` |
| `int Position { get; set; }` | `int` |
| `bool ReadOnly { get; set; }` | `bool` |
| `DataView View { get; }` | `DataView` |

## Methods

| Method | Returns |
| --- | --- |
| `bool CanModify()` | `bool` |
| `DataColumn Field()` | `DataColumn` |
| `void Refresh()` | `void` |
| `TsgcCustomGauge ResolveGauge()` | [TsgcCustomGauge](../types/TsgcCustomGauge.md) |

