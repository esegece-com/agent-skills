# Version history

Changes per sgcOpenAPI release, newest first. Source: history.txt.

*******************************************************

 sgcOpenAPI

*******************************************************

 [*] : Bug
 [+] : New
 [-] : Deleted
 [/] : Breaking changes

Versions
--------

## 2026.11.0: 2026 November

 [+] : The OpenAPI Parser wizard is built with sgcUI components instead of DevExpress.

 [*] : Packages: fixed the Delphi 7 to Delphi XE packages, where the APIs package did not link (zlib objects not found), the Delphi 7 Azure package, and the Win64 Microsoft package for Delphi XE3 to 10.1 Berlin.





## 2026.10.0: 2026 October

 [+] : The OpenAPI Parser wizard now searches the description as well when you filter the list of parsed methods, not only the name and the endpoint. Typing deprecated lists just the operations the document marks as deprecated, and the None button then unticks all of them at once, because the buttons only act on the rows the filter is showing.
 [+] : TsgcOpenAPI_Client: new property UserAgent to set the User-Agent header sent with every request, set it to an empty string to omit the header.
 [+] : Code-First: new sgcOperationId attribute to give a method its own operationId, so two controllers can each have a method with the same name, for example ListTasks in the /api/v1 and in the /api/v2 controller. New GenerateSpec overload that builds one specification from several controller classes, when they use different class routes every path carries its own route.
 [+] : Code-First: TDateTime, TDate and TTime are now published as a string with format date-time, date and time, TBytes as a string with format byte (base64), an enum as a named schema that lists its values and a dynamic array as an array with its items. The server reads and writes the JSON in those same formats.
 [+] : Code-First: new TsgcOpenAPICodeFirstNaming class to choose the names published in the specification and used in the JSON, so a Delphi class TPublicKeyCertificate can be published as PublicKeyCertificate, a property PublicKeyId as publicKeyId and an enum value pkuKsefTokenEncryption as KsefTokenEncryption. Assign the same instance to the Naming property of the scanner and of the dispatcher (none by default, the Delphi names are used).
 [+] : Code-First: new GenerateSpec overload that takes the dispatcher and builds the specification from every controller registered with RegisterController, in the order they were registered, so the list of controllers lives in one place. The new GetControllerClasses method of the dispatcher returns those classes.
 [+] : Code-First: a method can now document several responses with one sgcResponse attribute each, including error responses that publish their own class as the body, for example [sgcResponse(400, 'Bad request', TErrorResponse)]. New sgcExample attribute to add an example value to a property, or an example body to a response of a method.
 [+] : Code-First: a method can now answer with an error response and its own body by raising EsgcOpenAPIResponseException with the status code and the object to send, for example raise EsgcOpenAPIResponseException.Create(429, oTooManyRequests). The object is sent as JSON like a return value and freed by the exception. A method that already answered through the request context, with RespondJSON or RespondError, is no longer overwritten by its return value, which is freed instead.
 [+] : Code-First: sgcResponse can now declare that the body is an array of the class, for example [sgcResponse(200, 'OK', TPublicKeyCertificate, True)], and the media type of the response, for example [sgcResponse(429, 'Too Many Requests', TTooManyRequestsResponse, 'application/problem+json')]. The media type is used in the specification and is also sent as the Content-Type header when the server answers with that status code.

 [*] : Fixed Bug OpenAPI Parser: a request body declared as an array of objects generated a method that took a single object, so only one item could ever be sent. It now generates an array class and the method takes the whole list. Regenerate the unit to pick it up, the signature of those methods changes.
 [*] : Fixed Bug Code-First: two controllers with different class routes could not serve the same method route, for example GET /tasks under /api/v1 and under /api/v2, because the check for duplicated endpoints ignored the class route.
 [*] : Fixed Bug Code-First: the JSON of a request or response body only carried the published properties although the specification also listed the public ones, a date was sent as a number, a dynamic array was left out and a method returning an enum answered its number instead of its name. A TBytes property was published as an array with no items, which is not a valid specification.
 [*] : Fixed Bug Code-First: a method with a custom success code, for example [sgcResponse(201, 'Created')], lost the schema of its return type in the generated specification although the server still sent the body.
 [*] : Fixed Bug OpenAPI Server: the JSON responses were sent with the content type application/json without a charset, so the server wrote the body in ISO-8859-1 and every character outside Latin-1, for example the Polish letters of "Zazolc gesla jazn", arrived as "?". The JSON responses, the specification and the Swagger UI page are now sent as UTF-8 with charset=utf-8 in the Content-Type header.





