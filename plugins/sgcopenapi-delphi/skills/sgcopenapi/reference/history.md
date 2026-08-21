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




