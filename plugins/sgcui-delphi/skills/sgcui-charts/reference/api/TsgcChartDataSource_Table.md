# TsgcChartDataSource_Table

unit: sgcCharts_DataSource_Table

Add `sgcCharts_DataSource_Table` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_DataSource_Table

Loads chart data from any table that implements the `IsgcUITable` interface of sgcUICore (unit `sgcUICore_Table`), for example the data model of an sgcGrid grid, without a dependency between the two products. The component descends from TsgcChartDataSource and inherits **Buffer**, **Series**, **Active**, **Throttle** and the before-append and data-changed events; it does not use the inherited **Mapping** paths, since columns are named directly.

**XColumn** and **YColumn** name the columns, compared case-insensitively with the column names of the table (for sgcGrid, the column **FieldName**). An empty **XColumn** makes X the 0-based row index. A date/time value gives its `TDateTime` as X, a numeric value is converted by **Mapping.TimeFormat** and a text value is parsed like CSV text. A row with an empty or unconvertible X or Y gives no point. Rows are read in the order of the table, which for sgcGrid is the sorted and filtered view.

The source registers a listener on the table. Every change of the table reloads the whole table when **Active** is True and the table version moved since the last load. The reload runs in the thread that changed the table, and the chart notification is then delivered like for the other data sources. A table bound with **SetTable** must be unbound with `SetTable(nil)` before it is freed; a **Table** component is unbound automatically.

### Category series and heatmaps

With a category series each row calls **SetValue**(label, Y), and a row with an empty label writes no item; without **LabelColumn** each row sets the item at its X (the row index when **XColumn** is empty). A reload runs inside **BeginReload** / **EndReload** of the series, so the items keep their colours and flags and the items of removed rows disappear. With a heatmap every load replaces the matrix with one line per row (the key is X when **XColumn** is set, else the row index). The cells are the **YColumn** columns separated by `;`, or, when **YColumn** is empty, every numeric column except **XColumn** and the label columns; the cell labels are the column names. This is the path for a pivot result or a grid.

### Example: A pie fed from a table

```pascal
uses
  Classes, SysUtils, Variants,
  sgcUICore_Table, sgcCharts_Chart, sgcCharts_DataSource_Table,
  sgcCharts_Series_Category, sgcCharts_Series_Pie;

type
  { a small table with two columns, Region (text) and Sales (number); a
    live table also keeps its listeners and calls them after a change }
  TSalesTable = class(TComponent, IsgcUITable)
  private
    FRegions: array of string;
    FSales: array of Double;
  public
    procedure AddRow(const aRegion: string; aSales: Double);
    // IsgcUITable
    function TableRowCount: Integer;
    function TableColCount: Integer;
    function TableColName(aCol: Integer): string;
    function TableValue(aRow, aCol: Integer): Variant;
    function TableText(aRow, aCol: Integer): string;
    procedure TableLock;
    procedure TableUnlock;
    function TableVersion: Cardinal;
    procedure TableAddListener(aListener: TNotifyEvent);
    procedure TableRemoveListener(aListener: TNotifyEvent);
  end;

procedure TSalesTable.AddRow(const aRegion: string; aSales: Double);
begin
  SetLength(FRegions, Length(FRegions) + 1);
  SetLength(FSales, Length(FSales) + 1);
  FRegions[High(FRegions)] := aRegion;
  FSales[High(FSales)] := aSales;
end;

function TSalesTable.TableRowCount: Integer;
begin
  Result := Length(FRegions);
end;

function TSalesTable.TableColCount: Integer;
begin
  Result := 2;
end;

function TSalesTable.TableColName(aCol: Integer): string;
begin
  if aCol = 0 then
    Result := 'Region'
  else
    Result := 'Sales';
end;

function TSalesTable.TableValue(aRow, aCol: Integer): Variant;
begin
  if aCol = 0 then
    Result := FRegions[aRow]
  else
    Result := FSales[aRow];
end;

function TSalesTable.TableText(aRow, aCol: Integer): string;
begin
  if aCol = 0 then
    Result := FRegions[aRow]
  else
    Result := FloatToStr(FSales[aRow]);
end;

procedure TSalesTable.TableLock;
begin
end;

procedure TSalesTable.TableUnlock;
begin
end;

function TSalesTable.TableVersion: Cardinal;
begin
  Result := Length(FRegions);
end;

procedure TSalesTable.TableAddListener(aListener: TNotifyEvent);
begin
end;

procedure TSalesTable.TableRemoveListener(aListener: TNotifyEvent);
begin
end;

var
  vTable: TSalesTable;
  vPie: TsgcChartSeries_Pie;
  vSource: TsgcChartDataSource_Table;
  i: Integer;
begin
  vTable := TSalesTable.Create(nil);
  vPie := TsgcChartSeries_Pie.Create(nil);
  vSource := TsgcChartDataSource_Table.Create(nil);
  try
    vTable.AddRow('North', 420);
    vTable.AddRow('South', 310);
    vTable.AddRow('East', 275);

    vSource.Series := vPie;
    vSource.LabelColumn := 'Region'; // the item texts
    vSource.YColumn := 'Sales'; // the values
    vSource.Table := vTable;
    vSource.Refresh;

    for i := 0 to vPie.ItemCount - 1 do
      Writeln(vPie.Slices[i].Text, ' = ', FormatFloat('0', vPie.Slices[i].Value));
  finally
    vSource.Free;
    vPie.Free;
    vTable.Free;
  end;
end.
```

