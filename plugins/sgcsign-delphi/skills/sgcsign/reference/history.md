# Version history

Changes per sgcSign release, newest first. Source: history.txt.

*******************************************************

 sgcSign

*******************************************************

 [*] : Bug
 [+] : New
 [-] : Deleted
 [/] : Breaking changes

Versions
--------

## 2026.9.0: 2026 September

 [+] Windows certificate store: the certificate list can now carry the details you need to tell one certificate from another, the SHA-1 thumbprint, the NIF, the serial number, the issuer and the validity dates. It can also leave out expired certificates and certificates without a private key, which are the ones you cannot sign with anyway. This helps when you hold several certificates issued to the same name by different providers, because the thumbprint listed can be passed straight to SelectCertificateByThumbprint. A new EnumerateCertificateList call returns the same information as objects instead of text, and the call without parameters keeps working exactly as before. Requested by a customer, thank you.
 [+] PKCS#11 tokens and PFX/PKCS#12 files get the same certificate list, with thumbprint, NIF, serial number, issuer and validity, and the same SelectCertificateByThumbprint, that the Windows certificate store already had. A smart card holding both an expired and a renewed certificate under the same name, or a PFX file bundling a signing certificate with its issuing chain, can now be told apart the same way. Requested by a customer, thank you.
 [+] PAdES: two new profiles. spPAdESBasicT signs with just an embedded timestamp and no revocation data. spPAdESDocumentArchive adds a genuine archive timestamp on top of the long term profile, a second, later timestamp covering the whole document including its revocation data, so the file stays checkable even once the first timestamp's own validity window has passed. Adobe Acrobat shows it as a separate "document time stamp" entry in the signature panel. Requested by a customer, thank you.
 [+] PKCS#11: a multi-slot card, common with Polish qualified-signature cards that put separate certificates behind separate PINs, can now be inventoried without providing any PIN at all. EnumerateCertificateList(aSlotIndex, aFilters, aLogin) reads one specific slot and the new EnumerateCertificateListAllSlots reads every slot on the token, both without logging in by default, so you can see what is on the card before deciding which container's PIN to ask for. The certificate list now also carries which slot and which token each certificate came from. Requested by a customer, thank you.
 [+] Key providers: a new GetIssuerCertificate call finds the certificate that issued the one you are signing with, searched in the Windows certificate store, among the certificates bundled inside a PFX file, or among the certificate objects a PKCS#11 token itself carries, which some USB tokens ship right alongside the signing certificate. It can also be asked about a certificate from a different provider, so a card whose issuing certificate is not on the card itself can look it up in the Windows store instead. The match is checked cryptographically rather than by name alone, so a certificate authority that has since changed its signing key is not confused with its predecessor. Requested by a customer, thank you.
 [+] PAdES: when OCSPClient is assigned and IssuerCertificate is left empty, the issuing certificate is now found automatically the same way XAdES signing already did, instead of having to be supplied by hand. Requested by a customer, thank you.
 [+] Certificates: the subject and the issuer of a certificate now report every attribute they carry, not just the seven the parser recognised. Surname, given name, title, street, postal code, business category and organization identifier are read by name, and the postal address, which is a structured field rather than plain text, is decoded into readable lines instead of coming out as unreadable characters. Any other attribute can be read by its OID with GetSubjectAttribute and GetIssuerAttribute, and the complete list is available in order through SubjectAttributeCount, SubjectAttributeOID and SubjectAttributeValue, so a name that holds the same attribute twice no longer loses the first one. Requested by a customer, thank you.
 [+] TSA: timestamp requests can now be signed. Some qualified timestamp authorities, the Polish ones in particular, only accept a request that is itself signed inside a CMS structure. Set RequestFormat to trfCMS and assign a KeyProvider, which can be the same smart card, PFX file, Windows certificate or cloud key you sign documents with. SignOptions exposes the parts of the structure that differ between authorities, and two new events, OnBeforeSendRequest and OnAfterReceiveResponse, hand you the exact bytes sent and received. The default is unchanged, so existing code keeps sending a plain request. The default shape of the signed request now matches a real accepted request against PWPW Sigillum's TSA, confirmed from a packet capture: no signed attributes, the signature computed directly over the timestamp request. Set SignOptions.IncludeSignedAttributes to True for an authority that expects the more common form instead. Requested by a customer, thank you.
 [+] Key providers: a new GetCertificateChain call returns the whole certificate path, the signing certificate first and then each issuer in turn, for showing a chain in the interface instead of just the immediate issuer. It follows the same issuer resolution GetIssuerCertificate uses, so it works with the Windows certificate store, a PFX file and a PKCS#11 token, including a card that carries only your own certificate, and it stops on its own at a self signed certificate or as soon as the next issuer cannot be found. Requested by a customer, thank you.
 [+] PKCS#11: a new TokenSlotCount call reports how many slots actually hold a token, which is not the same number as EnumerateSlots.Count as soon as any reader is empty or any profile is uninitialised. The addressable range for EnumerateCertificateList(aSlotIndex, ...) is 0 to TokenSlotCount - 1, so a loop written against EnumerateSlots.Count could run one slot too far and raise an out of range error, which is what happened on a card read through a dual interface reader that also exposes an empty module socket as a slot. Requested by a customer, thank you.
 [+] Key providers: a new IssuerLookup property decides where the issuing certificate is looked for. Most qualified signature cards carry only your own certificate and nothing of the chain above it, so asking the card alone returned a chain of one. The Windows certificate store is now searched as well by default, which is where those certificates end up once the card software is installed, and GetCertificateChain reports the whole path. Add iluAIA to allow the issuing certificate to be downloaded from the address printed inside the certificate itself, which is off by default because resolving an issuer should not reach the network unless you asked for it. Set it to iluProvider alone to keep the provider answering only from its own material. Requested by a customer, thank you.
 [+] PAdES: a new CRLFiles property, matching the one XAdES already had, embeds revocation lists you supply yourself. The long term pass already downloads the list that each certificate publishes for itself, so this is for the certificate authority that publishes none and whose revocation lives in the list issued by its own root, which cannot be discovered from the certificate.

 [*] PAdES: a document signed with an invisible signature, which is the default, opened in Adobe Acrobat as "at least one signature is invalid" and the Signatures panel listed nothing at all. The signature itself was correct, the problem was that the signature field was never attached to a page of the document, so Acrobat found it but could not place it. Visible signatures were not affected. Reported by a customer with a sample PDF, thank you.
 [*] PAdES: documents whose page keeps its annotations in a separate object are now handled too. On those documents the signature field was also left unattached, with the same result in Acrobat.
 [*] PAdES: the signing time was read from the computer clock but written as if it were UTC, so a signature made at 15:00 in Madrid was stamped as 15:00 UTC, two hours early. The date in the signature dictionary and the date inside the signature now both use real UTC.
 [*] PAdES: the Profile and TSAClient properties did nothing at all. Setting Profile.Profile to spPAdESLTV and assigning a TSAClient produced a signature identical to the basic profile, with no timestamp and no revocation data, which is why Adobe Acrobat reported the signature as not supporting long term validation. TSAClient now embeds a real timestamp from your time authority in the signature, and two new properties, OCSPClient and IssuerCertificate, add the signing certificate's revocation status to the file so it can still be checked without going back online. Reported by a customer, thank you.
 [*] PAdES: the long term validation profile was labelled internally as an archive profile, even though it never produced an archive timestamp. It is labelled correctly now; this does not change what the profile signs. Reported by a customer, thank you.
 [*] Setting a profile through Profile.Profile, the normal way to select one, only recorded which profile was requested and never actually applied it, so the signature level, the timestamp and revocation settings and the rest of that profile's fields kept whatever value they already had. Setting a profile now applies it as intended. Reported by a customer, thank you.
 [*] PKCS#11: a login that failed, or was intentionally skipped, could leave the connection to the card open, after which every later certificate listing silently reported the first slot no matter which slot was actually requested. Fixed, and listing certificates now opens a read-only connection, which is less likely to be refused while another application also has the card open.
 [*] PKCS#11: EnumerateSlots numbered every slot including empty readers, while SlotIndex only counted slots that hold a card, so the two disagreed as soon as one slot was empty and the number shown was not the number to assign to SlotIndex. They agree now.
 [*] .NET: signatures could not be verified by other software. The issuer name inside the signature was wrapped one time too many, so no reader could match the signature to the certificate that made it, and Adobe Acrobat and other verifiers reported the signer as unknown. This affected PDF, CAdES and Authenticode signatures produced by the .NET version, so documents signed with an earlier .NET version should be signed again. The Delphi version was never affected.
 [*] Certificates: a qualified company seal certificate reported no tax number. These certificates carry no serial number attribute at all, they keep the company identity in the organization identifier as VATPL followed by the NIP, and the KSeF helper only looked at the serial number. GetNIP now falls back to the organization identifier, so company seal certificates identify the company they belong to. Reported by a customer, thank you.
 [*] TSA: when the timestamp server answered with an HTTP error, for example 401 on a server that only accepts authorized requests, the reported error was "Invalid TSA response: expected SEQUENCE", because the error page was handed to the parser as if it were a timestamp. The HTTP status is now checked first and reported as it is. When the authority refuses the request properly, the reason it sends back is reported too, instead of a bare "rejection".
 [*] TSA: the Timeout property was never applied to the connection, so a timestamp server that did not answer held the request for the system default instead of the value you set.
 [*] TSA: the request nonce came from a generator reseeded from the system clock on every call, so two requests made in the same instant could carry the same nonce, and the values were predictable. The nonce now comes from the system cryptographic generator, and the response is checked to confirm the authority echoed the same value back. About one request in five hundred also encoded the nonce in a form that a strict authority can reject, and that encoding is now correct.
 [*] PAdES: a long term signature did not carry enough for Adobe Acrobat to check it. Acrobat reported that the signature contains an embedded timestamp which could not be verified, and that the signature does not support LTV, even though the signature itself was valid. The file carried only the signing certificate, its issuer and one revocation response, and nothing at all about the timestamp. A timestamp token normally travels with just the timestamping certificate inside it, so without the certificate that issued it no reader can check where the timestamp came from. The validation data now carries the whole path of the signing certificate and the whole path of the timestamp, each one completed from the address the certificate publishes when a link is missing, together with the revocation list covering every certificate in both. Reported by a customer, thank you.
 [*] OCSP: the responder address was read from the wrong entry of the certificate. A certificate publishes several addresses in the same extension, one for the revocation responder and one for downloading the issuing certificate, and the code took the first one that merely looked like a web address instead of the one actually marked as the responder. On a certificate that lists the issuer download first, which many qualified certificates do, the revocation request went to the download address and came back unusable, reported as "OCSPClient returned an empty OCSP response". The responder address is now selected by its own identifier, so the order the certificate happens to use no longer matters. This affected PAdES and XAdES long term signing wherever OCSPClient was assigned. Reported by a customer, thank you.
 [*] XAdES: automatic resolution of the issuing certificate, used to embed long term revocation data, matched by certificate name and authority key identifier alone with no cryptographic check, and silently fell back to whichever certificate was listed first, or to the signing certificate itself, when nothing matched. Either fallback can build the revocation request against the wrong certificate, which is indistinguishable at that point from a correct one and gets embedded as if it were. It now uses the same cryptographically verified match PAdES and the key providers use, can resolve the issuer through the KeyProvider as well as from listed files, and reports a clear error instead of guessing when the issuer cannot be found. Delphi and .NET both affected.






