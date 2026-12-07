# Bundled Resources (HTML / JavaScript)

sgcWebSockets ships a set of browser-side assets (JavaScript, HTML, CSS) under `delphi\resources\`. These are compiled into the library as binary resources (`sgcResources.rc` / `sgcResources.RES`, and `sgcHTMLResources` for the sgcHTML components) and are served or embedded by the **server** components at runtime, so a browser client works without any external CDN.

You normally do not reference these files directly; the server components emit them. This page lists what is bundled so you know what the server side can deliver.

## WebSocket JavaScript client

- `sgcWebSockets.html` - browser WebSocket client
- `sgcWebSockets.js` - browser WebSocket client
- `sgcWebSockets.min.js` - browser WebSocket client
- `sgcWebSockets.module.js` - browser WebSocket client
- `sgcWebSockets.module.min.js` - browser WebSocket client
- `sgcWebSocketsEventSource.js` - Server-Sent Events client
- `sgcWebSocketsEventSource.min.js` - Server-Sent Events client

## sgcHTML / htmx UI

- `bootstrap.bundle.min.js` - Bootstrap UI assets
- `bootstrap.min.css` - Bootstrap UI assets
- `bootstrap.rtl.min.css` - Bootstrap UI assets
- `bootstrap-icons.min.css` - Bootstrap UI assets
- `chart.umd.min.js` - Chart.js charting
- `htmx.min.js` - htmx runtime
- `htmx-ext-head-support.min.js` - htmx runtime
- `htmx-ext-sse.min.js` - htmx runtime
- `htmx-ext-ws.min.js` - htmx runtime
- `sgcHTMLResources.bat` - compiled sgcHTML resources
- `sgcHTMLResources.rc` - compiled sgcHTML resources
- `sgcHTMLResources.RES` - compiled sgcHTML resources
- `sgcHTMLResources_BootstrapIcons.rc` - compiled sgcHTML resources
- `sgcHTMLResources_BootstrapIcons.RES` - compiled sgcHTML resources
- `sgcHTMLResources_CodeMirror.rc` - compiled sgcHTML resources
- `sgcHTMLResources_CodeMirror.RES` - compiled sgcHTML resources
- `sgcHTMLResources_Leaflet.rc` - compiled sgcHTML resources
- `sgcHTMLResources_Leaflet.RES` - compiled sgcHTML resources
- `sgcHTMLResources_MarkerCluster.rc` - compiled sgcHTML resources
- `sgcHTMLResources_MarkerCluster.RES` - compiled sgcHTML resources
- `sgcHTMLResources_PDFJS.rc` - compiled sgcHTML resources
- `sgcHTMLResources_PDFJS.RES` - compiled sgcHTML resources
- `sgcHTMLResources_Quill.rc` - compiled sgcHTML resources
- `sgcHTMLResources_Quill.RES` - compiled sgcHTML resources
- `sgcHTMLResources_Sortable.rc` - compiled sgcHTML resources
- `sgcHTMLResources_Sortable.RES` - compiled sgcHTML resources
- `sgcHTMX.min.js` - htmx runtime

## WebRTC

- `webrtc.esegece.com.html`
- `webrtc.esegece.com.js`
- `webrtc.esegece.com.min.js`

## Web Push

- `sgcWebPush.html` - Web Push client
- `sgcWebPush.js` - Web Push client
- `sgcWebPush.min.js` - Web Push client
- `sgcWebPushServiceWorker.js` - Web Push service worker
- `sgcWebPushServiceWorker.min.js` - Web Push service worker

## WebAuthn

- `sgcWebAuthn.html` - WebAuthn client
- `sgcWebAuthn.min.js` - WebAuthn client
- `sgcWebAuthn_ws.html` - WebAuthn client

## Protocol JavaScript clients

- `dataset.esegece.com.html`
- `dataset.esegece.com.js`
- `dataset.esegece.com.min.js`
- `esegece.com.html`
- `esegece.com.js`
- `esegece.com.min.js`
- `files.esegece.com.html`
- `files.esegece.com.js`
- `files.esegece.com.min.js`
- `presence.esegece.com.html`
- `presence.esegece.com.js`
- `presence.esegece.com.min.js`
- `wamp.esegece.com.html`
- `wamp.esegece.com.js`
- `wamp.esegece.com.min.js`

## OAuth2

- `sgcOAuth2_Authorization.html` - OAuth2 authorization page

## Build / packaging

- `sgcResources.bat` - resource build script
- `sgcResources.rc` - resource compiler script
- `sgcResources.RES` - compiled binary resources

## Other

- `codemirror.min.js`
- `idiomorph-ext.min.js`
- `jbig2_nowasm_fallback.js`
- `leaflet.css`
- `leaflet.js`
- `leaflet.markercluster.js`
- `MarkerCluster.css`
- `MarkerCluster.Default.css`
- `openjpeg_nowasm_fallback.js`
- `pdf.min.js`
- `pdf.worker.min.js`
- `quill.bubble.css`
- `quill.js`
- `quill.snow.css`
- `sgcLeafletIcons.js`
- `Sortable.min.js`

