# TsgcDiagramLayer

kind: class
unit: sgcDiagram_Model

## Overview

A layer groups items by name. Document.Layers holds the layers; each node and connector names its layer in its Layer property, and an empty name is the default layer.

### Community edition

Without SGC_DIAGRAM_ADVANCED a second Layers.Add raises EsgcDiagramError. A file with more layers loads and saves unchanged, but every layer is drawn and edited as visible and unlocked.

### Example

```pascal
uses
  sgcDiagram_Types, sgcDiagram_Model;

procedure ToggleLayer(aDocument: TsgcDiagramDocument; const aName: string);
var
  oLayer: TsgcDiagramLayer;
begin
  oLayer := aDocument.Layers.Find(aName);
  if oLayer <> nil then
    oLayer.Visible := not oLayer.Visible;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Name: string` | `string` | The name used by the Layer property of the items. |
| `Visible: Boolean` | `Boolean` | False hides the items of the layer in the view and in the export. |
| `Locked: Boolean` | `Boolean` | True keeps the items of the layer from being selected and edited. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
```

