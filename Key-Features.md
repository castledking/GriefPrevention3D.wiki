# Key Features

This page is the reference for every feature that makes GriefPrevention3D different from upstream GriefPrevention. It is also the page to read first when configuring the plugin for your server.

## Table of Contents

- [3D Subdivisions](#3d-subdivisions)
- [Shaped Claims](#shaped-claims)
- [Shaped Subdivisions](#shaped-subdivisions)
- [Merge Claims](#merge-claims)
- [Scroll Resize](#scroll-resize)
- [Per-Player Locale](#per-player-locale)
- [Nested Subclaims](#nested-subclaims)
- [Visualization Glow](#visualization-glow)
- [Unified Command Handler](#unified-command-handler)
- [Wither Explosion Toggle](#wither-explosion-toggle)
- [Per-Claim PvP Toggle](#per-claim-pvp-toggle)
- [Minimum Distance Between Claims](#minimum-distance-between-claims)
- [Neighbor Trust](#neighbor-trust)
- [PvP and PvE Combat Trust](#pvp-and-pve-combat-trust)
- [3D Admin Claims](#3d-admin-claims)
- [Claim Selection](#claim-selection)
- [Subtle Changes](#subtle-changes)

---

## 3D Subdivisions

Create subdivisions with exact Y-level boundaries.

```
/3dsubdivideclaims
```

Use this command to switch to 3D subdivision mode. Your golden shovel will then set both the X/Z corners **and** the Y bounds of the subdivision, giving you precise vertical control (useful for apartment buildings, layered storage rooms, sky bases, and tunnel networks under shared surface claims).

- Available on all servers by default.
- Nested 3D subdivisions work when `AllowNestedSubClaims: true`.
- Parent claims remain full-height; the Y-bounding only applies to the subdivision itself.

---

## Shaped Claims

Allow non-rectangular, orthogonal polygon parent claims.

```yaml
# config.yml
GriefPrevention:
  Claims:
    AllowShapedClaims: false
```

Set to `true` to enable. Reload with `/gpreload`.

```
/shapedclaims
```

Use this command to switch to shaped claim mode. In shaped mode:

- **Right-click in unclaimed land** places orthogonal corners for a new polygon claim. Each corner must be axis-aligned (same X or same Z) as the previous corner. Click the starting corner again once a valid closed loop exists.
- **Right-click an owned top-level 2D claim's corner** to resize it the same way basic mode does.
- **Shift-click an owned boundary** to drop a **segment marker**. Markers split a side into independently resizable segments, which you can then `/expandclaim` individually.
- Shift-clicking a marker again removes it.

The plugin enforces the orthogonal rule in the interaction model — diagonal placements are rejected immediately with a chat message, and preview markers show the only valid next directions.

### Cutting Land Out of a Claim

Shaped mode can also carve an inward **cut** out of a claim you own. Cutting unclaims the shaped area.

1. Right-click a point on the claim's **boundary** to seed the cut.
2. Right-click **inside** the claim to shape the cut path. Each point snaps orthogonally to the previous one.
3. Right-click back on the **boundary** to close the path. The carved region is removed from the claim.

Cuts work at any Y level — clicks are compared against the claim's X/Z footprint only, so you don't need to stand at the claim's original height. If the resulting shape would not be a valid claim, the cut is rejected with a message.

**When shaped claims are disabled** (`AllowShapedClaims: false`):

- `/shapedclaims` and `/shapedclaim` are hidden / hard-disabled.
- `/claim mode shaped` is not offered.
- Shaped-only helper behavior stays dormant and falls back to basic mode.

See also: [Administrator's Guide](Administrator-Guide) for how shaped claims interact with admin tools.

---

## Shaped Subdivisions

The same orthogonal-polygon drawing model, applied to subdivisions inside an existing claim.

```yaml
# config.yml
GriefPrevention:
  Claims:
    AllowShapedSubClaims: false
```

Set to `true` to enable. Reload with `/gpreload`.

```
/shapedsubdivideclaims   (aliases: /ssc, /shapedsubdivideclaim, /shapedsubdivide)
```

In shaped subdivision mode:

- **Right-click inside a claim you can edit** to place the first corner. Every further corner must be axis-aligned with the previous one, and every corner has to stay inside the surrounding claim. Click the first corner again to close the subdivision.
- **Right-click an existing shaped subdivision's boundary** to start reshaping it: extend a path outward and reconnect to the boundary, exactly like reshaping a shaped parent claim.
- **Right-click a shaped subdivision's corner in basic mode** to drag that corner, the same way shaped parent claims resize.

Shaped subdivisions are **2D only** — there is no `/shaped3dsubdivideclaims`. They cost no claim blocks, since the surrounding claim already paid for the area.

The visualization follows subdivision colours rather than claim colours: **iron block** corners with **white wool** one block off them, and the usual **diamond block** marker for the corner you are currently placing.

Staff can also turn a subdivision into an **administrative subdivision** that the claim owner can't resize, re-trust, or abandon. See [Administrator's Guide › Administrative Subdivisions](Administrator-Guide#administrative-subdivisions).

**When shaped subdivisions are disabled** (`AllowShapedSubClaims: false`), `/shapedsubdivideclaims` and its aliases are hidden / hard-disabled and `/claim mode shapedsubdivide` is not offered.

Permission: `griefprevention.shapedsubdivideclaims` (default: `true`).

---

## Merge Claims

Merge two of your top-level claims into a single larger claim. The resulting claim captures both original areas plus everything in between.

### Method 1 — `/mergeclaims` (Simple)

1. Stand in the **first claim** and run `/mergeclaims`.
2. Walk or fly to your **second claim**.
3. Run `/mergeclaims` again or **right-click** with your golden shovel on the second claim.

Both claims and the area between them are combined into one claim. Subdivisions from the second claim are moved into the merged claim automatically.

### Method 2 — Shaped Path Merge

While in shaped claims mode (`/shapedclaims`), you can reshape a claim so its boundary extends toward and overlaps another claim you own. The claims merge automatically, keeping the connecting path you shaped as part of the resulting claim.

1. Enable shaped claims: `AllowShapedClaims: true` in config.yml.
2. Run `/shapedclaims` to enter shaped mode.
3. Extend a corridor or path from your first claim toward the second using the shaped editing tools.
4. When the extension overlaps or touches the other claim, the merge happens automatically.

The result is a single non-rectangular claim that includes both original rectangles plus the path you drew between them.

### Limitations

- Both claims must be in the same world.
- Both claims must be owned by you (or you must have edit permission).
- Only top-level claims can be merged (subdivisions are moved automatically).
- Merged claims consume additional claim blocks for the area between them.
- Overlapping another player's claim blocks the merge and shows a conflict zone.

### Command

```
/mergeclaims
/mergeclaim
```

Permission: `griefprevention.mergeclaims` (default: `true`).

---

## Per-Player Locale

GriefPrevention3D can send messages in the player's own language based on their Minecraft client locale — no administrator effort required.

```yaml
# config.yml
GriefPrevention:
  PerPlayerLocale: true   # enabled by default
```

When enabled:
- A player whose client locale matches a bundled translation receives messages in that language. GP3D ships Czech, German, English, Spanish, French, Japanese, Indonesian, Malay, Polish, Brazilian Portuguese, Russian, Turkish, Ukrainian, Chinese (Simplified) and Pirate Speak — see [Supported Locales](Locale#supported-locales) for the codes.
- Region variants fall back to the base language, so `pt_PT` receives the Brazilian Portuguese file.
- Players whose language has no translation receive the server's configured language (`GriefPrevention.Locale`, default `en`).
- Console output always uses the server's configured language.

No additional locale files need to be copied — the plugin bundles all supported translations. Disable with `PerPlayerLocale: false` to revert to the old behavior where every player sees the same language.

See [Locale](Locale) for details on configuring locale files and the full language setup.

---

## Scroll Resize

Resize a claim or subdivision with the mouse wheel, with a live preview of the new boundary.

```
/scrollresize
```

Aliases: `/sr`, `/src`, or `/claim scrollresize`. Requires the claim tool in hand and the permission
`griefprevention.scrollresize` (default `true`, child of `griefprevention.claims`).

### Which claim

The claim or subdivision you are looking at or standing in — including 3D subdivisions too small to stand inside, such
as a 1x1x1 — or the claim you selected by right-clicking one of its corners.

### Which side

The side your line of sight hits. From outside a claim that is the side facing you; from inside, the side you are
looking at. You can walk or fly around while resizing and aim at any other side: right-clicking a corner first only
picks the claim. On shaped claims the side is the segment you are standing in front of and facing, the same one
`/expandclaim` moves.

### Scrolling

Scrolling follows your camera: scroll up to push the side away from you, scroll down to pull it toward you, one block
per notch.

### Applying and cancelling

- **Right-click** applies the resize, through the same checks as the golden shovel.
- **Left-click, drop (Q), swap hands (F), a number key, switching off the claim tool, changing worlds, or a minute
  without scrolling** cancels it and restores the claim's real boundary.

The preview turns red when the new shape would overlap another claim, leave its parent, cut into its own subdivisions,
or cost more claim blocks than you have; the session stays open so you can scroll back. The action bar shows the size
and your remaining claim blocks — servers without an action bar API, such as 1.8.8, get this in chat instead.
Subdivisions never cost claim blocks.

---

## Nested Subclaims

Allow subdivisions inside other subdivisions.

```yaml
# config.yml
GriefPrevention:
  Claims:
    AllowNestedSubClaims: false
```

Set to `true` to allow subdivisions inside other subdivisions. Permission inheritance still follows the normal parent → child rules unless a subclaim is restricted with `/restrictsubclaim`.

---

## Visualization Glow

Enable glowing claim boundary visualization.

```yaml
# config.yml
GriefPrevention:
  VisualizationGlow: false
```

Set to `true` to make claim borders glow when visualized (via the golden shovel, investigation tool, or `/trust` feedback).

**Requires Minecraft 1.19.4+**, on the server and on the viewer's client. Older servers ignore the option, and a player connecting through ViaVersion from an older client is shown fake-block borders instead.

---

## Unified Command Handler

GriefPrevention3D ships a unified command surface through `alias.yml`:

```yaml
# plugins/GriefPreventionData/alias.yml
enabled: true
standalone: true
```

With `enabled: true`, the following unified form is available:

```
/claim create
/claim trust <player>
/claim abandon
/claim explosions
/claim expand <amount>
```

Most claim-local commands that used to require "stand inside the claim, then type the standalone command" can now be reached through `/claim <subcommand>` after a claim is selected.

### Standalone Commands Still Work

- With `standalone: true` (default), all the classic standalone commands — `/trust`, `/abandonclaim`, `/trapped`, etc. — are still registered and behave exactly as upstream.
- With `standalone: false`, **only** `/claim` and `/aclaim` are registered; the per-subcommand standalone entries are ignored. Use this mode if another plugin owns commands like `/trust` and you want to avoid conflicts.

## Wither Explosion Toggle

Toggle whether wither explosions may damage blocks inside a specific claim.

```
/witherexplosions
```

Works the same way as `/claimexplosions` — stand in (or have selected) the claim, run the command. Gated by `griefprevention.witherexplosions` (default: `true`).

---

## Per-Claim PvP Toggle

Toggle whether PvP is enabled inside a specific claim or subdivision.

```
/claimpvp <true|false> confirm
```

Also available as `/claim pvp <true|false> confirm` through the unified command handler.

### Configuration

PvP toggling is disabled by default and can be enabled independently for main claims and subdivisions:

```yaml
# config.yml
GriefPrevention:
  Claims:
    PvPToggle:
      Claim:
        Enabled: true
        Price: 0.0
      Subdivision:
        Enabled: true
        Price: 0.0
        DefaultState: INHERIT
```

- **`Claim.Enabled`**: Whether players can toggle PvP in top-level claims (default: `false`)
- **`Claim.Price`**: Cost to toggle PvP in top-level claims (requires Vault, default: `0.0`)
- **`Subdivision.Enabled`**: Whether players can toggle PvP in subdivisions (default: `false`)
- **`Subdivision.Price`**: Cost to toggle PvP in subdivisions (requires Vault, default: `0.0`)
- **`Subdivision.DefaultState`**: How new subdivisions inherit PvP state — `INHERIT` (from parent claim) or `DEFAULT` (uses the subdivision's own setting)

### Usage

1. Stand in (or have selected) the claim you want to modify.
2. Run `/claimpvp true confirm` to enable PvP, or `/claimpvp false confirm` to disable it.
3. If a price is configured, the command checks for Vault and withdraws the fee from your balance before applying the change.

### Persistence

The PvP state is persisted across server restarts in both flatfile and database storage.

---

## Minimum Distance Between Claims

Enforce a minimum distance between top-level claims to prevent claim spam and overcrowding.

```yaml
# config.yml
GriefPrevention:
  Claims:
    MinimumDistance: 0
```

- `0` (default): disabled — no minimum distance check.
- When set to a positive integer (e.g. `10`), players cannot create a claim within that many blocks of another player's claim boundary.
- Claim creation is blocked with a denial message identifying the nearby claim owner and the configured distance.
- The conflicting claim's boundary is visualized as a `CONFLICT_ZONE` (visible from afar, especially with `VisualizationGlow: true`).

### Distance check command

```
/claim distance check
```

Shows the configured minimum distance and lists all nearby claims within range, each visualized with a conflict zone boundary. Permission: `griefprevention.checkclaimdistance`.

---

## Neighbor Trust

A new trust level that allows specific players to bypass minimum distance checks for a claim.

### Granting neighbor trust

```
/claim trust <player> neighbor
```

Grants a player neighbor trust on the claim you're standing in. If you're standing outside any claim, it grants neighbor trust for **all** your claims.

```
/neighbortrust <player>
```

Standalone alias (also available as `/distancetrust <player>`).

### Revoking neighbor trust

```
/claim untrust <player>
```

Revokes manually-granted neighbor trust. Auto-granted neighbor trust (from existing nearby claims) cannot be removed via `/untrust` — it is automatically cleaned up when the nearby claim is abandoned.

### Allow all neighbors

```
/claim distance toggle
```

While standing in your own claim (or with manager permission), toggles `allowAllNeighbors` for that claim. When enabled, ALL players can bypass minimum distance checks for that claim. Running the command again toggles it off. Permission: `griefprevention.toggleclaimdistance`.

### Auto-granted neighbor trust

When `MinimumDistance` is set, existing claims that are already too close to each other automatically have their owners added as neighbors to each other's claims. This trust is automatically removed when a claim is abandoned (and no other claims from that owner remain nearby).

### Trustlist display

`/trustlist` shows neighbor-trusted players with a `&d>` (light purple) prefix, and the legend at the bottom includes "Neighbor" when neighbors exist.

### Permissions

| Permission | Default | Description |
|---|---|---|
| `griefprevention.neighbortrust` | child of `griefprevention.claims` | Allows use of `/neighbortrust` and `/distancetrust`. |
| `griefprevention.checkclaimdistance` | child of `griefprevention.claims` | Allows use of `/claim distance check`. |
| `griefprevention.toggleclaimdistance` | child of `griefprevention.claims` | Allows use of `/claim distance toggle`. |

All of the above are children of `griefprevention.claims`, so existing servers with `griefprevention.claims: true` (the default) continue to work without changes.

See also: [Permissions](Permissions#granular-claim-command-permissions) for the full list of granular claim command permissions.

---

## PvP and PvE Combat Trust

Two opt-in trust levels that make combat consent a per-claim decision. Wind charges and mace knockback turned "who may push or hurt what inside my claim" into a real question, and the classic trust levels answered it badly: container trust doubled as horse-shoving rights, and access trust was the only thing allowing player knockback.

```yaml
# config.yml
GriefPrevention:
  Claims:
    AllowPvPTrust: false
    AllowPvETrust: false
```

Both default to `false`, so servers that don't enable them see no behavior change.

### Granting combat trust

```
/pvptrust <player>              (or /claim trust <player> pvp)
/pvetrust <player>              (or /claim trust <player> pve)
/untrust <player>               revokes both
```

### What they control

- **PvP trust** (`AllowPvPTrust: true`): knocking back players inside the claim requires an explicit PvP grant instead of access trust.
- **PvE trust** (`AllowPvETrust: true`): knocking back or damaging creatures inside the claim requires an explicit PvE grant instead of container trust.
- PvP safe zones and fresh-spawn immunity are still evaluated first.
- Armor stands and item frames stay behind build trust, hostile mobs stay unprotected, and knocking yourself back is always allowed.

### How they interact with other trust

- Combat trust stands on its own: no other trust level implies it, and it implies nothing else. Granting container trust after PvP trust can't overwrite it, and turning a flag on never silently hands combat rights to already-trusted players.
- Like other trust levels, combat trust inherits into first-level subdivisions.
- Grants are kept while a flag is disabled, so toggling a flag never loses anyone's trust.
- `/trustlist` shows PvP-trusted players in red and PvE-trusted players in aqua while the matching flag is enabled.

### Permissions

| Permission | Default | Description |
|---|---|---|
| `griefprevention.pvptrust` | child of `griefprevention.claims` | Allows `/pvptrust` and `/claim trust <player> pvp`. |
| `griefprevention.pvetrust` | child of `griefprevention.claims` | Allows `/pvetrust` and `/claim trust <player> pve`. |

---

## 3D Admin Claims

Create free, height-bounded administrative claims with exact Y-level boundaries.

```
/3dadminclaims
```

Use this command (or `/aclaim mode admin3d`) to switch to 3D admin claim mode. Unlike regular `Admin` mode which extends claims from the clicked Y down to the world floor, `Admin3D` mode uses the clicked Y coordinates directly as the top and bottom bounds.

- Requires the `griefprevention.adminclaims` permission (same as regular admin claims).
- Claims are free (no claim blocks consumed) with `null` owner ID.
- Minimum size and claim block checks are bypassed.
- Multiple admin 3D claims can be **stacked** at different Y levels within the same X/Z area.
- Visualization uses a distinct `ADMIN_CLAIM_3D` style (glowstone/pumpkin by default).

## Claim Selection

Claim selection is the most ergonomic change in GP3D.

- **Resizing a claim selects it.** After you right-click a claim corner with the golden shovel, the claim becomes your "selected claim" for the session.
- While a claim is selected, **claim-local commands run against that claim** even if you walk away:
  - `/trust`, `/untrust`, `/containertrust`, `/accesstrust`, `/permissiontrust`
  - `/trustlist`
  - `/abandonclaim`, `/deleteclaim`
  - `/transferclaim`
  - `/checkclaimexpiry`
  - `/restrictsubclaim`
  - `/claimexplosions`, `/witherexplosions`
  - `/extendclaim`
- This solves the common UX complaint that 1x1x1 3D subdivisions were hard to access — now selecting/resizing a claim is a real gateway into claim management.

The flow is deliberately claim-local and obvious. The most common owner actions are reachable without memorizing a long command list or constantly walking back and forth.

---

## Subtle Changes

Small behavior improvements worth knowing:

- **Resize selects the claim.** See above — commands like `/trust` and `/abandonclaim` run against the selected claim.
- **`/restrictsubclaim` on a parent claim** instantly restricts all subdivisions inside that claim in one command, rather than one subclaim at a time.
- **`/trustlist` shows inherited permissions** from the parent claim, not just explicit trusts.
- **Eavesdrop permission split** — `griefprevention.eavesdrop.pm` and `griefprevention.eavesdrop.softmute` are now separate nodes on top of the blanket `griefprevention.eavesdrop`.
- **`/expandclaim` on shaped segments** operates on the segmented subsection rather than the whole side, when a shift-click segment marker exists.
- **Selected-claim commands**: resize-oriented command variants respect the current selection context instead of only the player's block position.
- **Temporary basic-mode segment previews**: shift-clicking a claim boundary in basic claims mode creates a temporary segment preview for convenience. These previews do not persist across visualization refreshes and disappear if the player does nothing with them. Only deliberate `/shapedclaim` shift-click segmentation persists to the claim.
- **Per-Player Locale**: Enabled by default (`PerPlayerLocale: true`). Players receive messages in their client language when GP3D bundles that translation, while others use the server's configured locale. See [Per-Player Locale](#per-player-locale).
- **Rate limited denials.** A denial that a player can trigger without doing anything new — an arrow bouncing off a claimed decorated pot, repeated swings at a claimed animal, a piston placed outside a claim — is sent at most once per 10 seconds. The cooldown is tracked per message, so being told you cannot build here never hides the next, different denial. Golden shovel feedback is not rate limited: every click still gets its own specific reply.
- **Repeatable warnings in the action bar.** `NoPistonsOutsideClaims`, `TooDeepToClaim` and `NoEnoughBlocksForChestClaim` join the default [`ActionBarMessages`](Configuration#actionbarmessages) list, keeping chat clear when placing a row of blocks.
- **Older-version compatibility fixes** shipped for `COPPER_GOLEM_STATUES`, `CHAINS`, and chain-material lookups.