## 2026.9.0: 2026 September

 [+] : The OpenAPI Parser now reads a specification that is not valid UTF-8. A JSON document must be UTF-8 according to RFC 8259, so the file is read as Windows-1252 and a warning is recorded instead of the parse failing. A UTF-16 file with a byte order mark is also read correctly.
 [+] : The OpenAPI Parser now records warnings instead of failing silently. A missing openapi or info member, a member with the wrong JSON type, an operation that could not be generated, an unresolved path item reference and a JSON Schema keyword that is parsed but not yet honoured are all reported through the new Warnings property.
 [+] : The OpenAPI Parser now understands which version of the specification it is reading, so a 3.0 document and a 3.1 document are no longer treated as the same thing. exclusiveMinimum and exclusiveMaximum are read as booleans in 3.0 and as numbers in 3.1, which is what each version requires.
 [+] : Improved OpenAPI Parser: added support for the OpenAPI 3.1 webhooks, jsonSchemaDialect and components.pathItems members, the license identifier, the mutualTLS security scheme, a type declared as an array such as ["string","null"], and a schema declared as a boolean. The remaining JSON Schema 2020-12 keywords are read and reported as not yet honoured rather than being dropped without trace.
 [+] : Improved OpenAPI Parser: added support for the OpenAPI 3.2 query operation and the additionalOperations map, so a path that declares them now generates the matching methods. They travel as a POST with an X-HTTP-Method-Override header.
 [+] : Improved OpenAPI Parser: an inline object schema now generates its own class instead of degrading to a string, and items is now read as a complete schema, so an array of inline objects, an array of enums and a nested array all generate the right type.
 [+] : Improved OpenAPI Parser: the generated client now supports cookie parameters, and the full OpenAPI parameter serialization rules, matrix, label, simple, form, spaceDelimited, pipeDelimited and deepObject, with explode and allowReserved.
 [+] : New OpenAPI command line switch -r (or -remote) to allow converting a YAML or Swagger 2.0 document through the public converter at converter.swagger.io. It is off by default, see the breaking changes below.
 [+] : The OpenAPI command line now sets an exit code, 0 on success and 1 to 7 for the different failures, so a build script can tell whether it worked. Error messages are now always written to the standard error output; the -l switch is only for progress logging.

 [*] : Fixed Bug OpenAPI Parser: the generated unit did not compile when a schema property was named after a Delphi reserved word such as property, class, string or function, when two properties differed only in case such as Name and name, or when a reference used a JSON Pointer escape such as #/components/schemas/Foo~1Bar. The wire name is preserved with a JSONName attribute when a property has to be renamed.
 [*] : Fixed Bug OpenAPI Parser: parameters declared once at the path level, which is the style the specification recommends and the style most public specifications use, were parsed and then dropped. The generated method took no arguments and the request was sent with the literal placeholder still in the URL, for example /pets/{petId}.
 [*] : Fixed Bug OpenAPI Parser: a specification containing any character outside ASCII was rejected with a UTF-8 error when the file had a byte order mark, and characters such as Chinese or Japanese were silently replaced by question marks.
 [*] : Fixed Bug OpenAPI Parser: converting a Swagger 2.0 document turned every number into a string, so a numeric default produced a generated unit that did not compile, and the converted document was not valid OpenAPI 3.0. A Swagger 2.0 discriminator, which is a string, aborted the whole parse with an invalid typecast.
 [*] : Fixed Bug OpenAPI Parser: a member with an unexpected JSON type, for example "properties": [] or "servers": ["https://api"], aborted the parse with an invalid typecast instead of being skipped.
 [*] : Fixed Bug OpenAPI Parser: a schema of type integer with no default was given a default of 0, and a single valued enum was treated as a const, which removed the parameter from the generated method altogether.
 [*] : Fixed Bug OpenAPI Parser: the default response and the ranged responses 2XX, 4XX and 5XX were silently dropped, so an API that declares its errors only with default generated a client with no typed error at all. When several successful responses are declared the lowest one is now used, and application/json is preferred when several media types are declared.
 [*] : Fixed Bug OpenAPI Parser: allOf kept only the last of several base schemas and discarded the members of the others, oneOf merged every branch into one class and produced duplicate fields, anyOf was not handled at all and resolved to a string, and a schema declaring both properties and additionalProperties lost all its properties.
 [*] : Fixed Bug OpenAPI Parser: the generated enum tables contained the sanitized identifier instead of the value the server expects, so for example allow-all was written as allowall and json-file as jsonfile. The declaration order of the specification is now kept, integer enums also get a table, and an extra Unknown member is generated so a value added later by the server does not silently become the first member.
 [*] : Fixed Bug OpenAPI Parser: an external reference with a JSON Pointer fragment such as ./common.yaml#/components/schemas/Error could not be resolved, two files referencing each other crashed the parser, a relative reference inside a sub document was resolved against the root document instead of its own, two external files with the same name silently overwrote each other and could replace a schema of the main document, and a chain of references was only followed one step.
 [*] : Fixed Bug OpenAPI Parser: bundling a specification overwrote the input file with no backup and no message, and deleted every typographic apostrophe from the whole document.
 [*] : Fixed Bug OpenAPI Parser: an external reference could read any file on the machine, for example ../../../credentials.json, and the contents were copied into the generated unit. External references are now confined to the directory of the main document, with a new option to allow more when it is really needed.
 [*] : Fixed Bug OpenAPI Parser: a specification stored in a path containing a space, for example C:\My Specs\, could not resolve its external references.
 [*] : Fixed Bug OpenAPI command line: the documented -output switch wrote the generated unit to a file called "utput" in the current directory, and because every message was suppressed the run looked successful. The -x switch also matched other switches beginning with x, such as -xml.
 [*] : Fixed Bug OpenAPI command line: nothing at all happened when the tool ran with no console attached, for example from a scheduled task or a build agent, and an existing output redirection was discarded.
 [*] : Fixed Bug OpenAPI command line: -h printed a licence error instead of the usage text on a machine that was not activated, an invalid value for -m or -a was accepted silently, and an unknown switch was ignored.
 [*] : Fixed Bug OpenAPI Parser: the generated unit was named after the input file instead of the output file, so generating MyClient.pas from petstore.json produced a unit called petstore that did not compile.
 [*] : Fixed Bug OpenAPI Parser: info.contact and info.license were never read because of a test that could never be true.
 [*] : Fixed Bug OpenAPI Parser: a server URL with several variables substituted the wrong value, and could raise a list index error.
 [*] : Fixed Bug OpenAPI Parser: reading the same document twice duplicated every path, tag, server and schema.
 [*] : Fixed Bug OpenAPI Parser: a specification extension such as x-tagGroups placed among the paths or the responses was read as if it were a path or a response.
 [*] : Fixed Bug OpenAPI Parser: enum, required and tags were parsed with a comma separated text helper, so a value containing a JSON escape or a comma was split or corrupted.
 [*] : Fixed Bug OpenAPI Parser: a security requirement listing several schemes kept only the first one, so the requirement that all of them are satisfied was lost.
 [*] : Fixed Bug OpenAPI Parser: a response whose schema referenced a top level array component generated a call that did not compile.
 [*] : Fixed Bug OpenAPI Parser: the generated file is now written with an explicit encoding, and a character that cannot be represented is reported instead of being silently replaced by a question mark.

 [/] : OpenAPI Client: the generated clients now verify the certificate of the server they connect to. They did not before, which means they accepted any certificate, including one presented by a man in the middle. To connect to a self signed or test endpoint set TLSOptions.VerifyCertificate to False. Note the certificates are trusted through the OpenSSL default paths, so a machine with no certificate store configured needs TLSOptions.RootCertFile.
 [/] : OpenAPI Client: the request body is now encoded as UTF-8 by default, as required by RFC 8259, and a class now serializes an empty string as "field": "". Set JSONIgnoreEmptyStrings to True for the previous output. Null values are controlled separately with JSONIgnoreNullValues.
 [/] : OpenAPI Client: a response no longer frees a ResponseStream supplied by the caller. Set OwnsResponseStream to True for the previous behaviour. Freeing the client from inside its own OnResponse, OnError or OnCancel handler now raises a clear error instead of hanging.
 [/] : OpenAPI command line: a switch value must now be written as -name value or -name:value. The appended form without a separator, such as -x"GET /pets", is no longer accepted.
 [/] : OpenAPI Parser: a parameter declared as an array is now generated as an array instead of a string, so the signature of the generated method changes for those operations.



