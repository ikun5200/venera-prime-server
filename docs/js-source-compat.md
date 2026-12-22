# JS Source Compatibility

The original runs comic sources in QuickJS through `flutter_qjs`. Sources use
`assets/init.js` (reused verbatim) and a global `sendMessage` bridge injected by
the host. This server implements the same bridge inside a Rust sidecar
(`rust/js_host`, `rquickjs`), one QuickJS runtime per call.

## Execution model

1. The backend stores each user's source script in `sources.script`.
2. A call sends `{op,script,method,args,context}` to the sidecar over stdin.
3. The sidecar sets `globalThis.appVersion` from `context.appVersion`
   (currently `2.6.3`), evaluates `assets/init.js`, then the user script,
   instantiates the `class ... extends ComicSource`, registers it under its key,
   resolves the method path (e.g. `search.load`) and invokes it with the JSON
   args. `APP.version` therefore matches the version reported by the API, which
   sources use in `isAppVersionAfter()`.
4. `sendMessage` returns values synchronously for sync methods and
   already-resolved Promises for async methods (`http`, `delay`, `UI`,
   clipboard, `compute`). The sidecar drains the QuickJS job queue until the
   returned Promise settles. The sidecar runs requests on separate threads, but
   the Dart client writes request lines through a single future chain because
   `IOSink.flush()` binds the process stdin sink; this keeps concurrent
   aggregated searches safe.
5. Timeout: 30 s interrupt handler. Memory: 256 MiB runtime limit. A failed
   call returns a structured error and never crashes the API.

## Host bridge methods

Legend: ✅ implemented and verified · ◐ implemented with a documented
difference · ✗ not implemented.

| Method | Status | Notes |
|---|---|---|
| `log` | ✅ | Collects `{level,title,content}` into the response; backend writes structured logs. |
| `load_data` | ✅ | Reads the per-source `data_json` object supplied in the context. |
| `save_data` | ✅ | Mutates the object; returned to the backend and persisted. `data_key == "setting"` is rejected, matching the original. |
| `delete_data` | ✅ | |
| `http` | ✅ | Method/URL/headers/data/bytes; default web UA; per-user cookie jar; follows redirects; returns `{status,headers,body,error}`. Object/array `data` is JSON-encoded (matching Dio); byte buffers stay raw. A Cloudflare/Dart-UA fallback retries challenged requests. `http_client: dart:io` is ignored (same transport). |
| `html` (all 21 sub-functions) | ✅ | `parse`, `querySelector(All)`, `getElementById`, `getText`, `getAttributes`, `dom_querySelector(All)`, `getChildren`, `getNodes`, `getInnerHTML`, `getParent`, `getClassNames`, `getId`, `getLocalName`, `getPreviousSibling`, `getNextSibling`, `node_text`, `node_type`, `node_toElement`, `dispose`. 8-document eviction. |
| `convert` utf8/gbk/base64/md5/sha1/sha256/sha512/hmac | ✅ | Base64 ignores whitespace and a UTF-8 BOM. Byte results are exposed as `Uint8Array` (`.length`, indexing, `.slice`), matching source assumptions. |
| `convert` aes-ecb/cbc/cfb/ofb | ✅ | No padding added/removed, exactly like the original. CFB/OFB implement the full 128-bit segment; `blockSize` values other than 128 use CFB-8/OFB-8 and are documented. |
| `convert` rsa | ✅ | PKCS#8 private key, PKCS#1 v1.5 decryption, block-wise. `isEncode:true` returns null. |
| `random` | ✅ | `int` truncates; `double` raw. |
| `cookie` set/get/delete | ✅ | Per-user cookie jar persisted in SQLite and passed in/out per call. |
| `uuid` | ✅ | UUID v1. |
| `load_setting` | ✅ | saved value → descriptor default → null. |
| `isLogged` | ✅ | `data.account != null`. |
| `delay` | ✅ | Blocking sleep on the worker thread, returned as a resolved Promise. |
| `UI.showMessage` | ◐ | Logged; no UI channel in the headless runtime. |
| `UI.showDialog` | ◐ | Returns without invoking callbacks; login flows that require a dialog must use credential/cookie login. |
| `UI.launchUrl` | ◐ | Returns the URL to the backend log; the web client can open it. |
| `UI.showLoading` / `cancelLoading` | ◐ | No-op, returns id 0. |
| `UI.showInputDialog` | ◐ | Returns null (cancelled). |
| `UI.showSelectDialog` | ◐ | Returns null (cancelled). |
| `getLocale` | ✅ | From the user's language setting (`en_US`, `zh_CN`, `zh_TW`). |
| `getPlatform` | ✅ | `linux` (server). |
| `setClipboard` / `getClipboard` | ◐ | In-memory per call; no system clipboard. |
| `compute` | ◐ | Executes the function string in the same QuickJS context instead of a separate isolate pool. Semantically equivalent for pure functions. |
| `image` (modifyImage) | ✗ | Custom image-processing scripts are not executed server-side. See BLOCKERS. |

