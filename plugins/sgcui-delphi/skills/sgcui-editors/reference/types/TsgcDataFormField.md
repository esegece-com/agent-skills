# TsgcDataFormField

kind: class
unit: sgcEditors_DataForm

## Overview

**Unit:** sgcEditors_DataForm. **Classes:** TsgcDataFormField (TCollectionItem) and TsgcDataFormFields (TOwnedCollection)

A field describes one value of a data form: which TField or property it edits, its caption, the kind of editor, the validation rules and where it goes in the layout. The builders fill the collection from a dataset or a class, and you can change any field afterwards or write the whole collection yourself. The .NET data forms use the same model, where FieldName is called DataMember. The unit is framework neutral and compiles for Linux64 too.

### Kinds

| Kind | Value | Found for |
| --- | --- | --- |
| edfString | text | string and fixed char fields, string and char properties |
| edfMemo | text with line breaks | memo fields, TStrings properties |
| edfMask | text | string fields with an EditMask |
| edfEmail | text, checked as an email address | set by you |
| edfInteger | number | integer, word, large integer and autoinc fields, integer properties |
| edfFloat | number | float and BCD fields, floating point properties |
| edfCurrency | number | currency fields, float or BCD fields with Currency True, Currency properties |
| edfDate, edfTime, edfDateTime | date, time, date and time | date, time, date time and timestamp fields, TDate, TTime and TDateTime properties. A C++Builder TDate or TTime property carries the TDateTime type info and gives edfDateTime, so set Kind to edfDate or edfTime on that field. |
| edfBoolean | true or false | boolean fields and properties, also a C++Builder bool property (classic and clang compilers) |
| edfChoice | one of Options | enumeration properties |
| edfLookup | a key of the lookup dataset | lookup fields |
| edfColor, edfRating | colour, number | set by you |

Fields of other types (BLOB, graphic, ADT) are skipped by the builders.

### TsgcDataFormFields

| Member | Description |
| --- | --- |
| Add: TsgcDataFormField | Adds a field. |
| FindField(aFieldName): TsgcDataFormField | The first field whose FieldName matches, without case. nil when none. |
| SortByOrder | Reorders the fields by Order. Fields with the same Order keep their position. |
| Items[aIndex] | The fields, the default property. |

### Functions of the unit

The hosts use these functions, and you can call them for your own forms:

| Function | Description |
| --- | --- |
| sgcDataFormFieldsFromDataSet(aDataSet, aFields) | Clears aFields, then one field per TField of a supported type. |
| sgcDataFormFieldsFromClass(aClass, aFields) | Clears aFields, then one field per published property of a supported kind. The class needs published RTTI, a TPersistent descendant. |
| sgcDataFormCaptionOfName(aName) | A caption from a name: `FirstName` gives "First name", `CustomerID` "Customer ID" and `FIRST_NAME` "First name". |
| sgcDataFormKindOfField(aField) | The kind of a TField, edfAuto for a type the form skips. |
| sgcDataFormReadField, sgcDataFormWriteField | The canonical text of a TField, and writing one. An empty text writes Null unless the field is Required. |
| sgcDataFormReadProp, sgcDataFormWriteProp | The canonical text of a published property, and writing one. |
| sgcDataFormBuildRules(aField, aRules, aControl) | Adds the Required, Range, Length, Regex and Email rules of a field to a rule collection of sgcUICore. |
| sgcDataFormSmartPasteFields(aFields, aOut) | The Smart Paste descriptions of the visible fields that are not read only. A choice lists the value and the caption of every option. |
| sgcDataFormChoiceValue(aField, aText) | The option value of a choice field for aText, which is an option value or the caption of a `Caption=Value` option, case insensitive, values first. aText unchanged when nothing matches or the field is not a choice. |
| sgcDataFormPasteFits(aField, aValue, aMessage) | True when a pasted canonical value fits MinValue, MaxValue and MaxLength of the field. Else False, and aMessage is the rule message or the ErrorMessage of the field. |
| sgcDataFormBuildLayout(aFields, aModel) | Fills a TsgcLayoutModel with the groups, tabs and items of the fields. |