## 2026.8.0: 2026 August

 [+] : Updated the zlib library from 1.2.12 to 1.3.1, which corrects CVE-2022-37434, a heap over-read in inflate that was present in 1.2.12.
 [+] : The Code-First OpenAPI server can now invoke your annotated methods directly. Create a TsgcOpenAPICodeFirstDispatcher, register your service instance with RegisterController and assign it to the new Dispatcher property of the OpenAPI server. Each operation is routed to the method that produced it, the parameters are bound from the path, the query string, the headers or the body following the sgcFromPath, sgcFromQuery, sgcFromHeader and sgcFromBody attributes, and a function result is serialized to JSON and sent with the status code declared in sgcResponse. A method that also takes a TsgcOpenAPIServerContext parameter receives the request context and writes the response itself, so it can answer 201, 204 or 404 as needed. Operations without a controller method still reach the OnRequest event as before.
 [+] : The OpenAPI Parser can now leave endpoints out of the generated code, which is useful with large specifications where only a few endpoints are needed. In the wizard, untick the methods you do not want on the list of parsed methods. From the command line, use -x (or -exclude) with a comma separated list of "VERB endpoint" entries, for example -x "GET /pets,DELETE /pets/{petId}", or pass the name of a file with one entry per line. The same list can be set with the exclude key of the configuration file loaded with -c, and the command line replaces the list read from the file.
 [+] : The OpenAPI Parser can now generate only the classes that the selected endpoints use. Leaving endpoints out did not make the generated file much smaller, because a class was created for every schema of the specification even when no selected endpoint used it. On a specification with 310 endpoints and 1096 schemas, keeping only the 5 authentication endpoints produced a file of 2 MB, and now produces one of 36 KB. In the wizard, tick "Remove Unused Classes" on the parser options page. From the command line, use -p (or -prune), which can also be set with the prune key of the configuration file loaded with -c. The command line option also removes the classes that no endpoint of the specification uses, even when all the endpoints are generated.

 [*] : Fixed Bug Code-First: the route declared at class level was applied twice, once as the server url and again on every path, so a service routed /api/v1 with a method routed /tasks was published at /api/v1/api/v1/tasks. The paths of the generated specification are now relative to the server url, so the service is published at /api/v1/tasks. Clients that were calling the duplicated path must be updated.
 [*] : Fixed Bug the OpenAPI server answered a request with the first route whose shape fitted it, so a literal path could be handled by a templated route registered before it, for example /tasks/stats answered by /tasks/{taskId}. A literal segment now wins over a parameter segment at the same position.
 [*] : Fixed Bug Code-First: two methods routed to the same verb and path were accepted silently, which produced a specification with the same method repeated inside one path and left one of the two methods unreachable. The specification generator and RegisterController now both raise an error naming the verb, the path and the two methods involved. The same path served with different verbs, for example GET and POST on /tasks, remains valid and keeps working.
 [*] : Fixed Bug Code-First: enum parameters only accepted their ordinal value, so a request that sent the member name, which is what the generated specification advertises, silently bound the first member. Enum parameters now bind by name first, ignoring case, and fall back to the ordinal. A value outside the range of the enum no longer produces an invalid value, it binds the lowest member of the enum instead.
 [*] : Fixed Bug unit sgcHTTPServer_OpenAPI was not deployed in the setup.
 [*] : Fixed Bug OpenAPI Parser: when an operation declared error responses but its successful response had no content, for example a DELETE that answers 204 and 404, the generated method created the response object but did not pass it to the request. The client raised an exception instead of returning the error, and the caller was left with an unassigned response. The generated code now passes the response object, so the error is returned and is available in the ErrorNNN property, for example Error404.
 [*] : Fixed Bug OpenAPI Client: a response that returned an array leaked one object per item, because the array class never released the objects it read. Those objects are now freed when the response is destroyed, and reading twice into the same array no longer leaks either. Fixed too an access violation raised when the payload of an array response was not a JSON array.
 [*] : Fixed Bug OpenSSL: when a TLS connection failed, the real OpenSSL error was discarded and the exception showed a misleading text, for example "error:00000006:lib(0):func(0):EVP lib". Now the exception shows the error reported by OpenSSL.
 [*] : Fixed Bug OpenSSL: when the certificate file contained the certificate and the private key together, an error was left pending inside OpenSSL and could affect later calls. Real errors while reading the certificate chain were ignored too. Both cases are now handled properly.
 [*] : Fixed Bug OpenSSL: the SSL options (disable old TLS versions, disable compression, disable renegotiation and server cipher preference) were ignored when using OpenSSL 1.1 or later. Now they are applied.
 [*] : Fixed Bug OpenSSL: enabling the legacy provider did nothing when legacy.dll could not be found. The failure was silent and showed up later as a confusing certificate error. Now it reports which provider could not be loaded and where it was searched.
 [*] : Fixed Bug OpenSSL: improved the error when a PKCS#12 certificate (.p12 or .pfx) cannot be read because it uses an old algorithm such as RC2 40-bit. OpenSSL 3 moved those algorithms to the legacy provider, and the message now explains how to enable it.
 [*] : Fixed Bug OpenSSL: the error reported when a PKCS#12 private key fails to load named the certificate function instead of the private key function.
 [*] : Fixed Bug OpenAPI Server: when EnforceSecurity was enabled and the matching validation event was not assigned, the security scheme passed instead of failing, so any request that merely carried an api key or an Authorization header reached the operation. A Basic header whose contents could not be decoded, or which had no user and no password, was accepted too, and a scope declared in the specification was not checked when no JWTSecret was configured. The schemes now fail closed. If you enabled EnforceSecurity without assigning OnValidateAPIKey, OnValidateBasic or OnValidateBearer, those requests now answer 401, so assign the event for the schemes your specification declares, or configure JWTSecret.
 [*] : Fixed Bug OpenSSL: a TLS connection could write past the end of its read buffer when the other side sent several encrypted records together in the same packet, which could crash the application or corrupt memory next to the buffer. The buffer was told it had more free space than it really had.
 [*] : Fixed Bug HTTP Client: the limit on the number of response headers was never applied, so a server could send an endless stream of headers until the client ran out of memory. Setting MaxHeaderLines to 0, which is documented as no limit, had the opposite effect and discarded every response header, including Content-Length and Location.
 [*] : Fixed Bug HTTP Client: an NTLM authentication reply shorter than expected was read past its end, so the challenge used to answer it could be taken from unrelated memory and the client could crash. The reply is now checked before it is used, including its signature and its message type.
 [*] : Fixed Bug SOCKS Proxy: a UDP reply bigger than the buffer of the caller was copied past the end of that buffer, and a reply that was truncated or declared an unknown address type was read past its end. Replies are now validated and the copy is limited to the size of the buffer.
 [*] : Fixed Bug TLS Options: copying the TLS options from one component to another lost most of them. Only the IO handler, the ALPN protocols and the OpenSSL options were copied, so the certificate files, the password, the root certificate, the TLS version, the verify depth, the SChannel options and VerifyCertificate were left at their empty values, and a component set up this way did not verify the certificate of the server it connected to.
 [*] : Fixed Bug SOCKS Proxy: several problems when the address is a host name instead of an IP address. The reply from the proxy was read one byte short, so the first byte of the answer reached the application as if it were data, and the port was taken from the wrong position. In the reply to a UDP request, an IPv6 address had two of its bytes read as the port. A host name longer than 248 characters also wrote past the end of the buffer used to build the request.
 [*] : Fixed Bug HTTP Client: NTLM authentication now reports clearly that it cannot run, instead of sending an empty answer that no server can accept. The routines that calculate the NTLM response are not available unless SGC_NATIVE_CRYPTO is enabled in the project, and until now the client sent an empty response and the server answered 401 again, which looked like a wrong user name or password. On Windows nothing changes, NTLM is handled by the operating system through SSPI.
 [*] : Fixed Bug OpenAPI Parser: the Import column on the list of parsed methods could not be ticked, so every endpoint of the specification was always generated. The column is editable now, and only the methods left ticked are written to the generated unit. The list also shows the endpoint of each method and adds a box to filter it by method name or endpoint, buttons to select all, select none or invert the selection, and a counter of how many methods are selected. The selection is kept when moving back and forward through the wizard, and it is cleared when a different specification is loaded.




