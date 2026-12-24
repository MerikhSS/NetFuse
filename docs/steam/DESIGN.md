# Steam downloads: design

How NetFuse downloads from Steam, and why it is built this way. It describes the code as of version 0.5.1.

## Overview

NetFuse speeds up one download by spreading its chunks across several networks: Wi-Fi, Ethernet, a tethered phone. Steam is the only launcher so far, so `steam` is the only download kind.

A game is a set of depots. Each depot has a manifest listing its files and the chunks they are made of. NetFuse fetches the chunks of the chosen depots over every selected network in parallel, on its own connections, each pinned to one network and counted against that network's limits. A chunk is decrypted, decompressed and checked against the manifest before anything of it is written.

A download goes through these steps:

1. **Login.** `account.ts` gets a session from Steam.
2. **Library.** `library.ts` lists what the account owns, and what an app is made of.
3. **Plan.** `prepare.ts` fetches the manifests, works out the install's layout, checks every path, and checks an existing folder if installing over one.
4. **Start.** `downloadManager.ts` takes the plan, checks free space, saves the manifests and claims the install folder.
5. **Run.** `steamTransfer.ts` makes sure of the files on disk, asks Steam for depot keys and content servers, then starts the streams.
6. **Finish.** Once every chunk is written, the files are flushed, the publication is recorded, and the download moves to history.

## Ground rules

- **Owned content only.** Only apps and depots the account is licensed for. Borrowed (Family Sharing) licenses are included, labelled "Family Sharing", and downloaded only when Steam itself grants the depot key.
- **One exception:** free Workshop items that Steam lets its anonymous account have, with the switch on (see "Games the account doesn't own").
- **Secrets stay in the main process.** See "Credentials and privacy".
- **Manifests and chunks are untrusted.** Nobody checks manifest signatures, and some content servers speak plain HTTP. Every count, size and path from the network is checked, and nothing is written before it passes its checksum.
- **Password-protected branches** are listed but disabled.

## Libraries

| Package            | Version        | Use                                                                                            |
| ------------------ | -------------- | ---------------------------------------------------------------------------------------------- |
| `steam-session`    | 1.9.4 (pinned) | Login: account name and password, Steam Guard, QR.                                             |
| `steam-user`       | 5.3.0 (pinned) | The session with Steam: licenses, appinfo, depot keys, request codes, content servers, tokens. |
| `qrcode-generator` | 2.0.4 (pinned) | Builds the QR matrix in the main process. The window draws it as SVG.                          |
| `koffi`            | 2.x            | The one native module: Linux network binding, sparse files and the iPhone watcher on Windows.  |
| `electron-updater` | 6.x            | The app's own updates, from GitHub releases.                                                   |

The Steam libraries are pinned to exact versions because NetFuse relies on their message behaviour. `steam-user` has no bundled types, so `steam/modules.d.ts` declares the part NetFuse uses.

Three things about them shaped the design:

- **`steam-user`'s downloaders aren't used.** They use plain `http(s).request` with no network pinning, and pick servers at random. NetFuse fetches manifests and chunks itself, through `StreamConnection`.
- **Its LZMA decoder isn't used.** The `lzma` package decodes at about 2.5 MB/s (native `xz` does 51 MB/s on the same data), far below what one network delivers. Most depots are LZMA, so NetFuse has its own typed-array decoder (`steam/lzma.ts`). Its `decompress()` can also return a string instead of bytes.
- **It keeps nothing on disk.** By default `steam-user` writes depot keys, machine ids and cell ids to a folder of its own. NetFuse sets `dataDirectory: null` and `saveAppTickets: false`.

zstd needs no library: Node's `zlib.zstdDecompressSync` takes a `maxOutputLength`.

`lzma`, `zstddec`, `@doctormckay/steam-crypto` and parts of `steam-user` are test oracles only: they make fixtures and check NetFuse's functions, and are never on the data path.

## Module layout (`src/main/steam/`)

**Free of `electron` and `testKnobs`, so they can be unit-tested:**

