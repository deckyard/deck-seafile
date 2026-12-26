# @deckyard/seafile

A client for the Web API of a self-hosted [Seafile™](https://www.seafile.com/)
server (`/api2` and `/api/v2.1`). Typed functions cover server and account
info; libraries (list, create incl. encrypted, rename, remove, decrypt);
files and folders (list, detail, mkdir, download, upload, resumable upload,
update, rename, copy, move, remove, lock, history, revert); background copy
and move; user and group shares, libraries shared with the account; starred
items; share and upload links; the trash; library API tokens; search. `call` reaches any other endpoint.

Plain file sync does not need this deck: Seafile speaks WebDAV at
`/seafdav`, which the interpreter's `webdav` module reaches. This deck covers
what WebDAV cannot: libraries, links, shares, history, the trash, tokens.

## Conventions

Snippets assume this preamble:

```jennifer
use fs;
use io;
use json;
use os;
use time;
import "@deckyard/seafile/" as seafile;

def c as seafile.Client init seafile.client("https://cloud.example.com");
$c = seafile.withToken($c, os.getEnv("SEAFILE_TOKEN"));
io.printf("%s\n", seafile.account($c).email);
```

Snippets also use `$id` and `$other` for library ids (`Library.id`), `$data`
for a `bytes` value and `$token` for an account token.

A `Client` is a value. `withToken` and the other `with*` functions return a
changed copy, so assign the result back to `$c`.

Files are addressed by a library id and an absolute path in that library:
`seafile.fileDetail($c, $lib.id, "/docs/a.txt")`. Times are seconds since
the epoch; the server's ISO 8601 strings are converted.

Seafile auto-renames instead of refusing: `mkdir` without `parents`,
`rename`, `put` without `replace`, `copy` and `move` give a taken name a free
one (`a (1).txt`). `mkdir` and `rename` return the path the item got, `put`
an `Entry` with it.

## Guides

| Page | What it covers |
|---|---|
| [Getting started](connecting.md) | the address, account and library tokens, transfer links, any endpoint |
| [Libraries](libraries.md) | creating, renaming and removing libraries, encrypted libraries |
| [Files and folders](files.md) | listing, folders, download, upload, copy and move, locks |
| [Sharing](sharing.md) | users and groups, starred items, share and upload links |
| [Trash and history](history.md) | the trash and file history |
| [Search](search.md) | by name in one library, and full text |
| [Errors](errors.md) | `SeafileError`, the caps, and bodies held in memory |

## Requirements

Jennifer 0.29.0 or newer, the default `jennifer` binary (not
`jennifer-tiny`), and the `net` capability. Tested against Seafile 13.0
Community Edition; `lockFile`, `unlockFile` and `search` need the
Professional edition.

## Trademarks

Seafile™ and other product and company names may be trademarks of their
respective owners. They are used only to identify the products this deck
works with. This deck is an independent project, not affiliated with,
sponsored or endorsed by Seafile Ltd.
