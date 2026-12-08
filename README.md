[![User - GameSpice addon](https://raw.githubusercontent.com/gamespice-platform/user/main/docs/banner.png)](https://moddingcommunity.com/a/10-gs-user)

Player profiles that follow a person between servers, without letting those servers work out it is the same person. A profile holds a display name, an avatar reference and preferences. Storage is pluggable: a JSON directory, an in-memory store, or an open HTTP back end anyone can self-host. A profile is resolved once on join and cached.

GameSpice addon under the MIT licence, built with Claude Code; `examples/user_demo.tscn` runs headless as its test. Player profiles in every game of [Zee's Games](https://zeesgames.com) go through it, on live servers built from GameSpice addons. Bug reports go to the [issue tracker](https://github.com/gamespice-platform/user/issues).

## Install

1. Get [Godot 4.7](https://godotengine.org/download).
2. Either use [GameSpice Bootstrap](https://github.com/gamespice-platform/bootstrap), which clones every project and links the addons, or copy `addons/gs_user/` and [GameSpice Core](https://github.com/gamespice-platform/core)'s `addons/gs_core/` into your project and enable both in *Project > Project Settings > Plugins*.

GameSpice Core and [GameSpice Save](https://github.com/gamespice-platform/save) (copy its `addons/gs_save/` beside `gs_core`) are the dependencies. [GameSpice Auth](https://github.com/gamespice-platform/auth), [GameSpice Server](https://github.com/gamespice-platform/server) and [GameSpice User Avatar](https://github.com/gamespice-platform/user-avatar) work with it and none is imported.

## Use

```gdscript
var manager := GSUserManager.new()
manager.server_id = "eu-west-1"
add_child(manager)

# identity is anything with uid, display_name and is_guest, such as GSAuthIdentity,
# gs-server's GSGuestIdentity, or your own.
var resolved := await manager.resolve(identity)
if resolved.ok:
    var profile: GSUserProfile = resolved.value
    print(profile.display_name)
```

Nothing is an autoload. `GSUserManager` registers itself in `GSRegistry` as `gs_user_manager`, which is how GameSpice Server and GameSpice User Avatar find it.

## Scoped ids

A server never sees the account id. Handing it to every server would let operators compare logs and trace where a person has been. It sees a scoped id instead:

```
scoped_id = base64url(HMAC-SHA256(key, scope + U+001F + account_id))[:22]
```

It is stable for that player on that server, so bans and profiles work, different on every other scope, so operators cannot correlate, and not reversible, because the key never leaves whoever mints identities. A player who wants to be recognised across a set of servers opts into a shared scope. A standalone server with no issuer generates its own key on first run.

## What is in it

| Class | What it is |
| --- | --- |
| `GSUserScope` | The derivation above, plus verification and key persistence. |
| `GSUserName` | Display-name sanitising and validation. |
| `GSUserProfile` | The record: versioned, migratable, with a public subset. |
| `GSUserStore` | Where profiles live: `Memory`, `Local` (JSON files) or `Backbone` (HTTP). |
| `GSUserManager` | Resolve on join, cache, write back, rename, rate-limit. |
| `GSUserConfig` | Settings, layered. |

## Settings

`GSUserConfig` layers exported defaults, a JSON file, `GS_USER_*` environment, then `--user-*` command line.

| Setting | Default | Meaning |
| --- | --- | --- |
| `backend` | `local` | `local`, `memory` or `backbone`. |
| `directory` | `user://profiles` | Where the local store writes. |
| `backbone_url`, `backbone_token` | empty | The HTTP back end. |
| `scope`, `scope_key_file` | empty, `user://user_scope.key` | The scope and where its key is kept. |
| `allow_guest_profiles` | false | Whether guests get stored profiles. |
| `allow_name_changes` | false | Whether authenticated players may rename themselves. |
| `refuse_duplicate_names` | true | Refuse a name already in use. |
| `create_missing` | true | Create a profile on first join. |
| `save_on_leave` | true | Save when the player leaves. |
| `read_only` | false | Never write. |
| `cache_ttl_sec` | 300 | How long a cached profile is trusted. |
| `max_cached` | 4096 | Profiles kept in the cache. |
| `writes_per_minute` | 6 | Profile writes allowed per player; 0 is unlimited. |
| `resolve_timeout_sec` | 5 | How long a resolve may take. |

## Display names

A display name is shown to everyone and chosen by the person it is shown for, so `GSUserName` strips bidirectional overrides, zero-width characters, stacked combining marks and control characters, collapses whitespace, and refuses names that are empty, over-long or all punctuation. Whether a name is offensive is a community decision; `GSUserManager.name_filter` is the hook.

An authenticated player cannot rename themselves by default, because overriding the account name lets them pose as somebody else. Guests have no account name and can pick one.

## Storage

- Lookups on the join path never wait on a slow load, and a resolved profile stays cached after the player leaves.
- A failed read never destroys a profile. If the store cannot answer, the player gets a session-only profile that `save()` refuses to persist, so a network blip cannot overwrite the real one.

## Testing

Import the project once, then run `examples/user_demo.tscn` headless with Godot. It exits non-zero on failure.

## Used by

### Zee's Games

Zee's Games is a collection of games I made on GameSpice, for demonstration and for fun. They show what the platform can do, and they run on live servers you can join. Anybody can create games on GameSpice, and each addon is its own repository and can be used separately from the games and from the rest of GameSpice.

These games vendor this addon:

- [Fatal Contact](https://zeesgames.com/fatal-contact)
- [Airdrift](https://zeesgames.com/airdrift)
- [Playlot](https://zeesgames.com/playlot)
- [Hungario](https://zeesgames.com/hungario)
- [Buses From Hell](https://zeesgames.com/buses-from-hell)
- [Smash Copter](https://zeesgames.com/smash-copter)
- [Zombie Zone](https://zeesgames.com/zombie-zone)
- [Hide n Seek](https://zeesgames.com/hide-n-seek)
- [Prop Hunt](https://zeesgames.com/prop-hunt)
- [Murder Mystery](https://zeesgames.com/murder-mystery)
- [Deathrun](https://zeesgames.com/deathrun)
- [Wipeout](https://zeesgames.com/wipeout)
- [Dangerous Delivery](https://zeesgames.com/dangerous-delivery)
- [Look At Me](https://zeesgames.com/look-at-me)

The whole collection is at [zeesgames.com](https://zeesgames.com).

## Licence

MIT licence, see [LICENSE](LICENSE). The only closed part of the [**GameSpice**](https://gamespice.net) platform is the web back end; you can use your own instead of GameSpice's.

## Status: work in progress

GameSpice is large and still a big work in progress, in active development. A lot of it works, but it is not ready for general use yet. APIs, addon versions and layouts can change, so expect rough edges and breaking changes. No dates are promised.

It is also a very large codebase: 94 public repositories in this organisation, many addons and many games built on them, and about 3,500 lines of code in this repo. That size is a big part of why things take time to finish and polish.

- Works today: Player profiles that follow a person between servers, without letting those servers work out it is the same person.
- Tested: headless suite `user_demo.tscn`.
- In use: games in Zee's Games run it on live servers.
- Not ready: the API is still moving; the latest tag is `v0.1.9` and any tag can still bring breaking changes.
- Problems and plans: [issue tracker](https://github.com/gamespice-platform/user/issues).