| Module              | What it holds                                                                                           |
| ------------------- | ------------------------------------------------------------------------------------------------------- |
| `crypto.ts`         | Depot key decryption: a 16-byte IV encrypted with AES-256-ECB, then AES-256-CBC. Chunks and file names. |
| `lzma.ts`           | LZMA1 decoder, output bounded by the declared size.                                                     |
| `zip.ts`            | Reads the first entry of a zip, never inflating past a limit.                                           |
| `chunkCodec.ts`     | The three chunk formats (`VZa`, `VSZa`, `PK`): size, CRC32 and SHA-1 checks.                            |
| `manifest.ts`       | A small protobuf reader for manifests, with caps on counts and lengths. Decrypts file names.            |
| `layout.ts`         | Turns manifests into the install layout, checking every path.                                           |
| `appInfo.ts`        | Reads untrusted appinfo into depots, branches, sizes, names and picture paths.                          |
| `workshop.ts`       | Reads Workshop items and Steam's store search.                                                          |
| `libraryFolders.ts` | Parses the Steam client's `libraryfolders.vdf`.                                                         |
| `scheduler.ts`      | Which stream fetches which chunk.                                                                       |
| `cells.ts`          | Progress per chunk, and the grid the window draws.                                                      |
| `servers.ts`        | Content server ranking and health, CDN tokens, URLs.                                                    |
| `redact.ts`         | Strips secrets out of any message.                                                                      |
| `eresult.ts`        | What Steam's result codes mean to a user.                                                               |

**The rest:**

| Module                            | What it holds                                                                              |
| --------------------------------- | ------------------------------------------------------------------------------------------ |
| `backend.ts`                      | The `SteamBackend` and `SteamSession` interfaces.                                          |
| `steamUserBackend.ts`             | The real backend. The only file that loads `steam-session` and `steam-user`, on first use. |
| `fakeBackend.ts`                  | The tests' backend, talking to the local fake Steam.                                       |
| `service.ts`                      | Wires up one of each Steam service for the main process.                                   |
| `account.ts`, `anonymous.ts`      | The user's login and stored token; Steam's anonymous account.                              |
| `library.ts`, `store.ts`          | Owned apps and app details; the store search.                                              |
| `art.ts`                          | Game and Workshop pictures, fetched and cached for the window.                             |
| `steamFolders.ts`                 | Finds the Steam client's libraries on this computer.                                       |
| `prepare.ts`                      | Turns a request into a plan.                                                               |
| `chunkFetch.ts`                   | One pinned GET of a whole body into memory, with a stall watchdog and limits.              |
| `chunkWorker.ts`, `workerPool.ts` | Decrypting, decompressing and verifying off the main thread.                               |
| `steamDestination.ts`             | The install folder: open file handles, positional writes, sync, publish, discard.          |
| `steamTransfer.ts`                | The run: implements `Transfer`.                                                            |
| `runtime.ts`                      | What a download saves beside its `manifest.json`, and reads back.                          |

Outside `steam/`, `download/downloadManager.ts` owns a download's lifecycle (queue, schedule, pause and resume, networks, saving, history, updates to the window) and hands the fetching to its `Transfer` (`download/transfer.ts`). `network/` pins sockets and applies limits.

## The backend seam

`SteamBackend` (`backend.ts`) covers everything asked of Steam itself: the four ways of logging in (`startCredentials`, `startQr`, `logOn` with a refresh token, `logOnAnonymous`), and on a `SteamSession` the licenses, appinfo, depot keys, manifest request codes, content servers, CDN tokens and Workshop queries.

Only this control plane is faked in tests. Manifest and chunk HTTP is production code in both backends. The fake is chosen by `NETFUSE_E2E_STEAM`, which is ignored in a packaged app.

## Data model (`src/shared/types.ts`)

- **`SteamDownloadState`** is what the window sees: app, branch, depots, networks, streams, grid cells and counts. `workshop` marks a Workshop item, `adopted` an install into an existing folder.
- **`SteamRequestPayload`** is what is saved to resume: app, branch, depot manifests, folder and networks. Never a plan id, key or token.
- **Bytes are download bytes:** the compressed sizes the content servers send, counted once per unique chunk per depot. That is what the speed meters count, so time left stays right. The install size is shown separately.
- **One unit is one unique chunk per depot**, with one or more places to write it. It is fetched once.
- **The window never sees chunks.** It sees at most 2048 grid cells, each a run of chunks of about equal download bytes. Updates carry only the cells that changed, at most every 200 ms. Progress and scheduling state per chunk are typed arrays in the main process.

## Planning

`prepare.ts` turns a choice of app, branch, depots and folder into a plan:

- It refuses depots the account doesn't own, and password-protected branches.
- Depots are ordered as appinfo lists them: where two ship the same file, the later one wins.
- Manifests are fetched over the user's networks, counted through `Limits`, and checked to be the depot and manifest asked for.
- **Installing over an existing folder** is an explicit choice. Every chunk's ranges are read back and checked against their SHA-1s, so the plan holds only what is missing or different, and a running download's cells never change. A plan with nothing to fetch is refused.
- On Windows it warns about paths over 260 characters and about symbolic links. These are warnings, not refusals.

A plan waits in memory (four at most, for 30 minutes) and can be started once. `start` checks free space, and that the files it checked have the same size and modification time, then saves the manifests and claims the install folder. A new install gets a folder of its own: if the name is taken it gets a numbered one.

## Running a download

### Setup

Each run first makes sure of the install's folders, files (at full size, sparse on Windows), links and executable bits. A file that is missing or the wrong size has its chunks marked not done. This needs no login, so a download that has every chunk can finish without one. Then the run asks Steam for the depot keys and content servers, waiting up to 30 seconds for a login, and only then do the streams start.

### Streams

A stream is one connection to one content server through one network, taking one whole chunk at a time: fetch, verify in a worker, write to every target, mark done. A chunk is encrypted as a whole, so there is nothing to keep of one that came in part.

How many streams a network runs is `download/concurrency.ts`:

- It starts with 8 and doubles, up to 32, once all of them are receiving. A count the user picked (`streamsPerNetwork`) is kept instead. The window doesn't offer that choice yet.
- Streams a server refuses while serving others are closed, and come back one a minute.
- When most writing streams have been held up for a while, every network is cut to half, until the disk keeps up again. Only a stream waiting on its write counts as held up: one waiting for its chunk to be decoded is the processor's doing, and cutting streams would not help it.
- Downloads running at once share a network's 32.

Workers are built with electron-vite's `?modulePath`. The main process reads the bundled file and starts it with `eval`, which works inside the app archive. There is one per processor thread but one, at most 16, because decoding LZMA is what limits a fast download. If none starts, chunks are checked on the main thread.

### Scheduler

`scheduler.ts` is a pure function of what it is told:

- A free stream takes the next pending chunk, so faster networks take more.
- A chunk whose last attempt on a network delivered nothing is left to another network while one is free, and is never stranded.
- **Hedges** (a second attempt at a slow chunk) come only once nothing is left to hand out and the disk is keeping up, at most one per chunk.

It hands out untried chunks from a cursor, with a short queue for returned ones, so a pick costs the same however big the game is.

### Content servers and tokens

- Only `CDN` and `SteamCache` servers, the eight with the lowest weighted load.
- Streams take servers round-robin, offset by network.
- A server that fails three times in a row on a network is benched there for a minute.
- HTTPS whenever a server offers it.
- A CDN token is asked for only once a server refuses without one. Tokens are cached per depot and host, and renewed five minutes before they expire.

### Failures

| What happens               | What NetFuse does                                                                                          |
| -------------------------- | ---------------------------------------------------------------------------------------------------------- |
| A chunk fails verification | Nothing is written; another server is asked. Damaged copies from three servers (or all) fail the download. |
| 401 or 403                 | A CDN token is asked for. Refused with one, the server counts as failing.                                  |
| 404 or 410                 | Another server is asked.                                                                                   |
| 429, 5xx                   | Waited out, honouring `Retry-After` per network and server.                                                |
| A network goes silent      | It is marked `unreachable`, and one stream keeps trying.                                                   |
| Repeated refusals          | Streams give up; once a network has none left it is `failed`.                                              |
| Disk full or unwritable    | The download fails.                                                                                        |
| The login ended            | The download stops with "Log in to Steam to continue", and goes on by itself once logged in.               |

A failed hedge isn't retried.

## Files, paths and resume

### Path checks (`layout.ts`)