Canonical text is the same on every locale: a number with a `.` decimal separator, a date as `2026-10-24`, a time as `14:30:00`, a boolean as `true` or `false`.

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `AIFilled: Boolean` | `Boolean` | True when the last Smart Paste wrote the field. Cleared by the next paste, a scroll, Save, Cancel and ClearAIFilled. |
| `EffectiveKind: TsgcDataFormFieldKind` | [TsgcDataFormFieldKind](./TsgcDataFormFieldKind.md) | Kind, or when Kind is edfAuto the kind of DataField, else the kind the builder found, else edfString. |
| `Editor: TComponent` | `TComponent` | The editor the form created for the field, nil when it has none. |
| `LayoutItem: TsgcLayoutItem` | [TsgcLayoutItem](./TsgcLayoutItem.md) | The layout item of the field, named `df_` plus FieldName. |
| `DataField: TField` | `TField` | Dataset mode: the TField of FieldName while the dataset is open. |
| `FieldName: string` | `string` | The TField or the published property the field edits. The key of the field, matched without case. |
| `Caption: string` | `string` | The caption in the layout and in the error messages. The dataset builder takes the DisplayLabel of the TField, the class builder the property name as words. |
| `Kind: TsgcDataFormFieldKind` | [TsgcDataFormFieldKind](./TsgcDataFormFieldKind.md) | edfAuto (default) takes the kind of the TField or the property. See the kinds below. |
| `Required: Boolean` | `Boolean` | An empty value is an error. Default False. The dataset builder copies TField.Required, except for read only fields. |
| `ReadOnly: Boolean` | `Boolean` | The editor is read only and Smart Paste skips the field. Default False. |
| `Visible: Boolean` | `Boolean` | False gives the field no editor. Default True. A hidden TField gives a hidden field. |
| `MinValue: string` | `string` | The range in canonical text: `10`, `9.5`, `2026-01-31`. Empty is open. Spin and currency editors get the limits when both are set, and the validator checks a one sided range too. |
| `MaxValue: string` | `string` | The range in canonical text: `10`, `9.5`, `2026-01-31`. Empty is open. Spin and currency editors get the limits when both are set, and the validator checks a one sided range too. |
| `MinLength: Integer` | `Integer` | The length in characters, 0 is open. The dataset builder sets MaxLength to the Size of string fields. |
| `MaxLength: Integer` | `Integer` | The length in characters, 0 is open. The dataset builder sets MaxLength to the Size of string fields. |
| `Pattern: string` | `string` | A regular expression of the sgcUICore subset that the whole value must match. |
| `EditMask: string` | `string` | The mask of an edfMask field, in the format of the masked edit. |
| `DisplayFormat: string` | `string` | The display format of a number editor. |
| `Options: TStrings` | `TStrings` | The options of an edfChoice field, one `Value` or `Caption=Value` line each. The editor shows the caption and the field stores the value. An enumeration property gets one `Caption=Value` line per identifier: the value is the identifier, the caption the identifier without its lowercase prefix, as words, so `opNormal` shows Normal and `osPartlyShipped` Partly shipped. |
| `HelpText: string` | `string` | The text hint and hint of the editor. Smart Paste adds it to the description of the field. |
| `ErrorMessage: string` | `string` | Replaces the message of every rule of the field. %s is the caption. |
| `Group: string` | `string` | The caption of the group the field goes into. Empty is the root. Fields with the same Group share one group. |
| `Tab: string` | `string` | The caption of a tab page. The tabbed fields of a container go into one tabbed group, placed where the first of them appears. |
| `Order: Integer` | `Integer` | The position. The builders number the fields in source order. |
| `ColumnSpan: Integer` | `Integer` | The columns the item covers in a group with several Columns. Default 1. |
| `Width: Integer` | `Integer` | The width of the editor in DIPs, 0 (default) fills the column. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
```