## 2026.7.0: 2026 July

 [+] : New OpenAPI Server can now check incoming requests against your API specification (the JSON body plus path and query parameters). Turn it on with the Validation option; a request that doesn't match gets an HTTP 400 and raises an OnValidationError event.
 [+] : New OpenAPI Server can now enforce the security schemes declared in your spec (API Key, HTTP Basic, Bearer/JWT and OAuth2). Turn it on with the EnforceSecurity option; new events (OnValidateAPIKey, OnValidateBasic, OnValidateBearer) let you approve each credential.
 [+] : New OpenAPI Server can serve the Swagger UI from local files instead of the internet, for offline setups (SwaggerUIAssetsPath option).
 [+] : New OpenAPI Server Mock mode returns the example responses from your specification, so you can stand up a stand-in API before the real one is built (Mock option).
 [+] : New OpenAPI Client can now make requests asynchronously and cancel them, with new async request and cancel methods and OnResponse, OnError and OnCancel events.
 [+] : New OpenAPI Parser now accepts older Swagger / OpenAPI 2.0 documents and converts them to OpenAPI 3.0 automatically.
 [+] : New OpenAPI Parser can generate server code from your specification (contract-first). Use the -server command line option (or the GenerateServer property) to create a ready-to-fill service skeleton.
 [+] : New OpenAPI CLI -config option to load all settings from a single JSON configuration file.






