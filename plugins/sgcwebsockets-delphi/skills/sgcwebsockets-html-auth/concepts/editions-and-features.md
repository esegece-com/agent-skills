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
| [TsgcHTMLComponent_Login](../reference/api/TsgcHTMLComponent_Login.md) | sgcHTML_Component_Login |
| [TsgcHTMLComponent_SocialLogin](../reference/api/TsgcHTMLComponent_SocialLogin.md) | sgcHTML_Component_SocialLogin |
| [TsgcHTMLComponent_WebAuthnLogin](../reference/api/TsgcHTMLComponent_WebAuthnLogin.md) | sgcHTML_Component_WebAuthnLogin |
| [TsgcHTMLComponent_OAuthCallback](../reference/api/TsgcHTMLComponent_OAuthCallback.md) | sgcHTML_Component_OAuthCallback |
| [TsgcHTMLComponent_ChatBox](../reference/api/TsgcHTMLComponent_ChatBox.md) | sgcHTML_Component_ChatBox |
| [TsgcHTMLComponent_AIChat](../reference/api/TsgcHTMLComponent_AIChat.md) | sgcHTML_Component_AIChat |
| [TsgcHTMLComponent_Chat](../reference/api/TsgcHTMLComponent_Chat.md) | sgcHTML_Component_Chat |
| [TsgcHTMLComponent_UserManagement](../reference/api/TsgcHTMLComponent_UserManagement.md) | sgcHTML_Component_UserManagement |
| [TsgcHTMLComponent_ImpersonateBanner](../reference/api/TsgcHTMLComponent_ImpersonateBanner.md) | sgcHTML_Component_UserManagement |
| [TsgcHTMLComponent_RolesPermissions](../reference/api/TsgcHTMLComponent_RolesPermissions.md) | sgcHTML_Component_RolesPermissions |

