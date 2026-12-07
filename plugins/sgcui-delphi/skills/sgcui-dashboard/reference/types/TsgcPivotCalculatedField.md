# TsgcPivotCalculatedField

kind: class
unit: sgcPivotGrid_Fields

## Overview

**Unit:** sgcPivotGrid_Fields

**TsgcPivotCalculatedField** is an item of TsgcPivotEngine.CalculatedFields (TsgcPivotCalculatedFields): a Double column computed per source row from an expression, which fields use through FieldName = Name like a source column. Advanced edition, see Calculated fields for the syntax.

### TsgcPivotCalculatedFields

| Method | Returns | Description |
| --- | --- | --- |
| Add | TsgcPivotCalculatedField | Adds a calculated field. |
| IndexOfName(aName) | Integer | The index of a calculated field, -1 when there is none. |
| Items[aIndex] | TsgcPivotCalculatedField | The calculated fields. |

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Name: string` | `string` | The name fields refer to. It must not be the name of a source column. |
| `Expression: string` | `string` | The expression, for example [Revenue] - [Cost]. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
```

