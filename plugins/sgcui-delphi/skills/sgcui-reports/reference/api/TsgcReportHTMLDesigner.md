# TsgcReportHTMLDesigner

unit: sgcReports_HTML_Designer

Add `sgcReports_HTML_Designer` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_HTML_Designer (package sgcReportsHTML)

Browser based band designer that edits a JSON report definition against the schema, showing a live preview through the same endpoint. Descends from `TsgcHTMLComponent`. Requires `TsgcReportHTTPEndpoint.DesignerEnabled := True`. See How to: the web report designer.

The page it renders is a full drag and drop band designer, not a plain form editor:

- A page, band and item tree on the left, driven by the current definition.
- A band canvas, in millimeters regardless of the report's own `Units`, where items are dragged and resized with the pointer, snap to the grid, and can be nudged with the keyboard.
- A property inspector generated from `schema.json`, so it follows the fields and enums of the report definition rather than a hardcoded form.
- Save, which posts the definition to `{name}/definition` and highlights the offending field when the server rejects it, from the JSON path in the error response.
- Preview, which posts the definition to `{name}/preview.png` and shows the rendered page without saving.
- Undo and redo over the in-memory edit history, and a Download JSON button that saves the current definition as a file.

### Inherited reports

The page loads the report from `{name}/design`, which returns the whole report and, when the report inherits from a base report, its whole base. For an inherited report:

- Inherited pages, bands, items and styles are marked: italic tree nodes, an italic band caption and a dashed outline on inherited items.
- Inspector fields whose value differs from the base are bold. The name of an inherited object, `inheritsFrom` and `units` are read only.
- An inherited band cannot be moved; new bands move freely.
- Save and Preview send the whole report with `flat=1`. The endpoint keeps the base, and `OnBeforeSaveDefinition` receives the differences from the base.
- The Download JSON button becomes **Download JSON (flattened)** and downloads the whole report without `inheritsFrom`.

### Report parameters

The page edits the report parameters and sends their values to the preview:

- The properties of the report have a **parameters** group. Each parameter has its own group with name, caption, dataType, defaultValue (one value per line when multiValue), defaultExpression, required, multiValue, values (value=caption per line), listSourceName, listValueField and listDisplayField, then Up, Down and Delete. **+ Parameter** adds one named Parameter1, Parameter2 and so on. Values that are the default are not written to the JSON.
- A new name is checked at once: `Parameter 2: invalid name "x"` and `Parameter 2: duplicate name "x"` (not case sensitive). Save and Preview check the parameters first: the names, every defaultValue line and the value part of every values line for the data type (`invalid value "x" for property DefaultValue`), and that a list data source has a value field. The first error shows in the error bar and marks the field.
- In an inherited report an inherited parameter is shown as "Parameter n (inherited)" with its name read only and its changed fields in bold. Two inherited parameters cannot change places ("Inherited parameters keep the order of the base report."); an inherited parameter can be deleted.
- The tree has a **Parameters** folder after the styles, with one node per parameter. A click on a node while a text field of the designer has the focus inserts `[:Name]` at the caret; otherwise it opens the parameter. A node can also be dragged into a text field as `[:Name]`.
- When the report has parameters, the preview shows a values row with one input per parameter: a select for a value list (select multiple for multiValue), a textarea for multiValue without a list, a select with an empty entry, true and false for a Boolean, a number, date or datetime-local input, and a text input for a string or a list data source. The first preview of a parameter never entered opens the row with "Enter the report parameters and press Apply." and sends nothing. Apply checks the required parameters (`Parameter "Customer" is required`; a parameter with a default needs no value), keeps the values for the session and renders the page.
- The preview request carries one `param.Name=value` key per value. An empty input sends no key, so the endpoint uses the default of the parameter. The errors of the preview route show in the values row.

### Example

```pascal
reportEndpoint.DesignerEnabled := True;
reportDesigner.Endpoint := reportEndpoint;
reportDesigner.ReportName := 'sales';
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Endpoint: TsgcReportHTTPEndpoint` | [TsgcReportHTTPEndpoint](../types/TsgcReportHTTPEndpoint.md) | `__property TsgcReportHTTPEndpoint * Endpoint;` | The endpoint the designer reads the schema, definition and preview routes from; must have `DesignerEnabled` set to `True`. |
| `ReportName: string` | `string` | `__property UnicodeString ReportName;` | Name of the report definition being edited. |
| `DesignerHeight: Integer` | `Integer` | `__property int DesignerHeight;` | Height, in CSS pixels, of the embedded designer, default 640. |

