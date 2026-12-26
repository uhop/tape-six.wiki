<!-- markdownlint-disable-next-line first-line-heading -->

To run browser-based tests, a web server is needed. `tape6-server` is a command-line utility, which
is a generic web server for static files, it provides an API required to run tests, and it bundles
the web application to run tests. It is pluggable: fixture plugins can be mounted under URL prefixes
to serve test endpoints (streaming, SSE, stateful resources), and the server core can be embedded in
tests via [`createTestServer()`](#embedding).

# Usage

Assuming that the tests are properly configured (see [Set-up tests](./Set-up-tests)), it can be
invoked without arguments:

```bash
npx tape6-server
```

It serves static files from the current directory as the root. If you navigate to
`http://localhost:3000` (using the default settings) in your browser, you should see the tests run.

# Configuring `tape6-server`

The utility can be invoked like that:

```bash
tape6-server [options...]
```

The options can be one or more of the following:

- `--plugin path` &mdash; register a plugin module (can be repeated). The path is resolved against
  the server root. See [Plugins](#plugins) below.
- `--h2` &mdash; serve HTTPS with HTTP/2 + HTTP/1.1 negotiated via ALPN. See
  [HTTP/2 mode](#http2-mode) below.
- `--no-remote-plugins` &mdash; disable `PUT`/`DELETE` on the `/--plugins` endpoint.
- `--trace` &mdash; enable a simple trace logging of HTTP requests and responses.
- `--self` &mdash; prints its path to `stdout` and quits. It is used for scripting to avoid some
  problems with particular runtime environments.
- `--help`, `-h` &mdash; shows the help message and exits.
- `--version`, `-v` &mdash; shows the version and exits.

## Environment variables

The following environment variables are supported:

- `HOST` &mdash; the host to listen on. The default is `localhost`.
- `PORT` &mdash; the port to listen on. The default is `3000`.
- `SERVER_ROOT` &mdash; the root folder to serve. The default is the current directory.
- `WEBAPP_PATH` &mdash; the path to the web application. The default is the web application supplied
  with `tape-six`.
- `TAPE6_PROTOCOL` &mdash; the protocol to serve: `h1` (the default) or `h2`.
- `TAPE6_CERT`, `TAPE6_KEY` &mdash; paths to a TLS certificate and its private key for the HTTP/2
  mode.

## Configuration file

The `tape6.server` section of `package.json` (or `tape6.json`) provides the same knobs:

```json
{
  "tape6": {
    "server": {
      "plugins": [
        "tests/fixtures/my-plugin.js",
        {"module": "tests/fixtures/other.js", "options": {}}
      ],
      "protocol": "h1",
      "remotePlugins": true
    }
  }
}
```

# Routing

Requests are routed in three stages:

1. Reserved control endpoints &mdash; `/--tests`, `/--patterns`, `/--importmap`, and `/--plugins`
   &mdash; always first, non-overridable.
2. Plugins, longest claimed prefix first (registration order breaks ties; a plugin without a prefix
   is offered every request). The first response wins; returning `undefined` passes the request on.
3. Static files (`GET`/`HEAD` only; plugins see all verbs), exactly as before: favicon, the web
   application redirect, files, and the `.html` fallback.

# Plugins

A plugin serves test fixtures over a real wire: chunked streaming with controlled timing,
server-sent events, stateful ETag resources, upload sinks &mdash; anything an in-process mock cannot
cover. A plugin module default-exports an async **factory**; the factory returns a handler record:

```js
export default async function fixtures(api, options) {
  // api: {rootFolder, config, base, protocol, log, trace}
  return {
    name: 'fixtures', // registry key; defaults to the module/function name
    prefix: '/--fixtures/', // claimed namespace; convention: /--<name>/
    fetch(request, api) {
      // WHATWG Request → Response | (async) iterable | undefined
      return Response.json({ok: true});
    },
    close() {} // optional teardown: runs on deregistration and server shutdown
  };
}
```

Handlers speak WHATWG `Request`/`Response`:

- Request bodies are exposed as web streams (`duplex: 'half'`).
- `Response` stream bodies are written chunk-by-chunk without buffering.
- A client disconnect aborts `request.signal`, so long-lived loops (e.g., SSE) terminate.

For trivial data servers, `fetch` may return an (async) iterable instead of a `Response`, and a
module may default-export a bare (async) generator function. Chunks are mapped as follows:
`Uint8Array` passes through, strings are UTF-8 encoded, any other value is serialized as a JSONL
line. The content type is inferred from the first chunk (objects &rarr; `application/x-ndjson`,
otherwise `text/plain`). A complete fixture:

```js
export default async function* numbers({url}) {
  const n = Number(new URL(url).searchParams.get('n')) || 10;
  for (let i = 0; i < n; ++i) yield {n: i}; // streamed as JSONL
}
```

An escape hatch for exotics: a record may provide `raw(req, res, api)` on raw Node objects instead
of `fetch`. Returning exactly `false` passes the request on; any other result means the request was
handled.

A tiny reference plugin ships with `tape-six`: registering
`node_modules/tape-six/src/test-server/plugins/echo.js` mounts `/--echo`, which reflects the request
method, query, headers, and body as JSON.

## Recording requests

A test in a page can't read the answer to a beacon, to a form that loads another frame, or to a
request that a worker makes. To check such a request, let the server remember it. Save this plugin
in your project, for example as `tests/fixtures/recorder.js`, and add that path to
`tape6.server.plugins`:

```js
const scopes = new Map();

export default {
  name: 'recorder',
  prefix: '/--record/',
  async fetch(request) {
    const {pathname, search} = new URL(request.url);
    const [scope, ...path] = pathname.slice('/--record/'.length).split('/');
    if (!path.length) return Response.json(scopes.get(scope) ?? []);
    const entry = {
      method: request.method,
      url: '/' + path.join('/') + search,
      headers: Object.fromEntries(request.headers),
      body: await request.text()
    };
    if (scopes.has(scope)) scopes.get(scope).push(entry);
    else scopes.set(scope, [entry]);
    if (scopes.size > 1000) scopes.delete(scopes.keys().next().value);
    return new Response(null, {status: 204});
  }
};
```

The plugin records each request sent under `/--record/<name>/` and answers with the status 204. A
`GET` of `/--record/<name>` returns the list as JSON. Give each test a name of its own, so that
tests that run at the same time don't mix their requests:

```js
import test from 'tape-six';

test('the page says goodbye with a beacon', {timeout: 5000}, async t => {
  const log = '/--record/' + Math.random().toString(36).slice(2);

  navigator.sendBeacon(log + '/goodbye', 'bye');

  let requests = [];
  while (!requests.length) {
    const response = await fetch(log, {signal: t.signal});
    requests = await response.json();
  }
  t.equal(requests.length, 1);
  t.equal(requests[0].method, 'POST');
  t.equal(requests[0].url, '/goodbye');
  t.equal(requests[0].body, 'bye');
});
```

The loop waits for the request. If the request never comes, the test runs past its `timeout`,
`t.signal` aborts the read, and the loop ends.

- The recorder sees only what is sent under `/--record/`, so let the code under test take the
  address as a parameter or a setting.
- When the test can read the answer, use the `echo` plugin instead.
- Register a service worker from an `.html` test file. A `.js` test file runs in a frame with no
  address of its own, and Playwright's WebKit refuses to register a service worker there.

## Dynamic registration

The `/--plugins` endpoint manages the registry at runtime:

- `GET /--plugins` &mdash; list mounted plugins as `{name, prefix, source}`.
- `PUT /--plugins` with `{"module": "path", "options": {}, "name": "..."}` &mdash; import and mount
  a module. The path is resolved against the server root and must stay inside it. Re-`PUT` with the
  same name replaces the plugin (the old instance's `close()` runs first), and the module is
  re-imported &mdash; pleasant for watch-mode iteration.
- `DELETE /--plugins/<name>` &mdash; deregister. New requests stop routing to the plugin
  immediately; in-flight streams finish unless its `close()` ends them.

Browser tests can mount server-side fixtures before running: a same-origin
`fetch('/--plugins', {method: 'PUT', ...})` from the page. Use `--no-remote-plugins` to disable
mutations (the `GET` listing stays available).

## State isolation

Parallel test files may share one server. Stateful fixtures should key their state by an explicit
`scope` (a query parameter or an `X-Scope` header) minted per test, and sweep scopes by TTL. This
keeps ETag/SSE-resume fixtures safe under parallel workers.

# Embedding

For hermetic integration tests on CLI runtimes, embed the server core instead of spawning the
utility &mdash; with `port: 0` (the default) every test file gets its own server on an OS-assigned
port, collision-free by construction:

```js
import {createTestServer, withTestServer} from 'tape-six/test-server.js';

const server = await createTestServer({plugins: [myPlugin]});
// server: {base, host, port, protocol, server, register, deregister, plugins, close}
await server.close();

// or scoped:
await withTestServer({plugins: [myPlugin]}, async (base, server) => {
  const res = await fetch(base + '/--fixtures/data');
  // the server closes when this handler settles
});
```

Inline plugins &mdash; factories, handler records, bare handlers, and (async) generator functions
&mdash; are accepted in the `plugins` array and via `server.register()`. The full option and plugin
types are declared in `test-server.d.ts`.

# HTTP/2 mode {#http2-mode}

`--h2` (or `TAPE6_PROTOCOL=h2`, or `"protocol": "h2"` in the config) switches the server to HTTPS
with HTTP/2 and HTTP/1.1 negotiated via ALPN on one port. Plugins are unaffected: the same handlers
run under either protocol.

HTTP/1.1 stays the default: `h2` in browsers requires TLS, and self-signed certificates tax manual
debugging (security interstitials) and service workers (they refuse to register on cert-error
origins). Use `h2` when a test needs it &mdash; notably browser `fetch()` request body streaming
(`duplex: 'half'`), which Chromium supports over h2/h3 only &mdash; or to lift the
~6-connections-per-origin HTTP/1.1 cap for parallel SSE fixtures.

Certificates are resolved in order:

1. `TAPE6_CERT`/`TAPE6_KEY` (or the `cert`/`key` config keys) &mdash; use
   [mkcert](https://github.com/FiloSottile/mkcert) for locally-trusted certificates;
2. otherwise a self-signed certificate is auto-generated with `openssl` and cached under
   `node_modules/.cache/tape6/`, reused until expiry;
3. otherwise the server fails to start with a message naming both options.

The HTTP/2 server mode requires Node (`node:http2` support is uneven elsewhere); the server is a
separate process, so this does not restrict which runtime executes the tests.

# Implementation details

All tests are executed in a separate newly created IFRAME.

The web application supports the following query parameters:

- `flags` &mdash; the flags to pass to the test harness. See
  [TAPE6_FLAGS](./Utility-‐-tape6#tape6_flags) for details.
- `par` &mdash; the parameters to pass to the test harness. See
  [TAPE6_PAR](./Utility-‐-tape6#tape6_par) for details. Defaults to `1`.
- `q` &mdash; an entry of the [list of files](./Set-up-tests#lists-of-files) to run, such as a file,
  a pattern, or a [named group](./Set-up-tests#named-groups) _(since 1.19.0)_. It can be specified
  multiple times. If not specified, the configured tests will run.

The web application is served when accessing the root via a redirect.

`tape6-server` is written using a portable subset of Node API and can be run by Node, Deno, and Bun
in the default HTTP/1.1 mode (the HTTP/2 mode is Node-only). The embeddable core runs on all three
CLI runtimes. See [Environment - Browsers](./Environment-‐-Browsers) for details.
