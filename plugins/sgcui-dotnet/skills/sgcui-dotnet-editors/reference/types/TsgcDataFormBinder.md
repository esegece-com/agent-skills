# TsgcDataFormBinder

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `bool Bof { get; }` | `bool` |
| `bool CanAddNew { get; }` | `bool` |
| `bool CanDelete { get; }` | `bool` |
| `bool CanModify { get; }` | `bool` |
| `int Count { get; }` | `int` |
| `object Current { get; }` | `object` |
| `string DataMember { get; set; }` | `string` |
| `object DataSource { get; set; }` | `object` |
| `bool Editing { get; }` | `bool` |
| `bool Eof { get; }` | `bool` |
| `bool IsNew { get; }` | `bool` |
| `Type ItemType { get; }` | `Type` |
| `IList List { get; }` | `IList` |
| `int Position { get; set; }` | `int` |
| `TsgcDataFormSource SourceKind { get; }` | [TsgcDataFormSource](TsgcDataFormSource.md) |
| `DataTable Table { get; }` | `DataTable` |

## Events

| Event | Handler |
| --- | --- |
| `OnDataChange` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `OnStateChange` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool AddNew()` | `bool` |
| `bool BeginEdit()` | `bool` |
| `bool CanRunAction(TsgcDataFormAction aAction)` | `bool` |
| `bool CancelEdit()` | `bool` |
| `bool Delete()` | `bool` |
| `bool EndEdit()` | `bool` |
| `bool GenerateFields(TsgcDataFormFields aFields)` | `bool` |
| `string GetValue(TsgcDataFormField aField)` | `string` |
| `TsgcDataFormFieldKind KindOf(TsgcDataFormField aField)` | [TsgcDataFormFieldKind](TsgcDataFormFieldKind.md) |
| `Type MemberType(TsgcDataFormField aField)` | `Type` |
| `bool RunAction(TsgcDataFormAction aAction)` | `bool` |
| `bool SetValue(TsgcDataFormField aField, string aCanonical)` | `bool` |