Both `\` and `/` split a name. Refused:

- empty segments, `.` and `..`;
- control characters;
- any segment over 255 bytes;
- on Windows, reserved names, invalid characters and a trailing dot or space;
- two files of one depot that would be saved as the same file (case-insensitively on Windows and macOS);
- anything below something that isn't a folder, including a symlink;
- a symlink whose target is absolute or leads out of the install, followed the way the file system would follow it.

Folders that differ only in case merge on Windows and macOS. A depot's chunks must lie inside their file and not overlap. Ranges no chunk covers read as zeros.

### Saved state

Per download, under `<userData>/downloads/<id>/`:

- `manifest.json` (format version 1): the state, the request, and the progress as one byte per chunk (0, or which network delivered it).
- `steam-manifests.json.gz`: the depots' manifests as decrypted, so a restart can list a paused download without logging in. Nothing secret is in it.

A checkpoint runs every 15 seconds. It takes its snapshot of the chunks done, **then** flushes the files written since the last one, **then** saves the snapshot. A chunk finished during the flush is saved next time, never ahead of its data.

On restore, the layout is worked out again from the saved manifests, every path checked anew. Progress that doesn't fit is dropped and fetched again. A download restores as `completed` only if every chunk is done and the recorded publication matches the folder, which is set after the final flush.

### Cancel and remove

- **Cancel** removes only the files and links the layout names, never following a link, and then the folders that leaves empty. Anything else in the folder stays.
- **An existing folder** that was installed over keeps every file it had. Only files this download created are removed.
- **Move to Trash**, offered for a finished download, takes the whole install folder. It is refused for one installed into an existing folder.

## Credentials and privacy

- **Passwords and Steam Guard codes** are passed on once, and never stored or logged.
- **Staying logged in** saves the account name and the refresh token, the token encrypted with `safeStorage`, in `userData/steam-account.json`. Without a real keychain (or with Linux `basic_text`), neither is saved, and the login screen says so. A renewed token is encrypted again. Logging out deletes the file.
- **The window** gets the login state only. The QR code is sent as a boolean matrix, not as its URL.
- **Depot keys and tokens** are never saved. They are asked for again each run.
- **Every Steam error** goes through `redact()` before it reaches a download's error, the window, a notification or the console. `steam-user`'s `debug` event is never listened to.
- **Network calls:** Steam's connection manager and Web API, the content servers Steam hands out, Steam's store CDN (`shared.akamai.steamstatic.com`) for game pictures, Steam's store search (`store.steampowered.com/search/results/`) for games with a Workshop, Steam's Workshop image servers (`images.steamusercontent.com`, `steamuserimages-a.akamaihd.net`) for items' pictures, and GitHub for the app's updates. Pictures and the store search need no login and carry nothing of the account.
- **Known limitation:** the control traffic with Steam uses the system's default route and isn't counted against per-network data limits. It is small. Manifests and chunks are pinned and counted.

## IPC

Typed in `shared/ipc-contract.ts` and `shared/ipc-channels.ts`, handled in `main/ipc/handlers.ts`, and exposed by the preload. The Steam calls:

| Call                                                                                  | What it does                                             |
| ------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| `steamLoginState`, `steamLogin`, `steamSubmitCode`, `steamCancelLogin`, `steamLogout` | Login.                                                   |
| `steamOwnedApps`, `steamAppDetails`                                                   | The library.                                             |
| `steamPrepare`, `steamPrepareWorkshop`                                                | Plan a game's or an item's download.                     |
| `steamWorkshop`, `steamWorkshopGames`                                                 | Workshop items, and the store's games with a Workshop.   |
| `steamLibraryFolders`, `steamClientApps`                                              | The Steam client's libraries and apps, from local files. |
| `startDownload`                                                                       | Start a plan.                                            |

Push events: `steamLoginStateChanged`, `steamPrepareProgress`. Handlers check their arguments at runtime, since the types hold only at compile time.

## The window

- **Login first.** Until Steam is logged in, the window shows only the login (`LoginScreen`, with `SteamLogin` in it): account name and password or a QR code, then a Steam Guard code or an approval in the mobile app. The first login-state request waits until the stored login has been looked for, so someone who stays logged in never sees the form flash up. "Stay logged in" is disabled, with the reason, when there's no system keychain.
- **Sidebar.** Under Library, a row per launcher (Steam, with its game count), then Steam's Workshop; under Transfers, Downloads with how many are unfinished. At its foot the networks menu (with Speed & data limits and the schedule) and the account, whose menu logs out. Another launcher gets a row and a library screen; nothing else moves.
- **Library** (`LibraryScreen`). Every owned game by its portrait picture, searched by name or app id and filtered by All, Installed or Not installed. Its title is a menu of Games (the default: games, demos and betas), Tools (Steam's tools and software) and Games & tools, each with its count. Each card says where the game stands: its download's progress, installed by NetFuse, or installed by the Steam client (an `appmanifest_<id>.acf` in one of its libraries, `steamClientApps`). Only the rows in view are drawn, so a library of thousands stays light.
- **Pictures** (`steam/art.ts`). The window asks for `game-art://steam/<appId>/<capsule|header|hero>`; the main process fetches it from Steam's store CDN, at the path the app's appinfo gives or Steam's usual file name, and keeps it under `userData/art`. A Workshop item's picture is `game-art://workshop/<publishedFileId>`, fetched where Steam's details for the item say, if that is one of Steam's Workshop image servers, at the size Steam's own Workshop pages ask for. Six at a time, at most 12 MB, JPEG, PNG, GIF or WebP only; a picture Steam doesn't have is noted as missing for three days. A game with no portrait picture shows its header over a blur of itself, and one with neither its name on a color of its own.
- **Game page** (`GameScreen`). Its banner, name and state, a Workshop button when it has one, a way to its download or its install folder, then what to install:
  - Branch, then OS, architecture and language filters, then a depot checklist with the defaults pre-ticked. DLC and shared depots are labelled, and a borrowed license says Family Sharing.
  - Download and install sizes, free space, a "Save to" folder with Change and Auto-detect.
    - Auto-detect finds the Steam client (the registry and Program Files on Windows, the usual folders on macOS and Linux, Flatpak and Snap included) and reads its `libraryfolders.vdf`. It offers each library's `steamapps/common`, those that already have the game first.
    - Picking one that has the game ticks "install over the existing folder", so only what's missing or different is fetched.
  - Network chips, and "Fetching file lists: 2 of 3 depots" progress; then the download starts and its own screen opens. The plan's warnings are shown first, with "Download anyway".
  - The depot choice is worked out by `shared/steamSelection.ts`, the same code the main process checks it with.