## 2026.8.0: 2026 August

 [+] New TsgcXMLDSigSigner component: signs XML with plain XML-DSig, no XAdES properties. One generic component driven entirely by configuration, so a signed SAML 2.0 assertion and a SOAP WS-Security message are two configurations of it rather than two different components.
 [+] Sign any element by its ID attribute. The attribute name is configurable because it differs by standard: ID for SAML, wsu:Id for WS-Security, Id for XAdES. The signer can add it when the element does not have one.
 [+] Support for the InclusiveNamespaces PrefixList of exclusive canonicalization, needed when a prefix appears only inside an attribute value such as xsi:type="xs:string". Without it the declaration is dropped and the digest changes, which is a common cause of a counterparty rejecting a signature.
 [+] Signature placement control: first or last child of any element, or immediately before or after a named sibling. SAML requires the signature between saml2:Issuer and saml2:Subject.
 [+] KeyInfo content is selectable: certificate, subject name, issuer and serial, RSA key value, or any combination.
 [+] TsgcDocumentSigner can produce plain XML-DSig, by setting Format to sfXMLDSig and configuring its XMLDSig property.
 [+] sgcSign Server: new /api/v1/sign/xmldsig endpoint with the same configuration as JSON, documented in the OpenAPI specification.
 [+] RSASSA-PSS signatures are now verified, covering the MGF1 forms and explicit PSS parameters. A variant that cannot be checked is reported as indeterminate with the reason. The German EU Trusted List now verifies.
 [+] Documents carrying more than one signature are now fully verified, every signature checked.
 [+] sgcsign CLI: new WinHTTP transport, the default on Windows, which signs over HTTPS without any OpenSSL DLL. TLS 1.2 and 1.3 come from the operating system, trust comes from the Windows certificate store, and the system proxy settings are honoured. The new --transport option selects auto, winhttp or indy.
 [+] sgcsign CLI: new --openssl-api, --openssl-dir, --cacert and --tls-version options for the indy transport. --openssl-api defaults to auto, which probes OpenSSL 3.0, then 1.1, then 1.0, and uses the newest library that loads, so the client is no longer tied to OpenSSL 1.0.2. Each option also reads an environment variable: SGCSIGN_TRANSPORT, SGCSIGN_OPENSSL_API, SGCSIGN_OPENSSL_DIR, SGCSIGN_CACERT and SGCSIGN_TLS_VERSION.
 [+] sgcSign Server: new server.tls.provider setting, openssl or schannel. With schannel the HTTPS listener uses the Windows TLS stack and needs no OpenSSL DLL at all, taking either a PFX through cert_file and password, or a certificate already in the Windows store through cert_hash, cert_store_name and cert_store_path.
 [+] sgcSign Server: new server.tls.openssl_api setting, auto by default, which probes OpenSSL 3.0, then 1.1, then 1.0 and uses the newest library that loads. An explicit 1.0, 1.1 or 3.0 pins one generation. New server.tls.openssl_dir and server.tls.version_min settings, and the startup banner now reports the TLS provider and the API actually in use.
 [+] sgcSign Server: the TLS certificate password can be supplied through server.tls.password_env, which names an environment variable and takes precedence over the literal password key, matching how every other secret in the configuration file is handled.

 [*] Security: a document with two or more signatures was reported as valid after checking only the first one. The enveloped-signature transform also removed the first signature in the document rather than the one being verified, and reused the first SignedInfo when checking any later signature.
 [*] Security: a processing instruction whose target starts with "xml", such as the common xml-stylesheet, was discarded as if it were the XML declaration and left out of the digest, so it could be deleted or altered after signing while the signature still verified. Documents of that shape should be signed again.
 [*] EU Trusted Lists and any document using xml:lang or another xml: attribute failed verification. The xml prefix is bound by the XML specification and never declared with xmlns, but was treated as undeclared, so canonicalization emitted a spurious xmlns:xml="" and sorted the attribute into the wrong group. Output now matches an independent implementation.
 [*] Signature verification could be misled by a decoy. The signature was located with a plain text search, so something resembling a signature inside a comment, CDATA section, processing instruction or DOCTYPE internal subset could capture it, or capture a reference by its Id.
 [*] Canonicalization emitted a line break for a comment before the root element even under a method that strips comments and produces no output for it, so signatures over such documents did not match what a conforming verifier computed.
 [*] Documents starting with a UTF-8 byte order mark failed to parse, so verification failed on signatures that were perfectly sound.
 [*] Signing failed on a document with a comment, processing instruction or DOCTYPE before the root element, and a DOCTYPE with an internal subset failed to parse. With a signature parent element configured, a prolog comment containing text resembling a closing tag could place the signature inside that comment.
 [*] Signatures referencing an element by its ID, and the SignedInfo element, are now canonicalized with the namespaces inherited from their ancestors, as the specification requires. Signatures made by earlier versions under an inclusive canonicalization profile are still accepted and reported as such, so they stay usable while telling you to sign again; the new TsgcSignatureVerifier.StrictCanonicalization property turns that acceptance off. The reference covering your document is always verified strictly.
 [*] EU Trusted Lists were being damaged by our own downloader, which moved these signed documents as text and re-encoded them on the way to the cache, changing bytes and breaking the signature. They are now carried as bytes end to end, and a document that is not valid UTF-8 is reported as an error instead of being guessed. A list cached by an earlier version may already be damaged, so refresh the cache once after updating.
 [*] Demos: a certificate provider could be released while an interface pointing at it was still alive, which could crash the demo. The Authenticode, ClickOnce, NuGet and VSIX demos leaked a provider on every signing operation, and EU_Employment reported its own containers as invalid by passing the whole signature file, envelope included, to the verifier.
 [*] PFX certificates: fixed an error when signing on 64-bit Windows with a certificate that uses a modern CNG private key. Signing could fail with "NCryptSignHash failed: NTSTATUS=$200000000" even though the certificate and the password were correct. The signature was in fact created correctly, the problem was the check on the result, so nothing signed before the error appeared was affected. 32-bit applications were never affected.
 [*] sgcsign CLI: signing over HTTPS could fail with "server unreachable: server closed the connection without sending a response (server-side error)" when the fault was entirely on the client. Every OpenSSL failure, including being unable to load the library at all, was reported as a server error, which sent users looking at a server that was working correctly. Client side TLS failures are now reported as TLS errors, naming the libraries that were tried and the bitness of the process, and exit with the new code 7.
 [*] sgcsign CLI: the client could only load the OpenSSL 1.0 API, so it required libeay32.dll and ssleay32.dll and could not use OpenSSL 1.1 or 3.x. The server had the same restriction. Both now select the API generation, and both default to detecting the newest one available.
 [*] sgcsign CLI: the TLS connection offered SSL 2.0 and SSL 3.0 alongside the TLS versions. Only TLS 1.0 through 1.3 are offered now, and --tls-version raises the minimum.
 [*] Documentation: the technical guide stated that the server accepted the OpenSSL 1.1 and 3.x library names. That was never true, the server always loaded the OpenSSL 1.0 API. The guide now documents the TLS provider settings, the CLI TLS options and the full list of CLI exit codes.
 [*] PAdES: signing never finished. It hung at 100% CPU on any PDF, because two loops that copy bytes out of the document never advanced their index and so kept reading the same byte. The first reads the document Catalog dictionary and runs on every signature, which is why no PDF could be signed. The second reads an object number and runs when the Catalog cannot be read from a classic trailer, as in PDFs that use a cross-reference stream, and on every visible signature to locate the page object; that one also grew a string on each pass, so it ended in an out of memory rather than only spinning. The .NET implementation was never affected, it uses counted loops in both places. Reported by a customer with a sample PDF, thank you.






