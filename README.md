<p align="center">
  <img src="https://raw.githubusercontent.com/Coding-Hands/Peafowl/main/assets/brand/peafowl.svg" width="88" alt="Peafowl logo">
</p>

<h1 align="center">Peafowl sample workspace</h1>

<p align="center">
  A ready-to-run tour of <a href="https://github.com/Coding-Hands/Peafowl">Peafowl</a>, the local-first API client that keeps your collections in Git.
</p>

Clone this repository in Peafowl and every request works straight away
against free public APIs. You don't need an account, a server or any setup.
Each request's **Docs** tab explains what it shows.

## Open it in Peafowl

1. [Install Peafowl](https://github.com/Coding-Hands/Peafowl#install) and
   [Git](https://git-scm.com/).
2. On the start screen, choose **Clone repository** and paste:

   ```text
   https://github.com/Coding-Hands/sample-workspace.git
   ```

3. Select the **Public** environment in the top bar.
4. **Trust the workspace** so its scripts and tests can run. Use the banner
   in the Scripts tab or the response area. Cloned workspaces aren't
   trusted automatically, because scripts can read your secrets.
5. Open **Getting started → List posts** and press `Ctrl+Enter`
   (`Cmd+Enter` on macOS).

You can also clone it with Git and use **Open workspace**:

```sh
git clone https://github.com/Coding-Hands/sample-workspace.git
```

## Enter the secrets

The *Public* environment has three **secret** variables. Their names are
committed, but their values aren't. Each person enters them once, and they're
kept in the operating system's credential store. Open the environment
editor and set:

| Variable | Value | Used by |
| --- | --- | --- |
| `httpbinPassword` | anything you like | Authentication → Basic auth |
| `apiToken` | anything you like | Authentication → Inherited bearer token, API key |
| `oauthClientSecret` | `secret` | Authentication → OAuth 2.0 (public Duende demo client) |

Requests that use a secret you haven't set aren't sent. Peafowl tells you
which variable is missing.

## What's inside

| Collection | Shows | API |
| --- | --- | --- |
| **Getting started** | GET/POST/PUT/DELETE, query params, collection, folder and request variables, inherited headers, saved examples, pre-request and post-response scripts, tests | [JSONPlaceholder](https://jsonplaceholder.typicode.com) |
| **Authentication** | Inherited Bearer auth, Basic, API key in the query string, *No auth*, OAuth 2.0 client credentials with automatic tokens | [httpbin](https://httpbin.org), [Duende demo](https://demo.duendesoftware.com) |
| **Bodies and responses** | URL-encoded, multipart, XML and text bodies; XML, HTML and binary responses, cookies, redirects, timeouts, error statuses | [httpbin](https://httpbin.org) |
| **Protocols** | GraphQL with variables, WebSocket, live server-sent events | [Countries API](https://countries.trevorblades.com), [echo.websocket.org](https://echo.websocket.org), [Wikimedia EventStreams](https://stream.wikimedia.org) |
| **Collection runner** | **Run…** with a CSV data file (`data/posts.csv`), per-row variables, JUnit export | [JSONPlaceholder](https://jsonplaceholder.typicode.com) |
| **Swagger Petstore** | A collection imported from OpenAPI, and checking it against the live spec | [Swagger Petstore](https://petstore3.swagger.io) |

Things to try:

- **Run a collection.** Right-click **Collection runner** → **Run…**, and
  choose `data/posts.csv` as the data file to send one request per row.
- **Override a value just for you.** Give `userId` a local value in the
  environment editor. It's saved in `environments/Public.local.json`, which
  is gitignored.
- **Generate code.** Copy any request as cURL, `fetch` or Python.
- **Check the spec.** Right-click **Swagger Petstore** → **Check OpenAPI spec
  for changes…**.

## Try the Git features

The workspace is a normal Git repository, so you can practise the Source
control tab without affecting anyone:

- Edit a request, save it (`Ctrl+S`) and look at the diff. Each request is
  its own small JSON file, so diffs stay readable.
- Switch to the **`try-a-change`** branch to see a teammate's change: an
  edited request and a new one.
- Commit locally as much as you like. You can't push to this repository, but
  you can fork it and push to your fork.

## On disk

```text
sample-workspace/
├── api-client.json          # workspace manifest
├── collections/             # one folder per collection, one file per request
├── environments/Public.json # shared variables; secrets are named, not stored
├── data/posts.csv           # data file for the collection runner
└── openapi/openapi.json     # copy of the imported Petstore spec
```

The format is documented in
[Workspace format](https://github.com/Coding-Hands/Peafowl/blob/main/docs/workspace-format.md).
You can edit these files by hand, and **Reload** (`Ctrl+R`) picks up the
changes.

## About the public APIs

These are free demo services run by other people, not by Peafowl. If one is
down or rate-limits you, the other collections still work. Write requests
to JSONPlaceholder and Petstore are fake or shared with everyone, so don't
send anything private.

Found a problem with the sample? [Open an issue](https://github.com/Coding-Hands/sample-workspace/issues).
Problems with the app itself go to the
[Peafowl issue tracker](https://github.com/Coding-Hands/Peafowl/issues).

## License

[MIT](LICENSE)