## JS-visible API from init.js

All of `Convert`, `Network`/`fetch`, `Cookie`, `HtmlDocument`/`HtmlElement`/
`HtmlNode`, `log`/`console`, `Comic`, `ComicDetails`, `Comment`,
`ImageLoadingConfig`, `ComicSource`, `UI`, `APP`, `setTimeout`, `setInterval`,
`createUuid`, `randomInt`, `randomDouble`, `setClipboard`, `getClipboard` and
`compute` is provided unchanged by the original `init.js`.

Compatibility additions:
- `HtmlElement.innerHTML` is exposed as in the original, and an `innerHtml`
  alias is added because `manga_dex.js:774` uses the lower-case spelling
  (a latent bug in the original where the property was `undefined`). The alias
  makes comment bodies actually render.
- `HtmlElement.getElementById` is provided as a helper (documented in
  `doc/js_api.md` but absent from the original `init.js`).
- ES2022 features used by real sources (`Array.prototype.at`,
  `String.prototype.replaceAll`, optional chaining, nullish coalescing) are
  supported by the bundled QuickJS.
- `Convert.*` byte results are JS `Uint8Array`s rather than bare
  `ArrayBuffer`s. Sources such as `jm.js` and `lizimh.js` inspect
  `buf[buf.length - 1]` and call `buf.slice(...)`; an ArrayBuffer made those
  operations return `undefined`. HTTP response bodies remain `ArrayBuffer`s so
  `new DataView(body)` keeps working.
- `Convert.decodeBase64` strips whitespace and a leading UTF-8 BOM. The JM
  domain list is served as BOM-prefixed base64; Dart's decoder tolerated it,
  the Rust decoder previously returned null.
- `Network.post(url, headers, data)` JSON-encodes object and array bodies and
  adds `Content-Type: application/json` when the source did not set one. The
  original Dio client does the same; without it, Komiic and e-hentai received
  empty GraphQL/JSON bodies and returned 400.
- Challenged requests are retried once with `Dart/3.5 (dart:io)`. Some APIs
  (notably MangaDex) reject a browser UA coming from rustls but accept the Dart
  client UA the app uses. If the retry is still challenged, the original
  response is kept and the optional FlareSolverr path still runs.
- Explore entries that only define `loadNext` (e-hentai) are supported. The
  backend calls `loadNext(null)` for page 1 and keeps the returned cursor chain
  so page 2/3 requests use the source's own pagination token.
- Sources without a chapter map (single-gallery sources such as nhentai) are
  checked and read through the app's implicit chapter id `"0"`.
- Source readability checks allow 30 s per stage, matching the JS-host timeout;
  a first e-hentai image can take ~19 s while it resolves the page key.
- **Source instance state survives across calls.** The Flutter app keeps one
  QuickJS instance alive, so fields like hitomi's `galleryCache`,
  `categoryResultCache`, `searchResultCaches`, nhentai's `tagIdCache` or
  lizimh's `_searchCache` persist. The sidecar still creates a fresh runtime
  per request, but captures changed non-config fields (including Map/Set/Date)
  after each call and restores them in the next `context.state`. State is kept
  per user+source in memory, capped at 4 MiB, and cleared on source
  update/login/logout/settings changes.
- `HtmlElement.children` returns **element** children only, matching DOM
  `children`; text/whitespace nodes are exposed via `nodes`. The previous tree
  iterator included newline text nodes, so `<tr>\n<td>` made `children[1]` a
  text node and hitomi failed with `null.trim`. `querySelectorAll` on a
  non-element now returns `[]` instead of null.
- Runtime `SourcePatches` also cover site changes without touching installed
  scripts: baozi's `h2.catalog-title` / `div.comics-detail__author` markup and
  wnacg's single-gallery implicit chapter `"0"` URL fallback.
- The per-user `proxy` setting is now enforced: `system` uses environment proxy
  variables, `direct` forces direct connections, and `host:port` /
  `user:pass@host:port` routes source HTTP through an HTTP or SOCKS5 proxy.
  Image/cover downloads honor explicit HTTP proxies as well.

