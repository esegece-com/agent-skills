# TsgcPropertyGridInspector

kind: class
unit: sgcEditors_PropertyGrid

## Overview

**Unit:** sgcEditors_PropertyGrid. **Classes:** TsgcPropertyGridInspector, TsgcPropertyGridRow, TsgcPropertyGridCustomRows, TsgcPropertyGridCustomRow and TsgcPropertyGridTypeHandler.

The inspector is the framework neutral data of the property grid. It reads the published properties of the inspected objects through the classic TypInfo RTTI, the same way on every Delphi version from Delphi 7 to Delphi 13, and keeps them as a tree of rows. It writes values back, sorts and filters the rows, and raises the events. The grid owns one, as its Inspector property, and forwards its events with the grid as Sender. The unit uses no VCL or FireMonkey unit, so the inspector also works without a window, in a test or on Linux64.

### Rows

A TsgcPropertyGridRow is a category, a property, a set element, a collection item or a custom row. Rows belong to the inspector and live until the next Rebuild, so keep the Path rather than the row.

| Member | Description |
| --- | --- |
| Kind | egrCategory, egrProperty, egrSetElement, egrCollectionItem or egrCustom. |
| ValueKind | The kind of value, see the table below. It selects the editor. |
| Name, DisplayName | The property name, the item name or the set element identifier, and the name shown in the row. |
| Path | The key of the row: `Font.Size`, `Panels[2].Width` (collection items are zero based), `Anchors.akLeft`. Category rows are `[Category]`. |
| Category | The category identifier of the row. Nested rows have the category of their top level row. |
| Value, DisplayText | The canonical value, and the painted text in the locale of FormatSettings. |
| ReadOnly, Mixed | ReadOnly: no setter, Inspector.ReadOnly, or a collection item row. Mixed: the inspected objects have different values, so the row shows an empty text or an indeterminate check box. |
| Expandable, Expanded | The row has children, and they are shown. Expanded also reads True while the search shows matches below the row. |
| HasButton, Choices, ChoicesExclusive | The row has an ellipsis button. Choices are the enumeration identifiers, the component names or the standard values. ChoicesExclusive False also accepts a typed value. |
| MinValue, MaxValue | The limits of an integer sub range. Both 0 means no limits. |
| Parent, ChildCount, Child(aIndex), Level | The tree. Level is 0 for categories, and for the top rows in the alphabetical view. |
| InstanceCount, Instance(aIndex) | The object that owns the property in each inspected object. |
| TypeInfo, PropInfo | The RTTI of the property, nil for categories and custom rows. |
| Id, IsCustom, Tag | Id is unique while the inspector lives and stays the same for the same path across Rebuild. IsCustom is True for a custom row. Tag is yours. |

### Value kinds

A registered type handler wins, then this table, first match first.

| Property type | ValueKind | Editor | Canonical value |
| --- | --- | --- | --- |
| TsgcUIColor, or a Cardinal whose name ends with Color | egkColor | Colour picker | `#RRGGBB` or `#RRGGBBAA` |
| Integer, Int64 and their sub ranges | egkInteger, egkInt64 | Spin edit, with the limits of the sub range | Decimal |
| TDateTime, TDate, TTime | egkDateTime, egkDate, egkTime | Date and time picker, date picker, time picker | `yyyy-mm-ddThh:nn:ss`, `yyyy-mm-dd`, `hh:nn:ss`. 0 is empty. |
| Single, Double, Extended, Comp, Currency | egkFloat | Spin edit | A '.' decimal |
| Boolean, ByteBool, WordBool, LongBool | egkBoolean | Painted check box, or a lookup edit with egbDropDown | `True`, `False` |
| Enumeration | egkEnum | Lookup edit of the identifiers | The identifier |
| Set | egkSet | One check box row per element | `[a,b]` |
| Char, WideChar | egkChar | Button edit, one character | The character |
| The string types | egkText | Button edit | The text |
| Variant | egkVariant | Button edit | VarToStr, written back as a string |
| TStrings | egkStrings | Memo from the ellipsis button | Text |
| TCollection | egkCollection | None, the row shows `Count: n` and expands into its items (one inspected object only) | Empty |
| TComponent | egkComponent | Lookup edit of the components of the Owner that fit the property class, plus (none). Read only when the inspected object has no Owner. | The component Name, empty for nil |
| Other TPersistent | egkObject | None, the row expands into the published properties of the object | Empty, shown as `(TClassName)` or `(none)` |

