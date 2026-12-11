# @capgo/capacitor-live-reload

Live reload your Capacitor app from a remote Vite dev server over a WebSocket, so changes show up on a real device as you save.

<a href="https://capgo.app/?ref=plugin_live_reload"><img src="https://capgo.app/readme-banner.svg?repo=Cap-go/capacitor-live-reload" alt="Capgo - Build Capacitor apps with AI, ship updates instantly" /></a>

<div align="center">
  <p><b>Capgo</b>: push fixes to your Capacitor users in minutes, build signed iOS and Android apps without a Mac, and roll back in one click.</p>
  <h2><a href="https://capgo.app/register/?ref=plugin_live_reload">➡️ Get started for free</a></h2>
  <p>14-day unlimited free trial. No credit card required</p>
</div>

> 🤖 **Building with an AI coding agent?** Install [Capgo skills](https://capgo.app/skills/?ref=plugin_live_reload) so Claude Code, Codex, Cursor, Copilot, or Gemini CLI know how to install and use `@capgo/capacitor-live-reload` in your Capacitor app: `npx skills add Cap-go/capgo-skills`. Then ask your agent: *"Add @capgo/capacitor-live-reload to my Capacitor app and wire it up."* [Agent setup guides](https://capgo.app/agents/?ref=plugin_live_reload) · [Hosted MCP](https://capgo.app/docs/ai/mcp/?ref=plugin_live_reload)

<p align="center">
  <img src="https://raw.githubusercontent.com/Cap-go/capacitor-live-reload/main/assets/github-social-preview.png" alt="@capgo/capacitor-live-reload for Capacitor apps" width="300" />
</p>

## Built and maintained with AI

We build, improve and fix our plugins with heavy use of AI, so issues usually get fixed in under a day and pull requests get feedback the same day. A human still reviews, tests and merges 50+ pull requests daily.

- Most plugin issues get a fix pull request the same day, often within a couple of hours, and are usually resolved in one to two days.
- Every pull request goes through our AI review system, usually within minutes.
- Our AI pre-checks tests, code review, conventions and security, then a human reviews, tests and merges.
- A human, Martin, reviews, tests and merges 50+ pull requests every day.
- In the last 90 days, 95% of plugin issues were resolved.

[Learn more about how we build with AI](https://capgo.app/docs/plugins/ai-engineering/)

## Key features

- **Server config**: `configureServer()` stores the dev server URL, WebSocket path and headers.
- **Connection**: `connect()`, `disconnect()` and `getStatus()`, with auto reconnect on native.
- **Reloads**: `reload()` refreshes the WebView and `reloadFile()` updates a single file when the runtime supports it.
- **Events**: `reloadEvent` and `statusChange` listeners.
- **Platforms**: iOS, Android and Web. Work in progress. Your dev server must send reload events over the dedicated WebSocket endpoint. On web, `configureServer()` only uses the server URL and the socket does not reconnect.

WIP: Live reload your Capacitor app from a remote Vite (or compatible) dev server.

> **Note**
> Configure your Vite dev server to disable the built-in HMR client and forward reload events (e.g. JSON payloads `{ "type": "full-reload" }` or `{ "type": "file-update", "path": "..." }`) over a dedicated WebSocket endpoint such as `/capgo-livereload`.

## Documentation

The most complete doc is available here: https://capgo.app/docs/plugins/live-reload/

## Compatibility

| Plugin version | Capacitor compatibility | Maintained |
| -------------- | ----------------------- | ---------- |
| v9.\*.\* | v9.\*.\* | ✅ |
| v8.\*.\* | v8.\*.\* | On demand |
| v7.\*.\*       | v7.\*.\*                | On demand   |
| v6.\*.\*       | v6.\*.\*                | ❌          |
| v5.\*.\*       | v5.\*.\*                | ❌          |

> **Note:** The major version of this plugin follows the major version of Capacitor. Use the version that matches your Capacitor installation (e.g., plugin v9 for Capacitor 9). Only the latest major version is actively maintained.

## Migrating from v8 to v9

v9 of `@capgo/capacitor-live-reload` targets Capacitor 9. Update Capacitor and this plugin together, then sync the native projects:

```bash
npm install @capacitor/core@^9.0.0 @capacitor/cli@^9.0.0 @capacitor/ios@^9.0.0 @capacitor/android@^9.0.0 @capgo/capacitor-live-reload@^9.0.0
npx cap sync
```

Capacitor 9 needs Node.js 24+, iOS 16+ (Xcode 27) and Android minSdk 26 / compileSdk 37. Follow the official [Capacitor 9 update guide](https://capacitorjs.com/docs/updating/9-0) for the app side changes.

No plugin API was removed: the JavaScript API of v9 is the same as v8.

## Install

You can use our AI-Assisted Setup to install the plugin. Add the Capgo skills to your AI tool using the following command:

```bash
npx skills add https://github.com/cap-go/capacitor-skills --skill capacitor-plugins
```

Then use the following prompt:

```text
Use the `capacitor-plugins` skill from `cap-go/capacitor-skills` to install the `@capgo/capacitor-live-reload` plugin in my project.
```

If you prefer Manual Setup, install the plugin by running the following commands and follow the platform-specific instructions below:

```bash
npm install @capgo/capacitor-live-reload
npx cap sync
```

```ts
import { LiveReload } from '@capgo/capacitor-live-reload';

await LiveReload.configureServer({
  url: 'http://localhost:5173',
  websocketPath: '/capgo-livereload',
});

await LiveReload.connect();

LiveReload.addListener('reloadEvent', (event) => {
  console.log('Live reload event', event);
});
```

<!-- capgo-related-plugins:start -->
## Related Capgo Plugins

### Need more features? Full-suite Capgo plugins

This plugin is a focused, lightweight package. If you need a broader native feature set in one plugin:

- [`@capgo/capacitor-updater`](https://github.com/Cap-go/capacitor-updater) ([docs](https://capgo.app/docs/)) — Need more than Reloading WebView bundles and files remotely on device? `@capgo/capacitor-updater` includes this plus Production OTA distribution, persistent cached bundles, delta updates, channels, rollback safety, and encryption.

<!-- capgo-related-plugins:end -->

## API

<docgen-index>

* [`configureServer(...)`](#configureserver)
* [`connect()`](#connect)
* [`disconnect()`](#disconnect)
* [`getStatus()`](#getstatus)
* [`reload()`](#reload)
* [`reloadFile(...)`](#reloadfile)
* [`addListener('reloadEvent', ...)`](#addlistenerreloadevent-)
* [`addListener('statusChange', ...)`](#addlistenerstatuschange-)
* [`removeAllListeners()`](#removealllisteners)
* [`getPluginVersion()`](#getpluginversion)
* [Interfaces](#interfaces)
* [Type Aliases](#type-aliases)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

### configureServer(...)

```typescript
configureServer(options: ConfigureServerOptions) => Promise<LiveReloadStatus>
```

Store remote dev server settings used for subsequent connections.

| Param         | Type                                                                      |
| ------------- | ------------------------------------------------------------------------- |
| **`options`** | <code><a href="#configureserveroptions">ConfigureServerOptions</a></code> |

**Returns:** <code>Promise&lt;<a href="#livereloadstatus">LiveReloadStatus</a>&gt;</code>

--------------------


### connect()

```typescript
connect() => Promise<LiveReloadStatus>
```

Establish a WebSocket connection if one is not already active.

**Returns:** <code>Promise&lt;<a href="#livereloadstatus">LiveReloadStatus</a>&gt;</code>

--------------------


### disconnect()

```typescript
disconnect() => Promise<LiveReloadStatus>
```

Close the current WebSocket connection and disable auto reconnect.

**Returns:** <code>Promise&lt;<a href="#livereloadstatus">LiveReloadStatus</a>&gt;</code>

--------------------


### getStatus()

```typescript
getStatus() => Promise<LiveReloadStatus>
```

Returns the current connection status.

**Returns:** <code>Promise&lt;<a href="#livereloadstatus">LiveReloadStatus</a>&gt;</code>

--------------------


### reload()

```typescript
reload() => Promise<void>
```

Trigger a full reload of the Capacitor WebView.

--------------------


### reloadFile(...)

```typescript
reloadFile(options: FileUpdatePayload) => Promise<void>
```

Reload a single file/module if the runtime supports it (falls back to full reload).

| Param         | Type                                                            |
| ------------- | --------------------------------------------------------------- |
| **`options`** | <code><a href="#fileupdatepayload">FileUpdatePayload</a></code> |

--------------------


### addListener('reloadEvent', ...)

```typescript
addListener(eventName: 'reloadEvent', listenerFunc: LiveReloadEventCallback) => Promise<PluginListenerHandle>
```

Listen to incoming reload events emitted by the server.

| Param              | Type                                                                        |
| ------------------ | --------------------------------------------------------------------------- |
| **`eventName`**    | <code>'reloadEvent'</code>                                                  |
| **`listenerFunc`** | <code><a href="#livereloadeventcallback">LiveReloadEventCallback</a></code> |

**Returns:** <code>Promise&lt;<a href="#pluginlistenerhandle">PluginListenerHandle</a>&gt;</code>

--------------------


### addListener('statusChange', ...)

```typescript
addListener(eventName: 'statusChange', listenerFunc: LiveReloadStatusCallback) => Promise<PluginListenerHandle>
```

Listen to socket status changes (connected/disconnected).

| Param              | Type                                                                          |
| ------------------ | ----------------------------------------------------------------------------- |
| **`eventName`**    | <code>'statusChange'</code>                                                   |
| **`listenerFunc`** | <code><a href="#livereloadstatuscallback">LiveReloadStatusCallback</a></code> |

**Returns:** <code>Promise&lt;<a href="#pluginlistenerhandle">PluginListenerHandle</a>&gt;</code>

--------------------


### removeAllListeners()

```typescript
removeAllListeners() => Promise<void>
```

Remove all registered listeners.

--------------------


### getPluginVersion()

```typescript
getPluginVersion() => Promise<{ version: string; }>
```

Get the native Capacitor plugin version

**Returns:** <code>Promise&lt;{ version: string; }&gt;</code>

--------------------


### Interfaces


#### LiveReloadStatus

| Prop            | Type                 |
| --------------- | -------------------- |
| **`connected`** | <code>boolean</code> |
| **`url`**       | <code>string</code>  |


#### ConfigureServerOptions

| Prop                    | Type                                                            | Description                                                                                                                              |
| ----------------------- | --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **`url`**               | <code>string</code>                                             | Base URL for the dev server (e.g. https://dev.local:5173). When a connection is established the Capacitor WebView navigates to this URL. |
| **`websocketPath`**     | <code>string</code>                                             | Optional WebSocket path override when different from /ws.                                                                                |
| **`headers`**           | <code><a href="#record">Record</a>&lt;string, string&gt;</code> | Extra headers sent when creating the WebSocket connection.                                                                               |
| **`autoReconnect`**     | <code>boolean</code>                                            | Automatically reconnect when the socket closes unexpectedly. Default: true.                                                              |
| **`reconnectInterval`** | <code>number</code>                                             | Delay (ms) between reconnection attempts. Default: 2000.                                                                                 |


#### FileUpdatePayload

| Prop       | Type                |
| ---------- | ------------------- |
| **`path`** | <code>string</code> |
| **`hash`** | <code>string</code> |


#### PluginListenerHandle

| Prop         | Type                                      |
| ------------ | ----------------------------------------- |
| **`remove`** | <code>() =&gt; Promise&lt;void&gt;</code> |


#### LiveReloadEventPayload

| Prop          | Type                                                                    | Description                                                   |
| ------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------- |
| **`type`**    | <code><a href="#livereloadmessagetype">LiveReloadMessageType</a></code> |                                                               |
| **`file`**    | <code><a href="#fileupdatepayload">FileUpdatePayload</a></code>         | Populated when type === 'file-update'.                        |
| **`message`** | <code>string</code>                                                     | Optional human-readable message for errors or status changes. |


### Type Aliases


#### Record

Construct a type with a set of properties K of type T

<code>{ [P in K]: T; }</code>


#### LiveReloadEventCallback

<code>(event: <a href="#livereloadeventpayload">LiveReloadEventPayload</a>): void</code>


#### LiveReloadMessageType

<code>'full-reload' | 'file-update' | 'error' | 'connected' | 'disconnected'</code>


#### LiveReloadStatusCallback

<code>(status: <a href="#livereloadstatus">LiveReloadStatus</a>): void</code>

</docgen-api>