## Source lifecycle

- Metadata is read by evaluating the class: `name`, `key`, `version`,
  `minAppVersion`, `url`, `settings`, `translation`, `account`, `explore`,
  `category`, `categoryComics`, `search`, `comic`, `favorites`.
- Key validation `^[a-zA-Z0-9_]+$`, unique per user.
- Capability flags are inferred from the presence of each property.
- `init()` is called after registration; errors are captured.
- Per-source data (`account`, `settings`, `_localStorage`, arbitrary keys) is
  stored in `sources.data_json`.
- `isLogged` is `account != null`; credential login stores `[username,password]`
  (encrypted at rest), cookie/webview login stores `"ok"`.

## Method surface invoked by the backend

`comic.onImageLoad` is normally invoked once per image. Chapter prefetch uses
the `image_config_batch` op: the sidecar evaluates up to 10 `onImageLoad`
calls (including their `onLoadFailed` chains) in one runtime, so a chapter no
longer pays `init.js` + source startup for every image. A single failing image
yields an empty config list for that image only; the backend then falls back to
the raw image key.

| Path | Args | Result |
|---|---|---|
| `search.load` | `(keyword, options, page)` | `{comics,maxPage}` |
| `search.loadNext` | `(keyword, options, next)` | `{comics,next}` |
| `explore[i].load` | `(page)` | source-defined page |
| `explore[i].loadNext` | `(next)` | source-defined page |
| `categoryComics.load` | `(category,param,options,page)` | `{comics,maxPage}` |
| `categoryComics.optionList` / `optionLoader` | — | option descriptors |
| `categoryComics.ranking.load` / `loadWithNext` | `(option,page/next)` | `{comics,maxPage/next}` |
| `comic.loadInfo` | `(id)` | `ComicDetails` |
| `comic.loadEp` | `(comicId,epId)` | `{images:[...]}` |
| `comic.loadThumbnails` | `(id,next)` | `{thumbnails,next}` |
| `comic.loadComments` | `(comicId,subId,page,replyTo)` | `{comments,maxPage}` |
| `comic.sendComment` | `(comicId,subId,content,replyTo)` | any |
| `comic.loadChapterComments` | `(comicId,epId,page,replyTo)` | `{comments,maxPage}` |
| `comic.sendChapterComment` | `(comicId,epId,content,replyTo)` | any |
| `comic.likeComic` | `(id,isLiking)` | any |
| `comic.likeComment` | `(comicId,subId,commentId,isLiking)` | number |
| `comic.voteComment` | `(comicId,subId,commentId,isUp,isCancel)` | number |
| `comic.onImageLoad` | `(imageKey,comicId,epId)` | image config |
| `comic.onImageLoad` batch | `(imageKey,comicId,epId)[]` | configs for a whole chapter |
| `comic.onThumbnailLoad` | `(imageKey)` | image config |
| `comic.starRating` | `(id,rating)` | any |
| `comic.onClickTag` | `(namespace,tag)` | page target |
| `comic.link.linkToId` | `(url)` | id or null |
| `comic.archive.getArchives` / `getDownloadUrl` | `(cid[,aid])` | archive info / URL |
| `account.login` | `(username,password)` | success |
| `account.loginWithCookies.validate` | `(values)` | boolean |
| `account.logout` | `()` | |
| `favorites.*` | see `docs/architecture.md` | |

## Verification

Real source: `reference/venera-prime/tool/comic_sources/manga_dex.js`
(MangaDex, 971 lines). It exercises `fetch`/`Network.fetchBytes`,
`APP.locale`, `Network.deleteCookies`, `HtmlDocument`/`HtmlElement`,
`Convert.encodeUtf8`, `loadSetting`, `comic.onImageLoad`,
`comic.loadComments`, `comic.sendComment`, `comic.onClickTag`,
`comic.link.linkToId`, `comic.starRating` and grouped chapter maps.

The end-to-end check (search → details → chapters → images) and its output are
recorded in `docs/EVIDENCE.md`. A second source (a static HTML source shipped
with the repository tests) exercises HTML parsing, `Convert`, `Cookie` and
`loadData`/`saveData`.

Known differences:
- `UI.*` cannot open interactive dialogs; sources requiring captcha/WebView
  login cannot complete that flow server-side. Credential and cookie login work.
- `modifyImage` scripts are not executed; images are returned unmodified.
- `http_client: dart:io` is accepted but ignored.