Events, interfaces, pointers, arrays, records and class references are not shown. A component row never expands, so references cannot loop. An object row stays expandable when the property itself is read only, so a Font with a getter only is still edited through its sub rows. The VCL and FireMonkey units add egkFont and the handlers of their colour and font types, see Property grid.

### Type handlers

A type handler reads, writes and shows the values of one type. Register its class for a type info pointer with sgcPropertyGridRegisterTypeHandler. A handler of a class type also serves its descendants. sgcPropertyGridUnregisterTypeHandler removes it and sgcPropertyGridFindTypeHandler returns the handler of a type, nil when there is none.

| Virtual method | Description |
| --- | --- |
| ValueKind | The kind of value, egkText in the base class. |
| ReadValue(aInstance, aInfo): string | The canonical value of the property of aInstance. |
| WriteValue(aInstance, aInfo, const aValue): Boolean | Writes a canonical value. False when the text does not convert. |
| DisplayText(const aValue): string | The text painted in the row. The base class returns aValue. |
| GetChoices(aList, out aExclusive) | Fills the standard values. A row with choices gets a lookup edit. aExclusive False lets the user type another value. |
| HasButton, Expandable | The row gets an ellipsis button, and a class type keeps its sub rows. |

sgcPropertyGridMultiSelectAvailable returns True when the build has SGC_EDITORS_ADVANCED, that is when SetObjects keeps every object.

```pascal
uses
  SysUtils, Classes, TypInfo,
  sgcEditors_PropertyGrid;

type
  // a string type with its own RTTI, so it can have its own handler
  TCurrencyCode = type string;

  TCurrencyCodeHandler = class(TsgcPropertyGridTypeHandler)
  public
    function ValueKind: TsgcPropertyGridValueKind; override;
    function ReadValue(aInstance: TObject; aInfo: PPropInfo): string; override;
    function WriteValue(aInstance: TObject; aInfo: PPropInfo;
      const aValue: string): Boolean; override;
    procedure GetChoices(aList: TStrings; out aExclusive: Boolean); override;
  end;

function TCurrencyCodeHandler.ValueKind: TsgcPropertyGridValueKind;
begin
  Result := egkText;
end;

function TCurrencyCodeHandler.ReadValue(aInstance: TObject;
  aInfo: PPropInfo): string;
begin
  Result := GetStrProp(aInstance, aInfo);
end;

function TCurrencyCodeHandler.WriteValue(aInstance: TObject; aInfo: PPropInfo;
  const aValue: string): Boolean;
begin
  // three letters, stored in upper case
  Result := Length(aValue) = 3;
  if Result then
    SetStrProp(aInstance, aInfo, UpperCase(aValue));
end;

procedure TCurrencyCodeHandler.GetChoices(aList: TStrings;
  out aExclusive: Boolean);
begin
  aList.CommaText := 'EUR,GBP,JPY,USD';
  // False: a code that is not in the list can be typed
  aExclusive := False;
end;

initialization
  sgcPropertyGridRegisterTypeHandler(TypeInfo(TCurrencyCode),
    TCurrencyCodeHandler);

finalization
  sgcPropertyGridUnregisterTypeHandler(TypeInfo(TCurrencyCode));
```

### Custom rows

Published RTTI shows only published properties. For any other value, a public property, a field, a computed value, handle OnGetCustomRows. It is called for each inspected object when the rows are built and when they are refreshed, so the rows always show the current value. aRows.Add(aName, aCategory, aValueKind, aValue, aReadOnly) adds a row and returns its TsgcPropertyGridCustomRow, where you can also set DisplayName, HasButton, Choices, Description and Tag. A custom row named like a published property replaces it.

A write to a custom row raises OnPropertyChanging and OnPropertyChanged like any other row, with aRow.IsCustom True. The grid cannot write the value itself, so your code applies aRow.Value in OnPropertyChanged. Then the rows are refreshed and OnGetCustomRows reads the new value back.

