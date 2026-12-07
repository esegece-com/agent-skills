# TsgcVCLRibbonBackstage

unit: sgcToolbar_Ribbon_VCL

Add `sgcToolbar_Ribbon_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcToolbar_Ribbon_VCL

**TsgcVCLRibbonBackstage** is the backstage of a TsgcVCLRibbon: a full form view opened by the application button, with a strip of commands at the left and one page at a time on the right. Drop it on the form, assign it to the **Backstage** property of the ribbon and add **TsgcVCLRibbonBackstagePage** pages to it at design time, like the sheets of a TPageControl. It is hidden until **ShowBackstage**, then it covers the client area of the form and is brought to the front. See Backstage.

The backstage is form-level only: it must be a child of the form, not of a panel, because it covers the form with BringToFront.

### TsgcVCLRibbonBackstage

| Member | Type | Description |
| --- | --- | --- |
| ActivePage | TsgcVCLRibbonBackstagePage | The page shown (published). |
| ActivePageIndex | Integer | Index of the page shown (public). |
| Pages[Index] | TsgcVCLRibbonBackstagePage | The pages, in creation order (public, read-only). |
| PageCount | Integer | Number of pages (public, read-only). |
| Ribbon | TsgcVCLRibbon | The ribbon that uses it (public, read-only). |
| Nav | TsgcVCLRibbonBackstageNav | The left strip, with the back button and the commands (public, read-only). |
| ExecuteCommand(aIndex) | method | Runs command aIndex of the ribbon BackstageCommands: an rbkPage command selects Pages[PageIndex], an rbkCommand fires OnBackstageCommand and closes the backstage. |
| Color, Font, ParentFont, Visible |  | Published. Color is clWindow and Visible is False by default. |

### TsgcVCLRibbonBackstagePage

A TCustomPanel that accepts controls, streamed in the form file. **PageIndex** is its position in the backstage. Color, Font, ParentColor and ParentFont are published.

### Example

```pascal
procedure TMainForm.FormCreate(Sender: TObject);
var
  oCommand: TsgcRibbonBackstageCommand;
begin
  // RibbonBackstage1 holds the pages PageOpen (0) and PageInfo (1)
  Ribbon.Backstage := RibbonBackstage1;
  oCommand := Ribbon.BackstageCommands.Add;
  oCommand.Caption := 'Open';
  oCommand.Kind := rbkPage;
  oCommand.PageIndex := 0;
  oCommand := Ribbon.BackstageCommands.Add;
  oCommand.Caption := 'Info';
  oCommand.Kind := rbkPage;
  oCommand.PageIndex := 1;
  Ribbon.BackstageCommands.Add.Kind := rbkSeparator;
  oCommand := Ribbon.BackstageCommands.Add;
  oCommand.Name := 'Exit';
  oCommand.Caption := 'Exit';
  oCommand.Kind := rbkCommand;
  Ribbon.OnBackstageCommand := RibbonBackstageCommand;
end;

procedure TMainForm.RibbonBackstageCommand(Sender: TObject;
  aCommand: TsgcRibbonBackstageCommand);
begin
  if aCommand.Name = 'Exit' then
    Close;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Ribbon: TsgcVCLRibbon (read-only)` | [TsgcVCLRibbon](../types/TsgcVCLRibbon.md) | `__property TsgcVCLRibbon * Ribbon /* read-only */;` | The ribbon that uses it (public, read-only). |
| `Nav: TsgcVCLRibbonBackstageNav (read-only)` | [TsgcVCLRibbonBackstageNav](../types/TsgcVCLRibbonBackstageNav.md) | `__property TsgcVCLRibbonBackstageNav * Nav /* read-only */;` | The left strip, with the back button and the commands (public, read-only). |
| `Pages[Index: Integer]: TsgcVCLRibbonBackstagePage (read-only)` | [TsgcVCLRibbonBackstagePage](../types/TsgcVCLRibbonBackstagePage.md) | `__property TsgcVCLRibbonBackstagePage * Pages[Index: Integer] /* read-only */;` | The pages, in creation order (public, read-only). |
| `PageCount: Integer (read-only)` | `Integer` | `__property int PageCount /* read-only */;` | Number of pages (public, read-only). |
| `ActivePageIndex: Integer` | `Integer` | `__property int ActivePageIndex;` | Index of the page shown (public). |
| `ActivePage: TsgcVCLRibbonBackstagePage` | [TsgcVCLRibbonBackstagePage](../types/TsgcVCLRibbonBackstagePage.md) | `__property TsgcVCLRibbonBackstagePage * ActivePage;` | The page shown (published). |
| `Color` |  | `__property Color;` | Published. Color is clWindow and Visible is False by default. |
| `Font: TFont` | `TFont` | `__property TFont * Font;` | Published. Color is clWindow and Visible is False by default. |
| `ParentFont: Boolean` | `Boolean` | `__property bool ParentFont;` | Published. Color is clWindow and Visible is False by default. |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` | Published. Color is clWindow and Visible is False by default. |

## Methods

Delphi

```pascal
procedure GetChildren(Proc: TGetChildProc; Root: TComponent);
procedure ExecuteCommand(aIndex: Integer);
```

C++Builder

```cpp
void __fastcall GetChildren(TGetChildProc Proc, TComponent * Root);
void __fastcall ExecuteCommand(int aIndex);
```

| Methods | Description |
| --- | --- |
| `ExecuteCommand` | Runs command aIndex of the ribbon BackstageCommands: an rbkPage command selects Pages[PageIndex], an rbkCommand fires OnBackstageCommand and closes the backstage. |

## Method details

### ExecuteCommand

Runs command aIndex of the ribbon BackstageCommands: an rbkPage command selects Pages[PageIndex], an rbkCommand fires OnBackstageCommand and closes the backstage.

```pascal
procedure ExecuteCommand(aIndex: Integer);
```

```cpp
void __fastcall ExecuteCommand(int aIndex);
```