C++Builder: In C++Builder the table is a `TComponent` that implements `IsgcUITable`; `INTFOBJECT_IMPL_IUNKNOWN` forwards `IInterface` to `TComponent`, and Win32 also needs the pass-through `QueryInterface` shown:

```cpp
#include <System.SysUtils.hpp>
#include <System.Classes.hpp>
#include <System.Variants.hpp>
#include <stdio.h>
#include <vector>
#include "sgcUICore_Table.hpp"
#include "sgcCharts_Chart.hpp"
#include "sgcCharts_DataSource_Table.hpp"
#include "sgcCharts_Series_Category.hpp"
#include "sgcCharts_Series_Pie.hpp"

// a small table with two columns, Region (text) and Sales (number); a live
// table also keeps its listeners and calls them after a change
class TSalesTable : public TComponent, public IsgcUITable
{
private:
	std::vector<String> FRegions;
	std::vector<double> FSales;
protected:
	// the TComponent overload stays as it is, next to the IInterface one
	virtual HRESULT __stdcall QueryInterface(const GUID &IID, void *Obj)
	{
		return TComponent::QueryInterface(IID, Obj);
	}
public:
	__fastcall TSalesTable(TComponent *aOwner) : TComponent(aOwner) {}
	// IInterface goes to TComponent, which does no reference counting
	INTFOBJECT_IMPL_IUNKNOWN(TComponent);
	void AddRow(const String aRegion, double aSales)
	{
		FRegions.push_back(aRegion);
		FSales.push_back(aSales);
	}
	// IsgcUITable
	int __fastcall TableRowCount() { return (int)FRegions.size(); }
	int __fastcall TableColCount() { return 2; }
	String __fastcall TableColName(int aCol)
	{
		return (aCol == 0) ? String("Region") : String("Sales");
	}
	Variant __fastcall TableValue(int aRow, int aCol)
	{
		if (aCol == 0)
			return Variant(FRegions[aRow]);
		return Variant(FSales[aRow]);
	}
	String __fastcall TableText(int aRow, int aCol)
	{
		return (aCol == 0) ? FRegions[aRow] : FloatToStr(FSales[aRow]);
	}
	void __fastcall TableLock() {}
	void __fastcall TableUnlock() {}
	unsigned __fastcall TableVersion() { return (unsigned)FRegions.size(); }
	void __fastcall TableAddListener(TNotifyEvent aListener) {}
	void __fastcall TableRemoveListener(TNotifyEvent aListener) {}
};

int main()
{
	TSalesTable *oTable = new TSalesTable(NULL);
	TsgcChartSeries_Pie *oPie = new TsgcChartSeries_Pie(NULL);
	TsgcChartDataSource_Table *oSource = new TsgcChartDataSource_Table(NULL);
	try
	{
		oTable->AddRow("North", 420);
		oTable->AddRow("South", 310);
		oTable->AddRow("East", 275);

		oSource->Series = oPie;
		oSource->LabelColumn = "Region"; // the item texts
		oSource->YColumn = "Sales"; // the values
		oSource->Table = oTable;
		oSource->Refresh();

		for (int i = 0; i < oPie->ItemCount(); i++)
			printf("%s = %.0f\n", AnsiString(oPie->Slices->Items[i]->Text).c_str(),
				oPie->Slices->Items[i]->Value);
	}
	__finally
	{
		delete oSource;
		delete oPie;
		delete oTable;
	}
	return 0;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Table: TComponent` | `TComponent` | `__property TComponent * Table;` | A component that implements `IsgcUITable`. Assigning a component that does not implement it raises an exception. |