```pascal
procedure TMainForm.DoGetCustomRows(Sender: TObject; aObject: TObject;
  aRows: TsgcPropertyGridCustomRows);
var
  oControl: TControl;
  oRow: TsgcPropertyGridCustomRow;
begin
  if aObject is TControl then
  begin
    oControl := TControl(aObject);
    // a read only row for a value that is not a published property
    aRows.Add('Bounds', 'Layout', egkText, Format('%d, %d, %d, %d',
      [oControl.Left, oControl.Top, oControl.Width, oControl.Height]), True);
    // an editable row: the application keeps and applies the value
    oRow := aRows.Add('Zoom', 'Appearance', egkInteger, IntToStr(FZoom));
    oRow.Description := 'The zoom of the preview, in percent.';
  end;
end;

procedure TMainForm.DoPropertyChanged(Sender: TObject;
  aRow: TsgcPropertyGridRow);
begin
  // aRow.Value is the new canonical value of the custom row
  if aRow.IsCustom and (aRow.Name = 'Zoom') then
    FZoom := StrToIntDef(aRow.Value, 100);
end;
```

C++Builder: The same rows in C++Builder:

```cpp
void __fastcall TMainForm::GridGetCustomRows(TObject *Sender, TObject *aObject,
  TsgcPropertyGridCustomRows *aRows)
{
  TControl *Control = dynamic_cast<TControl*>(aObject);
  if (Control == NULL)
    return;
  // a read only row for a value that is not a published property
  aRows->Add("Bounds", "Layout", TsgcPropertyGridValueKind::egkText,
    Format("%d, %d, %d, %d", ARRAYOFCONST((Control->Left, Control->Top,
    Control->Width, Control->Height))), true);
  // an editable row: the application keeps and applies the value
  TsgcPropertyGridCustomRow *Row = aRows->Add("Zoom", "Appearance",
    TsgcPropertyGridValueKind::egkInteger, IntToStr(FZoom), false);
  Row->Description = "The zoom of the preview, in percent.";
}

void __fastcall TMainForm::GridPropertyChanged(TObject *Sender,
  TsgcPropertyGridRow *aRow)
{
  // aRow->Value is the new canonical value of the custom row
  if (aRow->IsCustom() && aRow->Name == "Zoom")
    FZoom = StrToIntDef(aRow->Value, 100);
}
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `View: TsgcPropertyGridView` | [TsgcPropertyGridView](./TsgcPropertyGridView.md) | The same properties the grid publishes. |
| `FilterText: string` | `string` | The same properties the grid publishes. |
| `ReadOnly: Boolean` | `Boolean` | The same properties the grid publishes. |
| `MaxDepth: Integer` | `Integer` | The same properties the grid publishes. |
| `Categories: TStrings` | `TStrings` | The same properties the grid publishes. |
| `Descriptions: TStrings` | `TStrings` | The same properties the grid publishes. |
| `FormatSettings: TFormatSettings` | `TFormatSettings` | The locale of DisplayText. The grid sets it from its own FormatSettings. |
| `LastError: string (read-only)` | `string` | Why the last write failed. A refused or read only write gives "'%s' is not a valid value for %s.", a setter that raised an exception gives its message. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | The rows or the values changed. The view model of the grid uses it, so do not assign it on the Inspector of a grid. |
| `OnPropertyChanging: TsgcPropertyGridChangingEvent` | [TsgcPropertyGridChangingEvent](./TsgcPropertyGridChangingEvent.md) | The events of the grid. Assign them on the grid, which forwards them. |
| `OnPropertyChanged: TsgcPropertyGridChangedEvent` | [TsgcPropertyGridChangedEvent](./TsgcPropertyGridChangedEvent.md) | The events of the grid. Assign them on the grid, which forwards them. |
| `OnGetCategory: TsgcPropertyGridCategoryEvent` | [TsgcPropertyGridCategoryEvent](./TsgcPropertyGridCategoryEvent.md) | The events of the grid. Assign them on the grid, which forwards them. |
| `OnGetDescription: TsgcPropertyGridDescriptionEvent` | [TsgcPropertyGridDescriptionEvent](./TsgcPropertyGridDescriptionEvent.md) | The events of the grid. Assign them on the grid, which forwards them. |
| `OnFilterProperty: TsgcPropertyGridFilterEvent` | [TsgcPropertyGridFilterEvent](./TsgcPropertyGridFilterEvent.md) | The events of the grid. Assign them on the grid, which forwards them. |
| `OnGetCustomRows: TsgcPropertyGridCustomRowsEvent` | [TsgcPropertyGridCustomRowsEvent](./TsgcPropertyGridCustomRowsEvent.md) | The events of the grid. Assign them on the grid, which forwards them. |

## Methods

```pascal
procedure SetObjects(const aObjects: array of TPersistent);
procedure ClearObjects;
function ObjectCount: Integer;
function GetObject(aIndex: Integer): TPersistent;
procedure Rebuild;
procedure Refresh;
function RootCount: Integer;
function Root(aIndex: Integer): TsgcPropertyGridRow;
function VisibleCount: Integer;
function VisibleRow(aIndex: Integer): TsgcPropertyGridRow;
function IndexOfVisible(aRow: TsgcPropertyGridRow): Integer;
function FindRow(const aPath: string): TsgcPropertyGridRow;
function GetValue(const aPath: string): string;
function SetValue(const aPath, aValue: string): Boolean;
function SetRowValue(aRow: TsgcPropertyGridRow; const aValue: string): Boolean;
function GetDescription(aRow: TsgcPropertyGridRow): string;
procedure Expand(aRow: TsgcPropertyGridRow);
procedure Collapse(aRow: TsgcPropertyGridRow);
procedure ExpandAll;
procedure CollapseAll;
class function DefaultCategory(const aPropName: string): string;
class function CategoryCaption(const aCategory: string): string;
```

| Methods | Description |
| --- | --- |
| `SetObjects` | The objects to inspect. Registered and Trial: every object, and the rows they have in common. Community: the first object only. The grid calls SetObjects from SelectObjects. |
| `ClearObjects` | The objects to inspect. Registered and Trial: every object, and the rows they have in common. Community: the first object only. The grid calls SetObjects from SelectObjects. |
| `ObjectCount` | The inspected objects. |
| `GetObject` | The inspected objects. |
| `Rebuild` | Builds the rows again from the objects. The expanded rows and the ids are kept by path. |
| `Refresh` | Reads the values again. When the objects or the collection items behind the rows changed, it rebuilds instead. |
| `RootCount` | The top rows: the category rows in the categorized view, the top property rows in the alphabetical view. |
| `Root` | The top rows: the category rows in the categorized view, the top property rows in the alphabetical view. |
| `VisibleCount` | The rows as they are shown: expanded, filtered and sorted. |
| `VisibleRow` | The rows as they are shown: expanded, filtered and sorted. |
| `IndexOfVisible` | The rows as they are shown: expanded, filtered and sorted. |
| `FindRow` | A row by path, and its canonical value. |
| `GetValue` | A row by path, and its canonical value. |
| `SetValue` | OnPropertyChanging, the write to every instance in order, Refresh, then one OnPropertyChanged. False when the write was denied, the row is read only or the text does not convert, with the reason in LastError. |
| `SetRowValue` | OnPropertyChanging, the write to every instance in order, Refresh, then one OnPropertyChanged. False when the write was denied, the row is read only or the text does not convert, with the reason in LastError. |
| `GetDescription` | The description of a row: the Descriptions map, then OnGetDescription, which has the last word. |
| `Expand` | Change what VisibleRow returns. Every row is built when the objects are set. |
| `Collapse` | Change what VisibleRow returns. Every row is built when the objects are set. |
| `ExpandAll` | Change what VisibleRow returns. Every row is built when the objects are set. |
| `CollapseAll` | Change what VisibleRow returns. Every row is built when the objects are set. |
| `DefaultCategory` | The built-in category of a property name, empty when the name is not in the table. See Property grid. |
| `CategoryCaption` | The caption of a category identifier. The built-in identifiers Appearance, Behavior, Layout, Data, Accessibility and Misc are translated by the language packs, other identifiers are shown as they are. |

## Method details

### SetObjects

The objects to inspect. Registered and Trial: every object, and the rows they have in common. Community: the first object only. The grid calls SetObjects from SelectObjects.

```pascal
procedure SetObjects(const aObjects: array of TPersistent);
```

```cpp
void __fastcall SetObjects(const TPersistent * *aObjects, const NativeInt aObjects_High);
```

### ClearObjects

The objects to inspect. Registered and Trial: every object, and the rows they have in common. Community: the first object only. The grid calls SetObjects from SelectObjects.

```pascal
procedure ClearObjects;
```

```cpp
void __fastcall ClearObjects();
```

### ObjectCount

The inspected objects.

```pascal
function ObjectCount: Integer;
```

```cpp
int __fastcall ObjectCount();
```

### GetObject

The inspected objects.

```pascal
function GetObject(aIndex: Integer): TPersistent;
```

```cpp
TPersistent * __fastcall GetObject(int aIndex);
```

### Rebuild

Builds the rows again from the objects. The expanded rows and the ids are kept by path.

```pascal
procedure Rebuild;
```

```cpp
void __fastcall Rebuild();
```

### Refresh

Reads the values again. When the objects or the collection items behind the rows changed, it rebuilds instead.

```pascal
procedure Refresh;
```

```cpp
void __fastcall Refresh();
```

### RootCount

The top rows: the category rows in the categorized view, the top property rows in the alphabetical view.

```pascal
function RootCount: Integer;
```

```cpp
int __fastcall RootCount();
```

### Root

The top rows: the category rows in the categorized view, the top property rows in the alphabetical view.

```pascal
function Root(aIndex: Integer): TsgcPropertyGridRow;
```

```cpp
TsgcPropertyGridRow * __fastcall Root(int aIndex);
```

### VisibleCount

The rows as they are shown: expanded, filtered and sorted.

```pascal
function VisibleCount: Integer;
```

```cpp
int __fastcall VisibleCount();
```

### VisibleRow

The rows as they are shown: expanded, filtered and sorted.

```pascal
function VisibleRow(aIndex: Integer): TsgcPropertyGridRow;
```

```cpp
TsgcPropertyGridRow * __fastcall VisibleRow(int aIndex);
```

### IndexOfVisible

The rows as they are shown: expanded, filtered and sorted.

```pascal
function IndexOfVisible(aRow: TsgcPropertyGridRow): Integer;
```

```cpp
int __fastcall IndexOfVisible(TsgcPropertyGridRow * aRow);
```

### FindRow

A row by path, and its canonical value.

```pascal
function FindRow(const aPath: string): TsgcPropertyGridRow;
```

```cpp
TsgcPropertyGridRow * __fastcall FindRow(const UnicodeString aPath);
```

### GetValue

A row by path, and its canonical value.

```pascal
function GetValue(const aPath: string): string;
```

```cpp
UnicodeString __fastcall GetValue(const UnicodeString aPath);
```

### SetValue

OnPropertyChanging, the write to every instance in order, Refresh, then one OnPropertyChanged. False when the write was denied, the row is read only or the text does not convert, with the reason in LastError.

```pascal
function SetValue(const aPath, aValue: string): Boolean;
```

```cpp
bool __fastcall SetValue(const UnicodeString aPath, const UnicodeString aValue);
```

### SetRowValue

OnPropertyChanging, the write to every instance in order, Refresh, then one OnPropertyChanged. False when the write was denied, the row is read only or the text does not convert, with the reason in LastError.

```pascal
function SetRowValue(aRow: TsgcPropertyGridRow; const aValue: string): Boolean;
```

```cpp
bool __fastcall SetRowValue(TsgcPropertyGridRow * aRow, const UnicodeString aValue);
```

### GetDescription

The description of a row: the Descriptions map, then OnGetDescription, which has the last word.

```pascal
function GetDescription(aRow: TsgcPropertyGridRow): string;
```

```cpp
UnicodeString __fastcall GetDescription(TsgcPropertyGridRow * aRow);
```

### Expand

Change what VisibleRow returns. Every row is built when the objects are set.

```pascal
procedure Expand(aRow: TsgcPropertyGridRow);
```

```cpp
void __fastcall Expand(TsgcPropertyGridRow * aRow);
```

### Collapse

Change what VisibleRow returns. Every row is built when the objects are set.

```pascal
procedure Collapse(aRow: TsgcPropertyGridRow);
```

```cpp
void __fastcall Collapse(TsgcPropertyGridRow * aRow);
```

### ExpandAll

Change what VisibleRow returns. Every row is built when the objects are set.

```pascal
procedure ExpandAll;
```

```cpp
void __fastcall ExpandAll();
```

### CollapseAll

Change what VisibleRow returns. Every row is built when the objects are set.

```pascal
procedure CollapseAll;
```

```cpp
void __fastcall CollapseAll();
```

### DefaultCategory

The built-in category of a property name, empty when the name is not in the table. See Property grid.

```pascal
class function DefaultCategory(const aPropName: string): string;
```

```cpp
static UnicodeString __fastcall DefaultCategory(const UnicodeString aPropName);
```

### CategoryCaption

The caption of a category identifier. The built-in identifiers Appearance, Behavior, Layout, Data, Accessibility and Misc are translated by the language packs, other identifiers are shown as they are.

```pascal
class function CategoryCaption(const aCategory: string): string;
```

```cpp
static UnicodeString __fastcall CategoryCaption(const UnicodeString aCategory);
```