## 2026.6.0: 2026 June

 [+] : New OpenAPI Server: TsgcHTTPServer_OpenAPI is a new self-contained component that hosts an OpenAPI 3.0 server with an embedded HTTP server (Indy-based).
 [+] : New Demos: 30.Server/01.CodeFirst and 30.Server/02.SpecFirst updated to use the new standalone TsgcHTTPServer_OpenAPI component.





## 2026.5.0: 2026 May

 [*] : Minor bugs and fixes.




## 2026.4.0: 2026 April

 [+] : Improved OpenAPI Parser: added support for cookie parameter location per OpenAPI 3.0 spec.
 [+] : Improved OpenAPI Parser: added support for number response type.
 [+] : Improved OpenAPI Parser: root-level security requirements are now parsed.
 [+] : Improved OpenAPI Parser: root-level tags are now parsed with name, description, and externalDocs.
 [+] : Improved OpenAPI Parser: root-level externalDocs is now parsed.
 [+] : Improved OpenAPI Parser: Info object now supports the summary field (OpenAPI 3.1.0).

 [*] : Fixed Bug OpenAPI Parser: Callbacks in Operation object were reading from wrong JSON key ('responses' instead of 'callbacks').
 [*] : Fixed Bug OpenAPI Parser: Operation servers were parsed as singular object instead of array per OpenAPI 3.0 spec.
 [*] : Fixed Bug OpenAPI Parser: Double free of schema Items in TsgcOpenAPI_Object_Schema destructor could cause access violations.
 [*] : Fixed Bug OpenAPI Parser: OAuth2 Flow properties (authorizationUrl, tokenUrl, refreshUrl, scopes) were not parsed from JSON.
 [*] : Fixed Bug OpenAPI Parser: OAuth2 Flow Scopes parsing failed when scope values were strings (tried to cast as JSON objects).
 [*] : Fixed Bug OpenAPI Parser: Response and Component headers were not properly parsed from JSON object maps.
 [*] : Fixed Bug OpenAPI Parser: Encoding headers in Media Type were read as wrong JSON type (array instead of object).
 [*] : Fixed Bug OpenAPI Parser: Link requestBody field crashed when value was a JSON object instead of string expression.
 [*] : Fixed Bug OpenAPI Parser: Link parameters were incorrectly read as JSON array instead of object map.