## 2026.7.0: 2026 July

 [+] KSeF bulk client: a "save now, decrypt later" workflow. You can save a pack's encryption key and IV to a small JSON file, save the downloaded encrypted parts as one .zip.aes file, and later decrypt and unzip that saved file using the JSON key, all without a live order or bearer token.
 [+] KSeF bulk demo: new "Save Pack + Keys" button (writes the .zip.aes plus a .keys.json) and a "Decrypt Saved Pack..." button that picks the .aes, finds its matching .json automatically, then decrypts and extracts it.
 [+] Certificate decoder (X.509): now exposes the full set of fields you would see in an online certificate decoder, including key size, friendly public-key and signature algorithm names, the serial number in colon and decimal forms, certificate policies, subject and authority key identifiers, the issuer name sub-fields, MD5/SHA-1/SHA-256 thumbprints, and the SubjectPublicKeyInfo (SPKI) SHA-256 pin. A new helper turns common OIDs into readable names.
 [+] New CertificateInfo demo: loads a certificate from PEM, Base64, DER or a file and shows every field grouped like a certificate decoder, then runs an OCSP revocation check that finds the responder URL from the certificate itself.
 [+] Certificate issuer checking with real cryptographic verification: new methods confirm a certificate was actually signed by a candidate issuer (RSA and ECDSA) and match the issuer name and key identifiers. The CA-issuer and OCSP URLs are now available separately, and the CertificateInfo demo can verify the issuer and auto-load the issuing CA before the OCSP check.
 [+] Certificate names in LDAP form: new properties show the Subject and Issuer names in RFC 2253 / RFC 4514 (LDAP) style (CN first, comma-separated), alongside the existing X.500 order, so it is easy to compare a certificate name against tools and XML that use the LDAP string form.
 [+] PKCS#12 (.p12 / .pfx) support: the certificate class can now load a certificate straight from a password-protected .p12 or .pfx file, and save a certificate to a password-protected .p12. If the file contains several certificates, the main certificate is loaded and the remaining CA certificates are available separately. The PFX and PEM key providers can now also save the certificate together with its private key to a password-protected .p12, which means a PEM certificate and key can be converted into a .pfx.
 [+] XAdES B-LT and B-LTA signature levels: the signer can now embed the full validation material (all certificates plus the timestamp authority's chain) and revocation data (CRLs and OCSP responses), and B-LTA adds an archive timestamp for long-term validity. New properties for the OCSP client, extra certificates and CRL files on both signers; the EU qualified profile now produces genuine XAdES-B-LTA, and outputs validate as BASELINE-T/-LT/-LTA on the EU DSS validator. The XAdES demo gained B-LT and B-LTA variants.
 [+] TicketBAI per-province profiles for Araba, Bizkaia and Gipuzkoa, each with its tax authority's official signature policy (Gipuzkoa policy v1.2). The original combined profile keeps the Bizkaia values for backward compatibility. Bizkaia signatures were validated end to end against the official Batuz/LROE test environment (accepted as "Correcto", with a tampered signature correctly rejected). The TicketBAI demo gained a province selector.
 [+] Portugal SAF-T (Portaria 363/2010) invoice signing: a new signer produces the required RSA-SHA1 signature over the invoice fields, exposes the four printable characters carried on the invoice and in the QR code, and was verified against the official worked example. The SAF-T PT demo gained a signing panel.

 [*] ZIP extraction now does a proper raw inflate on XE2 and later, instead of wrapping the data in a fake zlib stream with a placeholder checksum that newer zlib rejected with "data error". This affects every ZIP extraction path (ASiC, KSeF bulk export); the older D7..DXE path is unchanged.
 [*] KSeF bulk client: HTTP errors now include the server's response text (shown as "HTTP <code> - <body>", trimmed), so a 400 or 403 shows the KSeF explanation instead of just the status code.
 [*] KSeF bulk client: the bearer token is no longer attached when downloading pre-signed part URLs. KSeF serves the parts from Azure storage authenticated by the query-string signature, so sending the Authorization header made Azure reject the download with 403. The token is now dropped whenever the part URL has a query string.
 [*] KSeF bulk client: responses are now read as UTF-8, so Polish characters in status messages display correctly instead of garbled text.
 [*] KSeF bulk demo: a not-yet-downloaded part now shows "Ready" once the export is complete, instead of the confusing "Pending".
 [*] KSeF bulk demo: on an HTTP error the log now shows the status line, all response headers and the body, so even body-less gateway rejections (401/403) show a reason and validation errors (400) show their message.
 [*] KSeF bulk demo: when an export finishes with no parts, the log now explains that no invoices matched the chosen date range, subject type or date type, instead of a later bare "No parts to download".
 [*] KSeF bulk demo: the date range now defaults to the current month on startup, which stays within the KSeF 3-month export limit, instead of a fixed past month.
 [*] VeriFactu profile: corrected the signature policy. It referenced the Facturae policy with a SHA-1-length digest labelled as SHA-256, which strict validators reject; it now uses the Spanish AGE policy with its official SHA-1 digest and inclusive canonicalization, per Orden HAC/1177/2024.
 [*] TicketBAI profile: fixed a malformed policy URL and a corrupted policy digest; it now carries the official Bizkaia v1.0 policy identifier and SHA-256 digest.
 [*] FatturaPA profile: removed the signature policy reference. Italy's SDI accepts plain CAdES-BES or XAdES-BES signatures with no policy, so the profile now emits pure XAdES-BES.
 [*] Fiskalizacija profile: updated to Fiskalizacija 2.0 (the eRacun channel, in force since January 2026): RSA-SHA256 with exclusive canonicalization. The old cash-register channel used RSA-SHA1 with the ZKI code and is a separate mechanism.
 [*] Signature profiles now have a single source of truth: one configuration holds every profile's values and both the signer and the server admin dashboard read from it, so they can no longer drift apart.
 [*] Enveloping XAdES signatures are now verifiable by outside validators. The embedded object's digest is now computed over the canonicalized element with an explicit transform declared (instead of over raw bytes), and the reference now carries the matching Id, so it no longer dangles.
 [*] The XAdES signature-timestamp imprint is now spec-correct at every level: the hash is taken over the canonicalized signature-value element (with the canonicalization method declared) instead of the raw Base64 text, so timestamps pass strict verification such as the EU DSS.

 [/] Signing at the B-LT or B-LTA level now raises a clear error when no timestamp authority is set, or no revocation source (OCSP client or CRL files) is available, instead of quietly producing a lower level. This affects the EU qualified profile and the B-LT employment profiles (DE/IT/AT/BE/PT); the EU_Employment demo and console generator ship wired with a TSA and the new test CA material.




## 2026.6.0: 2026 June

 [+] New sgcSign Server: self-hosted REST signing server (TsgcSignServer) that signs executables and documents remotely over a TLS HTTP API. Signs Authenticode PE files (exe/dll/sys/msi/cab/ocx, optional dual SHA-1 + SHA-256), PDF (PAdES), XML (XAdES, with country e-invoicing profiles), CAdES (detached PKCS#7), ClickOnce manifests, NuGet packages, VSIX extensions and PowerShell scripts, all with optional RFC 3161 timestamping, plus a signature verify endpoint.
 [+] sgcSign Server: pluggable key providers selected per request: Windows Certificate Store, PFX, PEM, PKCS#11 / HSM (YubiKey), AWS KMS, Azure Trusted Signing, Google Cloud KMS, HashiCorp Vault and Certum SimplySign; passwords, PINs and cloud secrets are read from environment variables instead of the config file.
 [+] sgcSign Server: browser admin console (dashboard, API keys, providers, users, projects, audit), API-key authentication with per-key rate limits and daily quotas, multi-tenant projects, optional sign-approval workflow, tamper-evident hash-chained audit log, Prometheus metrics, outbound webhooks and an OpenAPI 3.1 document with built-in Swagger UI.
 [+] sgcSign Server: runs as a Windows service or console application, configured by a single JSON file (sgcSignServer.conf.json) with a built-in firewall (IP allow/deny, brute-force and rate limiting), TLS with optional ACME / Let's Encrypt challenge serving, and SQLite storage. New command-line client "sgcsign" (sign, verify, keys, health) talks to the server with --server / --apikey and supports Authenticode pre-hash (--prehash), so CI agents upload a hash instead of the whole binary.
 [+] TsgcKSeFBulkClient: bulk-invoice-export pipeline (sgcSign_KSeF_Bulk), 4-step async-init
 [+] New demo KSeFBulk: standalone VCL, all design-time controls
 [+] TsgcPAdESSigner.VisibleSignature: on-page visible signature appearance (Form XObject renders signer name, reason, location and signing date), wires the widget /AP /N and the page /Annots; active when VisibleSignature.Enabled is True

 [*] TsgcKSeFCrypto.RSAOAEPEncryptWithCert: non-RSA cert early rejection w/ clear OID error
 [*] TsgcPAdESSigner: signed PDFs are now linked into the document AcroForm (Catalog /Fields + /SigFlags 3) so Adobe Acrobat and other viewers detect the signature. Previous versions wrote a cryptographically valid signature that no viewer displayed, because the incremental update never re-emitted the /Root catalog with an /AcroForm. The signer now parses the real /Root, merges or creates the AcroForm, wires the signature field, and builds a multi-subsection xref.




## 2026.5.0: 2026 May

 [+] TsgcAuthenticodeSigner: Microsoft Authenticode signer for Windows PE files (.exe, .dll, .sys) with SHA-1/256/384/512, RFC3161 timestamps and nested signatures.
 [+] TsgcAuthenticodeVerifier: Authenticode signature verification for Windows PE files.
 [+] TsgcCMSBuilder: shared CMS/PKCS#7 builder used by CAdES, PAdES and Authenticode signers.
 [+] eIDAS / EU compliance pack: new sgcSign_ASiC (ASiC-S/E containers per ETSI EN 319 162-1), sgcSign_TrustList (LOTL/EUTL fetch + cache + IsQualifiedAtTime, ~3600 services across 31 MS), sgcSign_KeyProvider_CSC (Cloud Signature Consortium v2 client for remote QTSPs); 9 country employment profiles spEmploymentDE/IT/ES/FR/PL/AT/BE/PT/NL pre-tuned per member-state labour law.
 [+] New demo EU_Employment showing the new features.
 [+] Hash-only Authenticode signing: new POST /api/v1/sign/authenticode/hash endpoint accepts a precomputed PE hash and returns the unattached PKCS#7 SignedData blob for local embedding by the client; sgcsign sign --prehash (Delphi CLI) and TsgcSignClient.SignAuthenticodeHashAsync (.NET SDK) round-trip a 32-byte hash instead of the full binary, dropping multi-megabyte uploads to a few KB on bandwidth-constrained CI agents.
 [+] TsgcClickOnceSigner: ClickOnce / VSTO manifest signer (.application / .exe.manifest) using enveloped W3C XML-DSig per Microsoft mage.exe spec.
 [+] TsgcNuGetSigner: NuGet author package signer (.nupkg) producing PKCS#7 SignedData with optional RFC3161 timestamp.
 [+] TsgcVSIXSigner: VSIX (Open Packaging Convention) digital signature signer with per-part XML-DSig references.
 [+] CI/CD integrations: GitHub Actions composite Action, Azure DevOps native task, Jenkins pipeline DSL, Windows Server Core Dockerfile + docker-compose, Helm chart.
 [+] sgcSign_QRCode unit: pure-Pascal QR Code generator per ISO/IEC 18004, byte mode, all four ECC levels, versions 1-40, GF(256) Reed-Solomon, full mask-penalty scoring, TBitmap renderer; published GenerateQRCode + RenderQRMatrix + GetAlignmentPositions. 
 [+] KSeF demo: Online vs Offline mode tabs.
 [+] TsgcPEMKeyProvider: ECDSA P-256/P-384/P-521 support via BCrypt CNG (BCryptImportKeyPair with ECCPRIVATEBLOB, raw r||s SignData output for XML-DSig); new SignDataPSS method (BCryptSignHash + BCRYPT_PAD_PSS, SHA-256, salt=32) for RSA-PSS signatures.
 [+] TsgcSignatureVerifier: ECDSA signature verification (ImportECDSAPublicKey from BCRYPT_ECCPUBLIC_BLOB + VerifyECDSASignature) for curves P-256/P-384/P-521 in both VerifySignatureValue (XAdES) and VerifyData code paths.
 [+] TsgcX509Certificate: KeyUsage extension parsed and exposed via KeyUsage property + HasKeyUsageDigitalSignature / HasKeyUsageNonRepudiation helpers; new PublicKeyParameters property exposes the raw AlgorithmIdentifier parameters TLV (named-curve OID for EC certs, used by the verifier to import EC public keys).
 [+] TsgcProfilePeppolBG: new Bulgarian Peppol BIS Billing 3.0 signature profile (XAdES B-T, SHA-256, exclusive C14N, timestamp on); spPeppolBG enum value, server admin profiles grid entry "Peppol BG / Bulgaria", Server REST string mapping peppolbg / peppol_bg, Delphi and C++Builder demos signing a Bulgarian UBL 2.1 Invoice (BGN, 20% VAT, BG VAT/EIK, BG IBAN, schemeID 9926 endpoint).
 [+] TsgcDocumentSigner: high-level facade now properly produces XAdES for AdES profiles. Internally delegates to TsgcXAdESSigner for the sfXAdES path; raises a clear error for sfPAdES/sfCAdES (use TsgcPAdESSigner / TsgcCAdESSigner). Added published Format: TsgcSignatureFormat property (default sfXAdES). Previous versions emitted plain XML-DSig regardless of profile, which national e-invoicing services rejected.
 [+] TsgcPFXKeyProvider: new published HashAlgorithm property (default haSHA256). TsgcXAdESSigner now pushes the active profile's hash into PFX providers, so FacturaeB2B-signed PFX-backed invoices are RSA-SHA1 as the profile requires; previous versions hardcoded SHA-256 in the PFX path and FACe rejected with INVALID_INVOICE-122 "los datos de la firma no son correctos".
 [+] WideString overloads on the public signing/verification API: TsgcXAdESSigner.SignXML/SignXMLDetached/SignXMLEnveloping, TsgcDocumentSigner.SignXML/SignXMLDetached/SignXMLEnveloping, TsgcSignatureVerifier.Verify. Lossless Unicode in/out on Delphi 7 (no ACP step); equivalent to the string overloads on Delphi 2009+. Recommended for callers passing non-ACP text such as Polish characters.


 [*] TsgcPEMKeyProvider hardened end-to-end: Unicode ReadFileContent fix, two-step PKCS#8 decode, AT_KEYEXCHANGE keyspec, GUID-suffixed CSP container, native encrypted PKCS#8 (PBES2/PBKDF2/AES-CBC) via BCrypt, LoadCertificateOnly + EC marker recognition.
 [*] TsgcXAdESSigner KSeF/ETSI conformance: V1 SigningCertificate wrapper, conditional SignaturePolicyIdentifier emission, decimal X509SerialNumber, SignedProperties built once (clock-race fix), explicit exc-c14n Transforms on SignedProperties Reference, new SignatureParentElement property; TsgcSignatureVerifier now resolves URI=#<Id> by element-Id lookup.
 [*] TsgcPFXKeyProvider supports modern P12s: PKCS12_PREFER_CNG_KSP + multi-cert iterate-and-probe + two-stage acquire (ONLY_NCRYPT then PREFER_NCRYPT), CNG signing via NCryptSignHash. Design-time component linkage gains Notification(opRemove) auto-clear across all 9 signer/verifier components. KSeF demo migrated to FA(3) and PEM provider.
 [*] TsgcX509Certificate ParseExtensions: the X.509v3 [3] EXPLICIT Extensions tag content was being double-wrapped before parsing, causing KeyUsage, ExtendedKeyUsage, AIA, CDP, SubjectAltName and BasicConstraints to be silently skipped on every certificate.
 [*] Build hygiene: W1000 (UTF8Decode deprecated) in sgcSign_ASiC fixed via {$IFDEF UNICODE} UTF8ToString fallback; H2077 (vTailLen unused) in sgcSign_XAdES; H2219 dead-code symbols BuildQualifyingProperties (sgcSign_XAdES) and ExtractAttribute (sgcSign_TrustList) removed.
 [*] TsgcSignatureVerifier: ExtractFullElement now handles XML self-closing tags (<ds:DigestMethod Algorithm=".../sha1"/> etc.). Previous versions returned an empty string, causing URIToHashAlgorithm to default to SHA-256; FacturaeB2B (SHA-1) verification then reported "Digest length mismatch for Reference 0".
 [*] TsgcSignatureVerifier: applies implicit Inclusive C14N to fragment / empty-URI references that omit an explicit C14N transform, per XML-DSig section 4.3.3.2. Fixes "Digest value mismatch" on the KeyInfo and body references in inclusive-C14N profiles (FacturaeB2B).




## 2026.4.0: 2026 April

 [+] TsgcDocumentSigner: high-level document signing component supporting XAdES, CAdES and PAdES formats.
 [+] TsgcXAdESSigner: XAdES XML Advanced Electronic Signature implementation.
 [+] TsgcCAdESSigner: CAdES CMS Advanced Electronic Signature implementation.
 [+] TsgcPAdESSigner: PAdES PDF Advanced Electronic Signature implementation.
 [+] TsgcSignatureVerifier: signature verification component.
 [+] TsgcXMLDSigEngine: XML Digital Signature engine.
 [+] TsgcC14NEngine: XML Canonicalization engine.
 [+] TsgcHashProvider: hash computation component.
 [+] TsgcTSAClient: Timestamp Authority client.
 [+] TsgcOCSPClient: OCSP certificate status verification client.
 [+] TsgcCRLCache: Certificate Revocation List cache.
 [+] TsgcX509Certificate: X.509 certificate handling.
 [+] TsgcASN1Parser: ASN.1 structure parser.
 [+] TsgcWindowsCertStoreProvider: Windows Certificate Store key provider.
 [+] TsgcPFXKeyProvider: PFX/PKCS#12 file key provider.
 [+] TsgcPEMKeyProvider: PEM file key provider.
 [+] TsgcPKCS11Provider: PKCS#11 hardware token key provider.
 [+] TsgcAWSKMSKeyProvider: AWS Key Management Service key provider.
 [+] TsgcAzureTrustedSigningProvider: Azure Trusted Signing key provider.
 [+] TsgcGCloudKMSKeyProvider: Google Cloud KMS key provider.
 [+] TsgcCertumSimplySignProvider: Certum SimplySign key provider.
 [+] TsgcHashiCorpVaultKeyProvider: HashiCorp Vault key provider.
 [+] TsgcProfileVeriFactu: Spanish VeriFactu e-invoicing profile.
 [+] TsgcProfileTicketBAI: Basque Country TicketBAI e-invoicing profile.
 [+] TsgcProfileFacturaeB2B: Spanish FacturaE B2B profile.
 [+] TsgcProfileEIDAS: eIDAS qualified electronic signature profile.
 [+] TsgcProfileFatturaPA: Italian FatturaPA e-invoicing profile.
 [+] TsgcProfileSAFTPT: Portuguese SAF-T e-invoicing profile.
 [+] TsgcProfileKSeF: Polish KSeF e-invoicing profile.
 [+] TsgcProfileFacturX: French Factur-X e-invoicing profile.
 [+] TsgcProfileEFactura: Romanian eFactura e-invoicing profile.
 [+] TsgcProfileNAVOnline: Hungarian NAV Online e-invoicing profile.
 [+] TsgcProfileFiskalizacija: Croatian Fiskalizacija e-invoicing profile.
 [+] TsgcProfilePeppolBE: Belgian Peppol e-invoicing profile.
 [+] TsgcProfileMyDATA: Greek myDATA e-invoicing profile.
