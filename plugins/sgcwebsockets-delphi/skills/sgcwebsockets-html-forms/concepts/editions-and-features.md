# Editions and Features

Components grouped by the minimum sgcWebSockets edition that includes them. Each edition is a superset of the ones above it: Standard < Professional < Enterprise < All-Access. A component listed under an edition is available in that edition and every higher one (All-Access components are the exception: they ship only in All-Access). Editions are derived from the library's `sgcVer.inc`.

## Indy dependency

sgcWebSockets is built on Indy, and which Indy it uses depends on the edition:

- **Standard** and **Professional** editions use the **standard Indy version that ships with Delphi**. Indy is included with Delphi and must be available in your IDE as usual.
- **Enterprise** and **All-Access** editions include and use **eSeGeCe's own custom Indy version**, bundled with the library and selected by the `SGC_CUSTOM_INDY` define. No separate Indy installation is needed for these editions.

This matters when resolving the `Id*` / `sgcId*` units in your `uses` clause and when troubleshooting Indy-related build issues: confirm which Indy your edition links against before changing Indy settings.

## Standard

Available in Standard and higher.

_No components at this edition in the current build._

## Professional

Available in Professional and higher.

_No components at this edition in the current build._

## Enterprise

Available in Enterprise and higher.

_No components at this edition in the current build._

## All-Access

Available only in the All-Access edition.

| Component | unit |
| --- | --- |
| [TsgcHTMLComponent_Form](../reference/api/TsgcHTMLComponent_Form.md) | sgcHTML_Component_Form |
| [TsgcHTMLComponent_InputGroup](../reference/api/TsgcHTMLComponent_InputGroup.md) | sgcHTML_Component_InputGroup |
| [TsgcHTMLComponent_Rating](../reference/api/TsgcHTMLComponent_Rating.md) | sgcHTML_Component_Rating |
| [TsgcHTMLComponent_FileUpload](../reference/api/TsgcHTMLComponent_FileUpload.md) | sgcHTML_Component_FileUpload |
| [TsgcHTMLComponent_DatePicker](../reference/api/TsgcHTMLComponent_DatePicker.md) | sgcHTML_Component_DatePicker |
| [TsgcHTMLComponent_Select](../reference/api/TsgcHTMLComponent_Select.md) | sgcHTML_Component_Select |
| [TsgcHTMLComponent_Edit](../reference/api/TsgcHTMLComponent_Edit.md) | sgcHTML_Component_Edit |
| [TsgcHTMLComponent_Memo](../reference/api/TsgcHTMLComponent_Memo.md) | sgcHTML_Component_Edit |
| [TsgcHTMLComponent_CheckBox](../reference/api/TsgcHTMLComponent_CheckBox.md) | sgcHTML_Component_Edit |
| [TsgcHTMLComponent_RadioGroup](../reference/api/TsgcHTMLComponent_RadioGroup.md) | sgcHTML_Component_Edit |
| [TsgcHTMLComponent_RichEditor](../reference/api/TsgcHTMLComponent_RichEditor.md) | sgcHTML_Component_RichEditor |
| [TsgcHTMLComponent_AutoComplete](../reference/api/TsgcHTMLComponent_AutoComplete.md) | sgcHTML_Component_AutoComplete |
| [TsgcHTMLComponent_MultiSelect](../reference/api/TsgcHTMLComponent_MultiSelect.md) | sgcHTML_Component_MultiSelect |
| [TsgcHTMLComponent_Transfer](../reference/api/TsgcHTMLComponent_Transfer.md) | sgcHTML_Component_Transfer |
| [TsgcHTMLComponent_TimePicker](../reference/api/TsgcHTMLComponent_TimePicker.md) | sgcHTML_Component_TimePicker |
| [TsgcHTMLComponent_DateTimePicker](../reference/api/TsgcHTMLComponent_DateTimePicker.md) | sgcHTML_Component_TimePicker |
| [TsgcHTMLComponent_DateRangePicker](../reference/api/TsgcHTMLComponent_DateRangePicker.md) | sgcHTML_Component_TimePicker |
| [TsgcHTMLComponent_Slider](../reference/api/TsgcHTMLComponent_Slider.md) | sgcHTML_Component_Slider |
| [TsgcHTMLComponent_RangeSlider](../reference/api/TsgcHTMLComponent_RangeSlider.md) | sgcHTML_Component_Slider |
| [TsgcHTMLComponent_ColorPicker](../reference/api/TsgcHTMLComponent_ColorPicker.md) | sgcHTML_Component_ColorPicker |
| [TsgcHTMLComponent_SignaturePad](../reference/api/TsgcHTMLComponent_SignaturePad.md) | sgcHTML_Component_SignaturePad |