## 2026.3.0: 2026 March

 [*] : Minor bugs and fixes.



## 2026.2.0: 2026 February

 [+] : Improved OpenAPI Parser: now allows to convert openAPI files to pascal using the command line.
 [+] : Improved OpenAPI Parser: now the executable is compiled for Win32 and Win64. There is a new folder "bin64" for the 64bits version.
 [+] : New OpenAPI library: sgcOpenAPI.dll allows to call the openAPI parser from a dll. 
 [+] : New OpenAPI API: when creating the pascal interface file, now you can modify the content of it using a custom sgcOpenAPI_API.dll
 [+] : New Demo for OpenAPI API: in the folder "Demos\sgcOpenAPI_api" there is a delphi demo of the sgcOpenAPI API.

 [*] : Fixed some minor setup bugs.



## 2026.1.0: 2026 January

 [*] : Fixed Bug OpenAPI: added some missing units.
 [*] : Minor bugs and fixes.




## 2025.10.0: 2025 November

 [+] : Improved Setup: now the uninstaller is digitally signed.




## 2025.9.0: 2025 October

 [+] : Updated sgcIndy to the latest version.

 [*] : Fixed Bug sgcIndy: the cipherlist is now set before loading the certificates to allow to set for example the security level. (Thanks to Preben for the fix)
 [*] : Fixed Bug OpenAPI Parser: optional Boolean parameters can't send a False parameter in the querystring, now the boolean has been replaced by TsgcOpenAPIBoolean.

 [/] : OpenAPI: Optional Boolean Parameters have been replace by the enum TsgcOpenAPIBoolean = (oapiBoolNull, oapiBoolFalse, oapiBoolTrue).




