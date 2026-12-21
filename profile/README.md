<p align="center">
  <a href="https://github.com/modjolt/modjolt"><img src="https://raw.githubusercontent.com/modjolt/modjolt/main/docs/brand/icon.png" alt="ModJolt logo" width="96"></a>
</p>

<h1 align="center">ModJolt</h1>

<p align="center"><strong>Mods for any GitHub repo.</strong><br>
Describe a feature in Claude Code. ModJolt adds it to the app, tests it, and keeps it working when the app updates.</p>

<p align="center">
  <a href="https://github.com/modjolt/modjolt#try-it"><strong>Try it</strong></a> · <a href="https://github.com/modjolt/modjolt#make-your-own"><strong>Make your own</strong></a> · <a href="https://github.com/modjolt/modjolt#how-it-works">How it works</a> · <a href="https://github.com/modjolt/mods">New mods</a> · <a href="https://github.com/modjolt/modjolt/blob/main/docs/CATALOG.md">Catalog</a> · <a href="https://github.com/modjolt/modjolt#help-out">Help out</a>
</p>

<p align="center"><a href="https://github.com/modjolt/modjolt#try-it"><img src="https://raw.githubusercontent.com/modjolt/modjolt/main/docs/brand/landing/try-it.gif" alt="30 seconds: HTTPie as it ships says error: unrecognized arguments: --curl. In Claude Code, /modjolt:try finds a ready mod. A ModJolt window asks: Add a feature to httpie? Only you can approve this; Claude cannot click this window. Approve. ModJolt tests it first: 3 tests passed, locked away from your files. The same command now prints curl http://pie.dev/get. The app updates? Your feature comes along." width="100%"></a></p>

### Try it in a minute

In Claude Code:

```text
/plugin install modjolt --marketplace modjolt/modjolt
/modjolt:try
```

Claude fetches HTTPie and adds a ready mod that gives it `--curl`. You approve it in a ModJolt window (Claude cannot click it), its tests run, and you see the same command before and after. Want your own feature? `/modjolt:make "the feature you want" to owner/repo`.

### The requests that never got merged

Features people asked for, often for years, made as mods and tested on the app version shown.