- **Workshop** (`WorkshopScreen`, `WorkshopItemScreen`; see "The Workshop" below). First the owned games that have a Workshop, searched by name, or with "Games you don't own" on, the store's games whose Workshop NetFuse can download from, owned ones marked "In your library"; then the chosen game's items, 30 at a time with Load more, in one of Steam's orders (Most popular, Most subscribed, Most recent, Recently updated) or matching a search, which Steam ranks by relevance. Each card has the item's picture, title, size and where it stands here. The game, order, search and the items listed so far stay in the store while the window shows other things, and the list keeps its scroll position when an item's page is left. An item's page has its picture, size, last update, subscribers, tags and description, then a "Save to" folder with Change, "Update the copy already in this folder" (installing over it), network chips and Download, with the plan's warnings first as for a game. An item in Steam's old storage says so and has no Download.
- **Downloads** and each download's own screen: the game's picture (a Workshop item's own), streams with their content server, the grid over cells ("parts"), phase lines ("Preparing files…"), the Complete screen counting chunks. "Download again" opens the game's page, or for a Workshop item its game's Workshop, searched for it. Cancel and Move to Trash say what they do to a game.

## The Workshop

A game's Steam Workshop holds items players make for it: mods, maps, skins. NetFuse lists the Workshops of games the account owns, and downloads an item into a folder the user picks. It never subscribes to an item, or writes into Steam's own Workshop folder (`steamapps/workshop`): the user points the game at the folder, the way that game takes mods.

- **Which games** (`appInfo.ts`). A game has a Workshop when its appinfo's `common.workshop_visible` is 1. Its items are in its Workshop depot: `depots.workshopdepot`, or, for most games, the depot numbered as the game.
- **Listing** (`steamUserBackend.ts`, `workshop.ts`). `PublishedFile.QueryFiles#1` over the same connection as everything else, through steam-user's private `_send` with the message type `ServiceMethodCallFromClient` (151), because steam-user has no public call for it. The request and response are encoded with steam-user's own generated protobufs. Orders are Steam's query types: RankedByTrend over 7 days, RankedByTotalUniqueSubscriptions, RankedByPublicationDate, RankedByLastUpdatedDate, and RankedByTextSearch for a search. Pages are of 30 and follow Steam's cursor, starting at `*`.
- **Owned games, and those Steam opens to everyone.** `library.workshopAccess` decides, for both listing and downloading: a game the account owns is the account's; with the switch on, one Steam lets its anonymous account have is that account's; anything else is refused, as Steam would.
- **What an item is** comes from Steam's details, never from the window: `readWorkshopItem` keeps an item of this game only (its `consumer_appid`), not banned, and with result 1, and turns its text into plain text of a set length. Its files are one manifest (`hcontent_file`) in the game's Workshop depot. An item with only a `file_url` is in Steam's old storage: it's listed, but not downloadable.
- **Downloading** (`prepare.ts`). An item is a Steam download of one depot (the Workshop depot, at the item's manifest), with the key, content servers and CDN tokens asked for under the game's app id, and the same engine, checks, resume and limits as a game. It installs into a folder named after the item. `SteamDownloadState.workshop` (the item's id and title) marks it: its link is `steam://url/CommunityFilePage/<id>`, the library and the game's state leave it out, and the history keeps it.
- **Pictures**: see "Pictures" above.

### Games the account doesn't own

Steam's anonymous account (SteamCMD's `login anonymous`) holds no licenses at all, yet Steam hands it some games' Workshop depot keys, game by game. Checked against real Steam: of the 50 most popular games with a Workshop, 17 were open to it (Counter-Strike 2, Dota 2, Rust, Team Fortress 2, Project Zomboid, RimWorld, Stellaris, Terraria, Garry's Mod, Don't Starve Together, Conan Exiles and others) and 26 kept to their owners (Cities: Skylines, Crusader Kings III, Hearts of Iron IV, Euro Truck Simulator 2, Wallpaper Engine and others). An anonymous download of a Stellaris item worked from listing to manifest.

- **The switch.** "Games you don't own", in the Workshop tab's header, saved as `workshopAnonymous`. Off, nothing is asked of the anonymous account. Main reads the saved setting itself, so the window can't skip it.
- **The account** (`anonymous.ts`) logs on the first time it's needed and stays on for the run. `workshopOpen(appId, depot)` asks for the Workshop depot's key and drops it; Steam's answer is remembered for a day, while a timeout is not.
- **Finding games.** Steam's store search for the Workshop category (`category2=30`, `json=1`), 50 at a time, the most popular first or matching a search (`store.ts`; the answer is read by `readStoreSearch` in `workshop.ts`). Each app's appinfo comes through the anonymous account. DLC, soundtracks and the like are dropped, and owned games are kept and marked. The rest are kept only if their Workshop is open, checked six at a time. A page can hold few games.
- **Downloading.** `prepareWorkshop` takes the item's details, keys, request code, servers and manifest through the anonymous account, and the plan marks it `workshop.anonymous`. The saved request payload keeps that, so every run of the download uses the anonymous account too, needing no login of the user's. Such a download is one Workshop depot, and the transfer refuses anything else. A game's own depots are never asked of the anonymous account, which Steam turns down in any case.

## Testing

No test talks to the real Steam. Playwright drives the built app through `window.netfuse` against a fake Steam (`e2e/steamOrigin.ts`): the control plane, content servers that can damage, cut, stall, hold or refuse a response, the store's pictures and search, and a Workshop.

- **Pure specs** run without the app, several with fast-check: crypto and codecs, manifest, layout, appinfo, scheduler, servers, concurrency and plan.
- **App specs** cover login, downloads, faults, lifecycle, networks, limits, the queue and schedule, the window and the Workshop.
- **After every test:** a `completed` download must match its source byte for byte, anything else must leave nothing of its install or an open handle behind (checked with `lsof` where there is one), and the event history must hold its invariants.
- Tests tagged `@smoke` run on every pull request, along with lint, typecheck, the format check, and the sparse file spec on Windows.

## Not built

- **Registering a download with Steam.** Steam lists a game only once **Install** is clicked on it, which makes it find and check the files. Doing that for the user would mean writing `appmanifest_<appid>.acf` after every file is verified (`StateFlags 4`, `buildid`, `InstalledDepots` with manifest ids and sizes, `SizeOnDisk`, `LastOwner`), refusing an existing install without explicit confirmation, and telling the user to close Steam.
- **Password-protected branches.**
- **Items in Steam's old Workshop storage.**
- **Other launchers.** Each would add a download kind, and every branch on `kind` must handle it explicitly: `restoreOne` discards a saved download it doesn't recognise, and `history.ts` drops it.

## Open questions about real Steam

The fake Steam can't settle these, and no answer to them is recorded here yet:

- whether content servers still need CDN tokens;
- whether HTTPS works with the certificates of servers given as a vhost;
- which app id the key and request code need for `depotfromapp` depots;
- whether real manifests leave gaps between a file's chunks;
- how common zstd chunks are;
- whether every Steam Guard flow (email, mobile code, mobile confirm, QR) works.