## 2025.8.0: 2025 September

 [+] : Added Support for Rad Studio 13 Florence.
 [+] : Amazon SDK updated files with the latest parser.
 [+] : Google SDK updated files with the latest parser.
 [+] : Azure SDK updated files with the latest parser.
 [+] : Microsoft SDK updated files with the latest parser.




## 2025.7.0: 2025 August

 [*] : Fixed Bug sgcVer.inc: rearrange some compiler directives to avoid incompatiblities between editions.
 [*] : Fixed some minor bugs.




## 2025.6.0: 2025 June

 [+] : Improved OpenAPI Parser: added support for OneOf elements.

 [*] : Fixed Bug sgcIndy: function RSA_set0_key, only is required for openssl 1.1+.
 [*] : Fixed Bug sgcIndy: decoding UTC DataTime.
 [*] : Fixed Bug sgcIndy: if EVP_PKEY_base_id function is not available use the EVP_PKEY_is_a function instead.
 [*] : Fixed Bug JWT: some internal openssl objects were not properly destroyed after signing or validating.
 [*] : Fixed Bug JWT: error evaluating if the algorithms TIdHashSHA384 or TIdHashSHA512 were available.
 [*] : Fixed Bug TsgcHTTP1Client: when calling an Async method, the default request was not assigned internally.



## 2025.5.0: 2025 May

 [*] : Minor bugs and fixes.



## 2025.4.0: 2025 April

 [*] : Fixed bug in OAuth2 Client: When changing the local server port, the old port was not removed from the bindings list.




## 2025.3.0: 2025 March

 [+] : Added Support for Rad Studio 12.3
 [+] : Improved HTTPClient, when using SChannel there is a new event "OnSChannelVerifyPeer" to validate manually the certificate. 
 [+] : Improved OpenAPI Google Demos, when using service account to authenticate if the subject and scope are not defined, a default value is set.

 [*] : Fixed Bug sgcIdSSLOpenSSLHeaders, the method X509_STORE_CTX_free was not properly defined.
 [*] : Fixed Bug sgcIdSSLOpenSSLHeader, the method ECDH_compute_key was not properly defined.





## 2025.2.0: 2025 February

 [+] : Improved Setup, now if detects the IDE is running aborts the installation until it's closed.



