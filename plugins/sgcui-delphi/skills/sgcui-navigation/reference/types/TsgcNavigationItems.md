# TsgcNavigationItems

kind: class
unit: sgcNavigation_Model

## Overview

**Unit:** sgcNavigation_Model

**TsgcNavigationItems** is the collection of TsgcNavigationItem of a navigation bar, a TOwnedCollection, so the items are edited at design time with the standard collection editor and are stored in the form file. The order of the collection is the order of the rows. A group header owns the items that follow it until the next header.

### Example

```pascal
uses
  Forms, Classes, Controls, StdCtrls, ActnList, ImgList, Graphics,
  sgcUICore_Theme, sgcNavigation_Model, sgcNavigation_VCL;

procedure TfrmMain.SetupAccordion;
begin
  FNav.Items.BeginUpdate;
  try
    FNav.Items.Clear;
    // a group header owns the items that follow it until the next header
    FNav.Items.AddItem('Sales', '', True);
    FNav.Items.AddItem('Orders', 'O');
    FNav.Items.AddItem('Customers', 'C').Badge := '3';
    FNav.Items.AddItem('Inventory', '', True).Expanded := False;
    FNav.Items.AddItem('Products', 'P');
    FNav.Items.AddItem('Stock', 'S');
    FNav.Items.AddItem('Admin', '', True).Expanded := False;
    FNav.Items.AddItem('Users', 'U');
  finally
    FNav.Items.EndUpdate;
  end;
  FNav.Mode := nbmAccordion;
  // False: expanding a group closes the others
  FNav.AllowMultiExpand := False;
  // expand the Inventory group (index 3) from code
  FNav.Model.ToggleGroup(3);
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Items[Index: Integer]: TsgcNavigationItem` | [TsgcNavigationItem](./TsgcNavigationItem.md) | The item at an index. It is the default property, so Nav.Items[2] is the third item. |

## Methods

```pascal
function Add: TsgcNavigationItem;
function AddItem(const aCaption: string; const aGlyph: string = ''; aIsGroup: Boolean = False): TsgcNavigationItem;
```

| Methods | Description |
| --- | --- |
| `Add` | Adds an empty item at the end. |
| `AddItem` | Adds an item, or a group header when aIsGroup is True, with its Caption and Glyph, and returns it. |

## Method details

### Add

Adds an empty item at the end.

```pascal
function Add: TsgcNavigationItem;
```

```cpp
TsgcNavigationItem * __fastcall Add();
```

**Returns:** TsgcNavigationItem

### AddItem

Adds an item, or a group header when aIsGroup is True, with its Caption and Glyph, and returns it.

```pascal
function AddItem(const aCaption: string; const aGlyph: string = ''; aIsGroup: Boolean = False): TsgcNavigationItem;
```

```cpp
TsgcNavigationItem * __fastcall AddItem(const UnicodeString aCaption, const UnicodeString aGlyph = '', bool aIsGroup = False);
```

**Returns:** TsgcNavigationItem

