# Commands

> Applies to Teleport Animation across all supported versions.

## Two names for the same thing

The command tree is registered under **two aliases**:

```
/ta
/tpanimation
```

Everything below works identically with either. `/ta` is the short form; `/tpanimation` is the
unambiguous one, useful if another mod has claimed `/ta`.

## Client-side, no permission needed

These are **client commands**. They do not require operator permission and they do not affect other
players — each client controls its own transition. Running `/ta off` disables the effect for you and
nobody else.

| Command | Does |
| --- | --- |
| `/ta on` | Enable the effect |
| `/ta off` | Disable the effect |
| `/ta status` | Show the current state |
| `/ta player_freeze on` | Freeze yourself during the transition |
| `/ta player_freeze off` | Keep control during the transition |
| `/ta player_freeze status` | Show the freeze state |

**`/ta player_freeze` with no argument reports the status**, same as `/ta player_freeze status`.

## Bare `/ta` — currently broken

`/ta` on its own sets an internal flag whose **only effect is to close whatever screen is open**. The
next tick calls `setScreen(null)`.

It was evidently meant to open a configuration screen — the flag is named `openConfigScreen` — but
**no configuration screen is implemented**: the mod registers no config screen at all, so nothing is
opened in its place.

**Until that is fixed, do not run bare `/ta`.** If you have a screen open, it will simply close. Use
`/ta status` for the state instead, or edit the TOML directly.

## What the commands do and do not change

| | Command | Config |
| --- | --- | --- |
| Effect on/off, this session | `/ta on` `/ta off` | `effectEnabled` |
| Player freeze | `/ta player_freeze …` | `playerFreezeEnabled` |

The commands are the **session** switch; the config is the durable one. Turning the effect off with
`/ta off` does not rewrite the config, so it comes back on next launch.

To disable it for good, set `effectEnabled = false` in the config. See
[Configuration](Configuration).

## Turning it off for everyone

There is no server-side switch, because there is nothing to switch: the effect is entirely
client-side. A player who does not want it runs `/ta off`, or ships `effectEnabled = false` in their
own config, and nobody else is affected.

## Status output

`/ta status` reports the current effect state and the freeze state. `/ta player_freeze status`
reports only the freeze, if that is all you need.