| `XColumn: string` | `string` | `__property UnicodeString XColumn;` | Column holding X. Empty means the 0-based row index. |
| `YColumn: string` | `string` | `__property UnicodeString YColumn;` | Column holding Y. |
| `LabelColumn: string` | `string` | `__property UnicodeString LabelColumn;` | Item text column of a bound category series, or several columns separated by `;`, whose texts are joined with the **PathDelimiter** of a treemap (so a table with Region, Country and City columns feeds a three-level treemap) and with `/` otherwise; empty trailing parts are dropped. For a heatmap, the line labels. |
| `Buffer: TsgcChartBuffer` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | `__property TsgcChartBuffer * Buffer;` |  |
| `OHLCBuffer: TsgcChartOHLCBuffer` | [TsgcChartOHLCBuffer](../types/TsgcChartOHLCBuffer.md) | `__property TsgcChartOHLCBuffer * OHLCBuffer;` |  |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |  |
| `Mapping: TsgcChartDataMapping` | [TsgcChartDataMapping](../types/TsgcChartDataMapping.md) | `__property TsgcChartDataMapping * Mapping;` |  |
| `Throttle: Integer` | `Integer` | `__property int Throttle;` |  |
| `Series: TsgcChartSeries` | [TsgcChartSeries](../types/TsgcChartSeries.md) | `__property TsgcChartSeries * Series;` |  |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnBeforeAppend: TsgcChartBeforeAppendEvent` | [TsgcChartBeforeAppendEvent](../types/TsgcChartBeforeAppendEvent.md) | `__property TsgcChartBeforeAppendEvent OnBeforeAppend;` |
| `OnBeforeAppendOHLC: TsgcChartBeforeAppendOHLCEvent` | [TsgcChartBeforeAppendOHLCEvent](../types/TsgcChartBeforeAppendOHLCEvent.md) | `__property TsgcChartBeforeAppendOHLCEvent OnBeforeAppendOHLC;` |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |

## Methods

Delphi

```pascal
procedure SetTable(const aTable: IsgcUITable);
function GetTable: IsgcUITable;
procedure LoadFromTable;
procedure Refresh;
procedure BeginUpdate;
procedure EndUpdate;
procedure Clear;
```

C++Builder

```cpp
void __fastcall SetTable(const _di_IsgcUITable aTable);
_di_IsgcUITable __fastcall GetTable();
void __fastcall LoadFromTable();
void __fastcall Refresh();
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
void __fastcall Clear();
```

| Methods | Description |
| --- | --- |
| `SetTable` | Binds any object that implements `IsgcUITable`, for example the **Data** model of an sgcGrid grid. nil unbinds. |
| `GetTable` | Returns the bound table, nil when none is bound. |
| `LoadFromTable` | Appends every row of the table, holding the table lock while it reads, and sends one notification at the end. |
| `Refresh` | Clears the buffers and loads the table again. Does nothing when no table is bound. |

## Method details

### SetTable

Binds any object that implements `IsgcUITable`, for example the **Data** model of an sgcGrid grid. nil unbinds.

```pascal
procedure SetTable(const aTable: IsgcUITable);
```

```cpp
void __fastcall SetTable(const _di_IsgcUITable aTable);
```

### GetTable

Returns the bound table, nil when none is bound.

```pascal
function GetTable: IsgcUITable;
```

```cpp
_di_IsgcUITable __fastcall GetTable();
```

### LoadFromTable

Appends every row of the table, holding the table lock while it reads, and sends one notification at the end.

```pascal
procedure LoadFromTable;
```

```cpp
void __fastcall LoadFromTable();
```

### Refresh

Clears the buffers and loads the table again. Does nothing when no table is bound.

```pascal
procedure Refresh;
```

```cpp
void __fastcall Refresh();
```