**Newest, in [modjolt/mods](https://github.com/modjolt/mods):** [`lerna publish --no-verify-working-tree`](https://github.com/modjolt/mods/tree/main/lerna-publish-dirty-tree) · [asdf that uses the best installed match for `python 3.12`](https://github.com/modjolt/mods/tree/main/asdf-best-matching-version) · [sequelize-cli migrations that roll back when they fail](https://github.com/modjolt/mods/tree/main/sequelize-cli-migrate-transaction) · [supervisord that starts programs in priority order](https://github.com/modjolt/mods/tree/main/supervisor-ordered-startup)

<!-- FEATURED_MODS:BEGIN -->
**On a Mac.**

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/modjolt/json-server-delay"><img src="https://raw.githubusercontent.com/modjolt/modjolt/main/docs/catalog/cards/delay.jpg" alt="Screenshot: json-server with the delay mod. Test your front end against a slow API." width="100%"></a><br>
      <strong>json-server</strong><br>
      v1 dropped --delay, so a slow API meant throttling the whole browser. Now one flag delays just the mock API.<br>
      <a href="https://github.com/modjolt/json-server-delay"><strong>Get the mod →</strong></a><br>
      <sub>v1.0.0-beta.15 · Runs on macOS · Runs on Linux (Debian VM) · asked for in <a href="https://github.com/typicode/json-server/issues/1545">json-server#1545</a></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/modjolt/npm-check-updates-changelog-links"><img src="https://raw.githubusercontent.com/modjolt/modjolt/main/docs/catalog/cards/changelog-links.jpg" alt="Screenshot: npm-check-updates with the changelog-links mod. Changelog links for upgrades." width="100%"></a><br>
      <strong>npm-check-updates</strong><br>
      No way to see what changed. Now each upgrade links to its changelog or release notes.<br>
      <a href="https://github.com/modjolt/npm-check-updates-changelog-links"><strong>Get the mod →</strong></a><br>
      <sub>v23.1.1 · Runs on macOS · Runs on Linux (Debian VM) · asked for in <a href="https://github.com/raineorshine/npm-check-updates/issues/570">npm-check-updates#570</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/modjolt/excalidraw-arrowhead-size"><img src="https://raw.githubusercontent.com/modjolt/modjolt/main/docs/catalog/cards/arrowhead-size.jpg" alt="Screenshot: Excalidraw with the arrowhead-size mod. Make arrowheads smaller or larger, per arrow." width="100%"></a><br>
      <strong>Excalidraw</strong><br>
      Small / Medium / Large arrowheads per arrow, from the properties panel; Medium is stock; saved in the drawing.<br>
      <a href="https://github.com/modjolt/excalidraw-arrowhead-size"><strong>Get the mod →</strong></a><br>
      <sub>v0.18.1 · Runs on macOS, its checks do not · Runs on Linux (Debian VM) · asked for in <a href="https://github.com/excalidraw/excalidraw/issues/6712">excalidraw#6712</a></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/modjolt/cryptii-base58"><img src="https://raw.githubusercontent.com/modjolt/modjolt/main/docs/catalog/cards/base58.jpg" alt="Screenshot: cryptii with the base58 mod. Base58 and Base58Check." width="100%"></a><br>
      <strong>cryptii</strong><br>
      No Base58 brick. Now encode and decode Base58 (Bitcoin, Flickr, Ripple) with optional Base58Check.<br>
      <a href="https://github.com/modjolt/cryptii-base58"><strong>Get the mod →</strong></a><br>
      <sub>v4.0.11 · Runs on macOS, its checks do not · Runs on Linux (Debian VM) · asked for in <a href="https://github.com/cryptii/cryptii/issues/96">cryptii#96</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/modjolt/homer-collapsible-groups"><img src="https://raw.githubusercontent.com/modjolt/modjolt/main/docs/catalog/cards/collapsible-groups.jpg" alt="Screenshot: Homer with the collapsible-groups mod. Collapse the dashboard groups you don't need." width="100%"></a><br>
      <strong>Homer</strong><br>
      Too many groups on one dashboard. Now a click on a title folds it away.<br>
      <a href="https://github.com/modjolt/homer-collapsible-groups"><strong>Get the mod →</strong></a><br>
      <sub>v26.12.1 · Runs on macOS, its checks do not · Runs on Linux (Debian VM) · asked for in <a href="https://github.com/homer-dashboard/homer/issues/161">homer#161</a></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/modjolt/excalidraw-corner-radius"><img src="https://raw.githubusercontent.com/modjolt/modjolt/main/docs/catalog/cards/corner-roundness.jpg" alt="Screenshot: Excalidraw with the corner-roundness mod. Choose how round each rectangle's corners are." width="100%"></a><br>
      <strong>Excalidraw</strong><br>
      Small, medium or large corner radius for round rectangles, per rectangle.<br>
      <a href="https://github.com/modjolt/excalidraw-corner-radius"><strong>Get the mod →</strong></a><br>
      <sub>v0.18.1 · Runs on macOS, its checks do not · Runs on Linux (Debian VM) · asked for in <a href="https://github.com/excalidraw/excalidraw/issues/3600">excalidraw#3600</a></sub>
    </td>
  </tr>
</table>

*Real screenshots of each mod running in its app, taken during the mod's verification run.*

**[See all 71 mods for 39 apps ↓](https://github.com/modjolt/modjolt#the-catalog)**
<!-- FEATURED_MODS:END -->

<p align="center"><sub>ModJolt is open source (Apache-2.0), with no account, no server and no telemetry. Mods are unofficial: not made or endorsed by the apps' projects. Verified means a mod's own tests pass against the real app; it is not a security review.</sub></p>