## 2025.1.0: 2025 January

 [+] : Improved OpenAPI Parser, added support for multipart/form-data requests.
 [+] : Improved OpenAPI Client, added the following events: OnSSLVerifyPeer, OnSSLGetHandler and OnSSLAfterCreateHandler.

 [*] : Fixed Bug OpenAPI Parser when the content of the body is "application/x-www-form-urlencoded" it was sending as json by default.
 [*] : Fixed Bug OpenAPI Parser when generating the content as "application/x-www-form-urlencoded" for Dynamic Arrays.
 [*] : Fixed Bug OpenAPI Parser reading class properties where the name contains characters like "[]".



## 2024.10.0: 2024 November

 [*] : Fixed Bug OpenAPI Parser when the result is a number.
 [*] : Fixed Bug OpenAPI Client encoding the body as utf-8.
 [*] : Fixed Bug sgcIndy setting the minimum accepted tls protocol.






## 2024.9.0: 2024 October

 [+] : Improved OpenAPI Parser, the parser options are included in the output file as comments.
 [+] : Improved OpenAPI Parser, if the openapi file is splitted in multiple schemas the parser can resolve those external schemas and bundle into a single specification file.
 [+] : Improved OpenAPI Parser setup, now supports offline installation.
 [+] : Improved OpenAPI Client, new event OnBeforeRequest which allows to customize the HTTP Request sent.  
 [+] : Improved OpenAPI Client, new property ProxyOptions to configure HTTP Requests through proxies.

 [*] : Fixed Bug OpenAPI Parser, when the parameter contained an external reference, the parameter was not found when encoding the url.
 [*] : Fixed Bug sgcIndy when getting the Certificate Signature and openSSL was greater than 1.1.1. 
 [*] : Fixed Bug sgcIndy when using openSSL API 3.0.0 (libraries < 3.2) and trying to load the private key with a password.




## 2024.8.0: 2024 September

 [+] : Improved OpenAPI Parser handling classes with multiple inheritance.

 [*] : Fixed Bug OpenAPI Client when a parameter in the path contained "/" character. 
 [*] : Fixed Bug OpenAPI Amazon S3 when uploading files using PutObject method. Added new method PutObjectAsStream to pass a stream as a parameter instead of a string.
 [*] : Fixed Bug OpenAPI Parser when the function returned a boolean, the internal function was defined as returning a string. 
 [*] : Fixed Bug OpenAPI Parser when the function didn't return any value.
 [*] : Fixed Bug OpenAPI Parser when implementing an Array Class of strings, there was an error in the DoRead method.
 [*] : Fixed Bug OpenAPI Parser in some cases the Array Class was not implemented properly.





## 2024.7.0: 2024 August

 [+] : Improved OpenAPI Parser, when using the Endpoint to take the method name, now adds the type of the method request (UsingGET, UsingPOST...) at the end of the name.
 [+] : Improved OpenAPI Client, added the property Count to the TsgcOpenAPIArray Class.

 [*] : Fixed Bug OpenAPI Parser handling Boolean and Integer responses.
 [*] : Fixed Bug sgcIndy in the method X509_get_version when using openSSL 1.1.1 or 3.0.0.
 [*] : Fixed Bug sgcIndy "Error getting SSL method." 



## 2024.6.0: 2024 June

 [+] : Improved OpenAPI Parser, the method name now can be taken from the Endpoint.
 [+] : Improved OpenAPI Parser, now can handle multiple responses when the successful response is not a class.
 [+] : Improved OpenAPI Parser handling Object Arrays.

 [*] : Fixed Bug OpenAPI Client when using OAuth2 client component after calling a OpenAPI request.
 [*] : Fixed Bug OpenAPI Parser, error converting yaml file to json.
 [*] : Fixed Bug OpenAPI Microsoft, the OAuth2 url was not built properly in some cases. 
 [*] : Fixed Bug OpenAPI Amazon, when passing a TStream instead of a String as a body, there was an error calculating the signature.





## 2024.5.0: 2024 May

 [+] : Improved OpenAPI Client, 2 new events: OnUpload and OnDownload. These events allow to know the progress state of the current Upload or Download.




