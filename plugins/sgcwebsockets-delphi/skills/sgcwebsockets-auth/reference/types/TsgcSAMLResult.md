# TsgcSAMLResult

kind: class
unit: sgcAuth_SAML_SP

## Overview

Result of the validation of a SAML response: authenticated user, attributes and error message.

Result of TsgcSAMLServiceProvider.ProcessResponse. The application creates the object, passes it to **ProcessResponse** and frees it. The identity fields are only filled when the response has been fully validated. The class is declared in the unit `sgcAuth_SAML_SP`.

**Properties**

All the properties are read only.

| Name | Description |
| --- | --- |
| `NameID` | Name identifier of the authenticated user, from the Subject of the Assertion. |
| `NameIDFormat` | Format of the NameID, for example `urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress`. |
| `SessionIndex` | SessionIndex of the AuthnStatement, the identifier of the session at the IdP. |
| `AuthnInstant` | Time of the authentication at the IdP, as written in the AuthnStatement (ISO 8601, UTC). |
| `Issuer` | Entity ID of the identity provider (**IdPEntityID**). |
| `AssertionID` | ID of the accepted Assertion, the value stored in the replay cache. |
| `InResponseTo` | Request ID answered by the response. Empty for an IdP-initiated response. |
| `Attributes` | `TStringList` with one `Name=Value` line per `AttributeValue`. A name repeats when the attribute has several values, for example several groups. `Attributes.Values[Name]` returns the first value. |
| `AttributeFriendlyNames` | `TStringList` with one `Name=FriendlyName` line for every attribute that declares a FriendlyName. |
| `RelayState` | The RelayState passed to **ProcessResponse**. Filled even when the validation fails. |
| `StatusCode` | Top level status code of the Response, `urn:oasis:names:tc:SAML:2.0:status:Success` when the IdP authenticated the user. |
| `ErrorMessage` | Reason of the failure when **ProcessResponse** returns False. Empty on success. |

**Methods**

| Name | Description |
| --- | --- |
| `Clear` | Empties every property. **ProcessResponse** calls it before the validation. |

#### Example

```pascal
oResult := TsgcSAMLResult.Create;
try
  if oSAML.ProcessResponse(vSAMLResponse, vRelayState, vRequestID, oResult) then
  begin
    Memo1.Lines.Add('NameID: ' + oResult.NameID);
    // ... every value of every attribute
    for i := 0 to oResult.Attributes.Count - 1 do
    begin
      vName := oResult.Attributes.Names[i];
      vValue := Copy(oResult.Attributes[i], Length(vName) + 2, MaxInt);
      if oResult.AttributeFriendlyNames.Values[vName] <> '' then
        vName := oResult.AttributeFriendlyNames.Values[vName];
      Memo1.Lines.Add(vName + ': ' + vValue);
    end;
  end
  else
    Memo1.Lines.Add('Error: ' + oResult.ErrorMessage);
finally
  oResult.Free;
end;
```

## Properties

| Delphi | Type |
| --- | --- |
| `AssertionID: string (read-only)` | `string` |
| `AttributeFriendlyNames: TStringList (read-only)` | `TStringList` |
| `Attributes: TStringList (read-only)` | `TStringList` |
| `AuthnInstant: string (read-only)` | `string` |
| `ErrorMessage: string (read-only)` | `string` |
| `InResponseTo: string (read-only)` | `string` |
| `Issuer: string (read-only)` | `string` |
| `NameID: string (read-only)` | `string` |
| `NameIDFormat: string (read-only)` | `string` |
| `RelayState: string (read-only)` | `string` |
| `SessionIndex: string (read-only)` | `string` |
| `StatusCode: string (read-only)` | `string` |

## Methods

```pascal
procedure Clear;
```

