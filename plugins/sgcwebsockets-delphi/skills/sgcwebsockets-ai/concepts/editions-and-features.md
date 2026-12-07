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

| Component | unit |
| --- | --- |
| [TsgcAIChat](../reference/api/TsgcAIChat.md) | sgcAI |
| [TsgcAIAgent](../reference/api/TsgcAIAgent.md) | sgcAI |
| [TsgcAIUsageMeter](../reference/api/TsgcAIUsageMeter.md) | sgcAI |
| [TsgcAIGuardrails](../reference/api/TsgcAIGuardrails.md) | sgcAI |
| [TsgcAIDocumentExtractor](../reference/api/TsgcAIDocumentExtractor.md) | sgcAI |
| [TsgcAIOCRTesseract](../reference/api/TsgcAIOCRTesseract.md) | sgcAI |
| [TsgcAIOCRWindows](../reference/api/TsgcAIOCRWindows.md) | sgcAI |
| [TsgcAIOpenAIChatBot](../reference/api/TsgcAIOpenAIChatBot.md) | sgcAI |
| [TsgcAIOpenAITranslator](../reference/api/TsgcAIOpenAITranslator.md) | sgcAI |
| [TsgcAIOpenAIAssistant](../reference/api/TsgcAIOpenAIAssistant.md) | sgcAI |
| [TsgcAudioRecorderMCI](../reference/api/TsgcAudioRecorderMCI.md) | sgcAI |
| [TsgcAudioPlayerMCI](../reference/api/TsgcAudioPlayerMCI.md) | sgcAI |
| [TsgcAudioRecorderWave](../reference/api/TsgcAudioRecorderWave.md) | sgcAI |
| [TsgcTextToSpeechSystem](../reference/api/TsgcTextToSpeechSystem.md) | sgcAI |
| [TsgcTextToSpeechGoogle](../reference/api/TsgcTextToSpeechGoogle.md) | sgcAI |
| [TsgcTextToSpeechAmazon](../reference/api/TsgcTextToSpeechAmazon.md) | sgcAI |
| [TsgcAIOpenAIEmbeddings](../reference/api/TsgcAIOpenAIEmbeddings.md) | sgcAI |
| [TsgcAIDatabaseVectorFile](../reference/api/TsgcAIDatabaseVectorFile.md) | sgcAI |
| [TsgcAIDatabaseVectorPinecone](../reference/api/TsgcAIDatabaseVectorPinecone.md) | sgcAI |
| [TsgcWSAPIServer_MCP](../reference/api/TsgcWSAPIServer_MCP.md) | sgcAI |
| [TsgcWSAPIClient_MCP](../reference/api/TsgcWSAPIClient_MCP.md) | sgcAI |
| [TsgcAIVoiceAgent](../reference/api/TsgcAIVoiceAgent.md) | sgcAI_VoiceAgent |
| [TsgcAIVoiceTranslator](../reference/api/TsgcAIVoiceTranslator.md) | sgcAI_VoiceTranslator |

## All-Access

Available only in the All-Access edition.

_No components at this edition in the current build._

