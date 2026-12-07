# TsgcHTTP2ConnectionClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Overview

TsgcHTTP2ConnectionClient is a wrapper of client HTTP/2 connections, you can access to this object on Client Events.

#### Methods

- **Ping:** sends a ping to server to maintain connection alive.
- **Close:** sends a message to server with information about why is disconnecting.
- **Disconnect:** closes the connection without sending any informational message to then server.
- HTTP/2 Methods:

**GET:** The GET method requests a representation of the specified resource. Requests using GET should only retrieve data.

**HEAD:** The HEAD method asks for a response identical to that of a GET request, but without the response body.

**POST:** The POST method is used to submit an entity to the specified resource, often causing a change in state or side effects on the server.

**PUT:** The PUT method replaces all current representations of the target resource with the request payload.

**DELETE:** The HEAD method asks for a response identical to that of a GET request, but without the response body.

**CONNECT:** The CONNECT method establishes a tunnel to the server identified by the target resource.

**OPTIONS:** The OPTIONS method is used to describe the communication options for the target resource.

**TRACE:** The TRACE method performs a message loop-back test along the path to the target resource.

**PATCH:** The PATCH method is used to apply partial modifications to a resource.

## Properties

| Property | Type |
| --- | --- |
| `string Host { get; }` | `string` |
| `bool NoInsecureRedirect { get; set; }` | `bool` |
| `int Port { get; }` | `int` |
| `TsgcHTTP2Response Response { get; }` | [TsgcHTTP2Response](TsgcHTTP2Response.md) |
| `bool StripAuthOnCrossHostRedirect { get; set; }` | `bool` |
| `bool TLS { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void CancelStream(int aStreamIdentifier, Th2ErrorCodes aError)` | `void` |
| `void Close(Th2ErrorCodes aCode, string aDescription)` | `void` |
| `void Disconnect()` | `void` |
| `void Ping()` | `void` |

