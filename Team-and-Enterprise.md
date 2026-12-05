# Team and Enterprise

This page is for you if you sign in to Claude Code with a Team or Enterprise login, or if your computer has managed
settings (an admin installed a `managed-settings.json` or `managed-mcp.json` file), on any plan. On a Pro, Max or Ultra
login on a computer without managed settings, none of this applies.

## Why PA3 needs your admin

On those logins and computers, Claude Code loads a built-in guard, `cc-plugin-sec-default`. You can't turn it off. It
passes over some hooks of the mods you install yourself, and PA3's two mods, `pa` and `pa-watch`, need those hooks:

- refusing `/compact` and auto-compact
- the display trim that keeps Claude Code's memory down
- picking up again after `/clear` or a resume
- update notices
- `/model` switches
- tracking permission dialogs
- pasted images

Without them PA3 doesn't work as designed, and its display trim turns into a real model compaction, which can fill the
main session until every message fails with "Context limit reached" (GitHub #28).

## The supported setup: PA3's mods as your organization's

Ask your admin to add these keys to your organization's managed settings. Claude Code then counts PA3's mods as your
organization's and runs all of their hooks:

```json
{
  "extraKnownMarketplaces": {
    "pa3": { "source": { "source": "directory", "path": "<your home>/.claude/pa3/mod" } }
  },
  "enabledPlugins": { "pa@pa3": true, "pa-watch@pa3": true },
  "appendPlugins": ["pa@pa3", "pa-watch@pa3"]
}
```

- **`path`** is the absolute path of the `mod` folder in your PA3 install: for example `C:/Users/you/.claude/pa3/mod`
  on Windows, `/Users/you/.claude/pa3/mod` on macOS, `/home/you/.claude/pa3/mod` on Linux and WSL. If you set
  `CLAUDE_CONFIG_DIR`, the install is in that folder instead of `.claude`.
- **The admin console or device management.** Settings sent from the claude.ai admin console carry one path for
  everyone, so they work only where every computer has PA3 at the same path. Otherwise use a `managed-settings.json`
  on each computer, through device management.
- **The folder stays writable.** Claude Code's guide suggests a folder only an administrator can write to. PA3 updates
  itself in this folder, so the person who runs PA3 must be able to write there. That trade-off is your
  organization's call.
- **`appendPlugins` leaves the built-in guard as it is** for every other mod. If you use `prependPlugins` instead,
  also list `sec-default@builtin` in it, or the guard is removed.

Claude Code's guide for admins: [Manage mods for your organization](https://code.claude.com/docs/en/plugins/mods/admin).

## What your admin is trusting

As your organization's, PA3's mods run all of their hooks with your access to files, processes and the network, as
any mod does. PA3 installs and updates only to a release tag signed with one of the developer's two keys, which are
pinned in PA3's installed code; it fetches only from PA3's public repository, and checks the clone's source before
every fetch. Each release is scanned on VirusTotal before it's published, and the signed tag carries the build's
SHA-256 and the scan's link. A release that fails any of these checks is refused, and PA3 says so. The details, the
keys and every release's report are on the [Security](Security) page. Signing covers what PA3 downloads; it doesn't
stop someone who can already write to your PA3 folder from changing it, which is why Claude Code's guide asks who can
write there.

## Check that it worked

Open `/plugin`: the note "Its hooks on … do not run here" is gone for `pa` and `pa-watch`. Or start `claude --debug`
and find the line `hooks module pa@pa3 loaded` with `tier append`.

## Not supported

`allowManagedHooksOnly`. It also stops the hooks in your own settings file, and PA3's session start, updates and checks
run there.

## If it isn't set up

PA3 checks at every session start. Where the guard is loaded and PA3's mods aren't your organization's, or where
`allowManagedHooksOnly` is on, PA3 does nothing in that session and answers every message with what's wrong and a link
to this page, instead of running half-working. Once your admin has made the change, start Claude Code again (`/exit`,
then `claude`). PA3 also refuses any compaction that reaches Claude Code itself, so a display trim that nobody
answered is skipped instead of run on a model.
