# Editions and Features

Components grouped by the minimum sgcWebSockets edition that includes them. Each edition is a superset of the ones above it: Standard < Professional < Enterprise < All-Access. A component listed under an edition is available in that edition and every higher one (All-Access components are the exception: they ship only in All-Access). Editions are derived from the library's `sgcVer.inc`.

## Indy dependency

sgcWebSockets is built on Indy, and which Indy it uses depends on the edition:

- **Standard** and **Professional** editions use the **standard Indy version that ships with Delphi**. Indy is included with Delphi and must be available in your IDE as usual.
- **Enterprise** and **All-Access** editions include and use **eSeGeCe's own custom Indy version**, bundled with the library and selected by the `SGC_CUSTOM_INDY` define. No separate Indy installation is needed for these editions.

This matters when resolving the `Id*` / `sgcId*` units in your `uses` clause and when troubleshooting Indy-related build issues: confirm which Indy your edition links against before changing Indy settings.

## Standard

Available in Standard and higher.

| Component | unit |
| --- | --- |
| [TsgcHTTP_OAuth2_Client](../reference/api/TsgcHTTP_OAuth2_Client.md) | sgcHTTP |
| [TsgcHTTP_JWT_Client](../reference/api/TsgcHTTP_JWT_Client.md) | sgcHTTP |

## Professional

Available in Professional and higher.

_No components at this edition in the current build._

## Enterprise

Available in Enterprise and higher.

| Component | unit |
| --- | --- |
| [TsgcHTTP_OAuth2_Server](../reference/api/TsgcHTTP_OAuth2_Server.md) | sgcHTTP |
| [TsgcHTTP_OAuth2_Server_Provider](../reference/api/TsgcHTTP_OAuth2_Server_Provider.md) | sgcHTTP |
| [TsgcHTTP_JWT_Server](../reference/api/TsgcHTTP_JWT_Server.md) | sgcHTTP |
| [TsgcWSAPIServer_WebAuthn](../reference/api/TsgcWSAPIServer_WebAuthn.md) | sgcWebSocket_Server_APIs |
| [TsgcTOTPAuthenticator](../reference/api/TsgcTOTPAuthenticator.md) | sgcAuth_TOTP |
| [TsgcLDAPClient](../reference/api/TsgcLDAPClient.md) | sgcAuth_LDAP_Client |
| [TsgcSAMLServiceProvider](../reference/api/TsgcSAMLServiceProvider.md) | sgcAuth_SAML_SP |
| [TsgcHTTP_OIDC_Client](../reference/api/TsgcHTTP_OIDC_Client.md) | sgcAuth_OIDC_Client |
| [TsgcMailOAuth2](../reference/api/TsgcMailOAuth2.md) | sgcAuth_Mail_OAuth2 |

## All-Access

Available only in the All-Access edition.

_No components at this edition in the current build._

