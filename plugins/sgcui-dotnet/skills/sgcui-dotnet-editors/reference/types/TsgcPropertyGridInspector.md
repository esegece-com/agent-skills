# TsgcPropertyGridInspector

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Overview

**Unit:** sgcEditors_PropertyGrid. **Classes:** TsgcPropertyGridInspector, TsgcPropertyGridRow, TsgcPropertyGridCustomRows, TsgcPropertyGridCustomRow and TsgcPropertyGridTypeHandler.

The inspector is the framework neutral data of the property grid. It reads the published properties of the inspected objects through the classic TypInfo RTTI, the same way on every Delphi version from Delphi 7 to Delphi 13, and keeps them as a tree of rows. It writes values back, sorts and filters the rows, and raises the events. The grid owns one, as its Inspector property, and forwards its events with the grid as Sender. The unit uses no VCL or FireMonkey unit, so the inspector also works without a window, in a test or on Linux64.

### Inspector members

| Member | Description |
| --- | --- |
| SetObjects(const aObjects: array of TPersistent), ClearObjects | The objects to inspect. Registered and Trial: every object, and the rows they have in common. Community: the first object only. The grid calls SetObjects from SelectObjects. |
| ObjectCount, GetObject(aIndex) | The inspected objects. |
| Rebuild | Builds the rows again from the objects. The expanded rows and the ids are kept by path. |
| Refresh | Reads the values again. When the objects or the collection items behind the rows changed, it rebuilds instead. |
| RootCount, Root(aIndex) | The top rows: the category rows in the categorized view, the top property rows in the alphabetical view. |
| VisibleCount, VisibleRow(aIndex), IndexOfVisible(aRow) | The rows as they are shown: expanded, filtered and sorted. |
| FindRow(const aPath), GetValue(const aPath) | A row by path, and its canonical value. |
| SetValue(const aPath, aValue), SetRowValue(aRow, aValue) | OnPropertyChanging, the write to every instance in order, Refresh, then one OnPropertyChanged. False when the write was denied, the row is read only or the text does not convert, with the reason in LastError. |
| GetDescription(aRow) | The description of a row: the Descriptions map, then OnGetDescription, which has the last word. |
| Expand(aRow), Collapse(aRow), ExpandAll, CollapseAll | Change what VisibleRow returns. Every row is built when the objects are set. |
| class DefaultCategory(const aPropName) | The built-in category of a property name, empty when the name is not in the table. See Property grid. |
| class CategoryCaption(const aCategory) | The caption of a category identifier. The built-in identifiers Appearance, Behavior, Layout, Data, Accessibility and Misc are translated by the language packs, other identifiers are shown as they are. |
| View, FilterText, ReadOnly, MaxDepth, Categories, Descriptions | The same properties the grid publishes. |
| FormatSettings | The locale of DisplayText. The grid sets it from its own FormatSettings. |
| LastError | Why the last write failed. A refused or read only write gives "'%s' is not a valid value for %s.", a setter that raised an exception gives its message. |
| OnChange | The rows or the values changed. The view model of the grid uses it, so do not assign it on the Inspector of a grid. |
| OnPropertyChanging, OnPropertyChanged, OnGetCategory, OnGetDescription, OnFilterProperty, OnGetCustomRows | The events of the grid. Assign them on the grid, which forwards them. |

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

### Custom rows

Published RTTI shows only published properties. For any other value, a public property, a field, a computed value, handle OnGetCustomRows. It is called for each inspected object when the rows are built and when they are refreshed, so the rows always show the current value. aRows.Add(aName, aCategory, aValueKind, aValue, aReadOnly) adds a row and returns its TsgcPropertyGridCustomRow, where you can also set DisplayName, HasButton, Choices, Description and Tag. A custom row named like a published property replaces it.

A write to a custom row raises OnPropertyChanging and OnPropertyChanged like any other row, with aRow.IsCustom True. The grid cannot write the value itself, so your code applies aRow.Value in OnPropertyChanged. Then the rows are refreshed and OnGetCustomRows reads the new value back.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `CultureInfo Culture { get; set; }` | `CultureInfo` | |
| `string FilterText { get; set; }` | `string` | The same properties the grid publishes. |
| `string LastError { get; }` | `string` | Why the last write failed. A refused or read only write gives "'%s' is not a valid value for %s.", a setter that raised an exception gives its message. |
| `int MaxDepth { get; set; }` | `int` | The same properties the grid publishes. |
| `bool ReadOnly { get; set; }` | `bool` | The same properties the grid publishes. |
| `IReadOnlyList<TsgcPropertyGridRow> Roots { get; }` | `IReadOnlyList<TsgcPropertyGridRow>` | |
| `object SelectedObject { get; set; }` | `object` | |
| `object[] SelectedObjects { get; set; }` | `object[]` | |
| `TsgcPropertyGridView View { get; set; }` | [TsgcPropertyGridView](TsgcPropertyGridView.md) | The same properties the grid publishes. |
| `int VisibleCount { get; }` | `int` | The rows as they are shown: expanded, filtered and sorted. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `Changed` | `EventHandler` | |
| `FilterProperty` | `EventHandler<TsgcPropertyGridFilterEventArgs>` | |
| `GetCategory` | `EventHandler<TsgcPropertyGridCategoryEventArgs>` | |
| `GetCustomRows` | `EventHandler<TsgcPropertyGridCustomRowsEventArgs>` | |
| `GetDescription` | `EventHandler<TsgcPropertyGridDescriptionEventArgs>` | The description of a row: the Descriptions map, then OnGetDescription, which has the last word. |
| `PropertyValueChanged` | `EventHandler<TsgcPropertyGridValueChangedEventArgs>` | |
| `PropertyValueChanging` | `EventHandler<TsgcPropertyGridValueChangingEventArgs>` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Collapse(TsgcPropertyGridRow aRow)` | `void` | Change what VisibleRow returns. Every row is built when the objects are set. |
| `void CollapseAll()` | `void` | Change what VisibleRow returns. Every row is built when the objects are set. |
| `void Expand(TsgcPropertyGridRow aRow)` | `void` | Change what VisibleRow returns. Every row is built when the objects are set. |
| `void ExpandAll()` | `void` | Change what VisibleRow returns. Every row is built when the objects are set. |
| `TsgcPropertyGridRow FindRow(string aPath)` | [TsgcPropertyGridRow](TsgcPropertyGridRow.md) | A row by path, and its canonical value. |
| `object GetValue(string aPath)` | `object` | A row by path, and its canonical value. |
| `int IndexOfVisible(TsgcPropertyGridRow aRow)` | `int` | The rows as they are shown: expanded, filtered and sorted. |
| `void Rebuild()` | `void` | Builds the rows again from the objects. The expanded rows and the ids are kept by path. |
| `void Refresh()` | `void` | Reads the values again. When the objects or the collection items behind the rows changed, it rebuilds instead. |
| `bool SetValue(string aPath, object aValue)` | `bool` | OnPropertyChanging, the write to every instance in order, Refresh, then one OnPropertyChanged. False when the write was denied, the row is read only or the text does not convert, with the reason in LastError. |
| `bool SetValueText(string aPath, string aText)` | `bool` | |
| `TsgcPropertyGridRow VisibleRow(int aIndex)` | [TsgcPropertyGridRow](TsgcPropertyGridRow.md) | The rows as they are shown: expanded, filtered and sorted. |

