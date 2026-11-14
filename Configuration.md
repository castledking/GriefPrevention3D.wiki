# Configuration

GriefPrevention3D configuration lives in `plugins/GriefPreventionData/`:

- `config.yml` — primary plugin configuration.
- `messages.yml` — all user-facing strings. Edit to localize or reword.
- `alias.yml` — unified `/claim` / `/aclaim` command surface and standalone aliases.

Reload after edits with `/gpreload`.

## GP3D-Specific Toggles

These are the options you most likely need to know about as a GP3D admin. They live in `config.yml` under the `GriefPrevention:` root.

### `VisualizationGlow`

```yaml
GriefPrevention:
  VisualizationGlow: false
```

- `false` (default): classic fake-block border visualization.
- `true`: claim borders glow (Minecraft 1.19.4+ required; older clients and servers get fake block borders instead).

### `Claims.AllowShapedClaims`

```yaml
GriefPrevention:
  Claims:
    AllowShapedClaims: false
```

Master switch for orthogonal polygon parent claims.

- `false` (default): `/shapedclaims`, `/shapedclaim`, and `/claim mode shaped` are hidden/disabled. The plugin behaves like rectangle-only GP.
- `true`: shaped-mode commands are available and players can create orthogonal polygon top-level claims.

See [Key Features › Shaped Claims](Key-Features#shaped-claims).

### `Claims.AllowShapedSubClaims`

```yaml
GriefPrevention:
  Claims:
    AllowShapedSubClaims: false
```

Master switch for orthogonal polygon **subdivisions**, drawn with `/shapedsubdivideclaims`.

- `false` (default): `/shapedsubdivideclaims`, `/ssc`, and `/claim mode shapedsubdivide` are hidden/disabled. Subdivisions stay rectangular.
- `true`: players can draw non-rectangular 2D subdivisions inside claims they can edit, and reshape existing shaped subdivisions by clicking their boundary.

Shaped subdivisions are 2D only; there is no 3D equivalent. This toggle is independent of `AllowShapedClaims`, so you can enable shaped subdivisions without allowing shaped parent claims.

See [Key Features › Shaped Subdivisions](Key-Features#shaped-subdivisions).

### `Claims.AllowNestedSubClaims`

```yaml
GriefPrevention:
  Claims:
    AllowNestedSubClaims: false
```

- `false` (default): subdivisions may only exist inside top-level claims (upstream behavior).
- `true`: subdivisions may be created inside other subdivisions.

### `Claims.UseClaimSelectSessions`

```yaml
GriefPrevention:
  Claims:
    UseClaimSelectSessions: true
    UseClaimSelectedMessages: false
```

Controls what happens when a player right-clicks an existing claim corner with the claim tool.

- `UseClaimSelectSessions: true` (default): the selected claim can be targeted by commands such as `/claim abandon` while waiting for the second resize click.
- `UseClaimSelectSessions: false`: the shovel can still resize normally, but commands use the claim the player is standing in instead of the selected corner claim.
- `UseClaimSelectedMessages: false` (default): players see the normal `ResizeStart` message.
- `UseClaimSelectedMessages: true`: players see the fuller `ClaimSelected`, `ClaimSelectedTopLevel`, or `SubdivisionSelected` guidance.

### `Claims.MinimumDistance`

```yaml
GriefPrevention:
  Claims:
    MinimumDistance: 0
```

Enforces a minimum distance in blocks between top-level claims to prevent claim spam and overcrowding.

- `0` (default): disabled — no minimum distance check.
- When set to a positive integer (e.g. `10`), players cannot create a claim within that many blocks of another player's claim boundary.
- Claim creation is blocked with a denial message identifying the nearby claim owner and the configured distance.
- The conflicting claim's boundary is visualized as a `CONFLICT_ZONE` (visible from afar, especially with `VisualizationGlow: true`).

### `Claims.PvPToggle`

```yaml
GriefPrevention:
  Claims:
    PvPToggle:
      Claim:
        Enabled: false
        Price: 0.0
      Subdivision:
        Enabled: false
        Price: 0.0
        DefaultState: INHERIT
```

Configures per-claim PvP toggling with optional Vault economy integration.

- **`Claim.Enabled`**: Whether players can toggle PvP in top-level claims (default: `false`)
- **`Claim.Price`**: Cost to toggle PvP in top-level claims (requires Vault, default: `0.0`)
- **`Subdivision.Enabled`**: Whether players can toggle PvP in subdivisions (default: `false`)
- **`Subdivision.Price`**: Cost to toggle PvP in subdivisions (requires Vault, default: `0.0`)
- **`Subdivision.DefaultState`**: How new subdivisions inherit PvP state — `INHERIT` (from parent claim) or `DEFAULT` (uses the subdivision's own setting)

See [Key Features › Per-Claim PvP Toggle](Key-Features#per-claim-pvp-toggle) for usage details.

**Bypassing minimum distance with neighbor trust:**

Specific players can be granted neighbor trust to bypass the distance check:

- `/claim trust <player> neighbor` — grants neighbor trust on the claim you're standing in (or all your claims if standing outside).
- `/neighbortrust <player>` (alias: `/distancetrust <player>`) — standalone command for the same purpose.
- `/claim untrust <player>` — revokes manually-granted neighbor trust.
- `/claim distance toggle` — while standing in your own claim (or with manager permission), toggles `allowAllNeighbors` for that claim. When enabled, ALL players can bypass minimum distance checks for that claim. Permission: `griefprevention.toggleclaimdistance`.
- `/claim distance check` — shows the configured minimum distance and lists all nearby claims within range, each visualized with a conflict zone boundary. Permission: `griefprevention.checkclaimdistance`.

**Auto-granted neighbor trust:**

When `MinimumDistance` is set, existing claims that are already too close to each other automatically have their owners added as neighbors to each other's claims. This trust is automatically removed when a claim is abandoned (and no other claims from that owner remain nearby). Auto-granted trust cannot be removed via `/untrust`.

**Trustlist display:**

`/trustlist` shows neighbor-trusted players with a `&d>` (light purple) prefix, and the legend at the bottom includes "Neighbor" when neighbors exist.

**Relevant permissions:**

| Permission | Default | Description |
|---|---|---|
| `griefprevention.neighbortrust` | child of `griefprevention.claims` | Allows use of `/neighbortrust` and `/distancetrust`. |
| `griefprevention.checkclaimdistance` | child of `griefprevention.claims` | Allows use of `/claim distance check`. |
| `griefprevention.toggleclaimdistance` | child of `griefprevention.claims` | Allows use of `/claim distance toggle`. |

All of the above are children of `griefprevention.claims`, so existing servers with `griefprevention.claims: true` (the default) continue to work without changes.

### `Claims.AllowPvPTrust` and `Claims.AllowPvETrust`

```yaml
GriefPrevention:
  Claims:
    AllowPvPTrust: false
    AllowPvETrust: false
```

Opt-in combat trust levels for claims.

- `AllowPvPTrust: true`: enables `/pvptrust` and `/claim trust <player> pvp`. Player-vs-player knockback inside a claim then requires an explicit PvP grant instead of access trust.
- `AllowPvETrust: true`: enables `/pvetrust` and `/claim trust <player> pve`. Knocking back or damaging creatures inside a claim then requires an explicit PvE grant instead of container trust.
- `false` (default): the commands are hidden and the classic access/container trust rules apply.

Grants are kept while a flag is off, so toggling a flag never loses anyone's trust. Changes apply instantly after `/gpreload`.

See [Key Features › PvP and PvE Combat Trust](Key-Features#pvp-and-pve-combat-trust).

### `Claims.Allow3DSubdivisions` and `Claims.Allow3DAdminClaims`

```yaml
GriefPrevention:
  Claims:
    Allow3DSubdivisions: true
    Allow3DAdminClaims: true
```

- `Allow3DSubdivisions: true` (default): players may use `/3dsubdivideclaims` to create height-bounded subdivisions.
- `Allow3DAdminClaims: true` (default): staff with `griefprevention.adminclaims` may use `/3dadminclaims`.

Set either to `false` to keep claims of that kind flat. Both are written to `config.yml` on startup as of v18.3.14;
older installs never generated them and silently used the defaults above.

### `Claims.PreventBlockPlaceClimbing`

Optional protection against using rejected block placements as temporary steps to climb walls in
another player's claim. Available on Bukkit/Paper and Fabric.

```yaml
GriefPrevention:
  Claims:
    PreventBlockPlaceClimbing: false
```

Set this to `true` and run `/gpreload` to enable it. When GP3D denies a colliding or climbable block
placement near a player's feet, it returns the player to a recent position supported by real blocks
or a real climbable. Ladders, vines and other climbables are checked using the block space where
climbing activates, including positions outside their thin collision shapes. This also catches
upward movement arriving after the placement has been rejected. The destination is checked again
before correction; unsupported positions, obstructed spaces and unloaded chunks are not used.

The option defaults to `false`. Ordinary jumping, authorized building, climbing on real ladders,
flying, swimming, vehicle movement and active claim bypass are unaffected. Ordinary gliding is also
unaffected; starting to glide immediately after a rejected climbable does not erase its brief pending
correction. Only GP3D's own denied build permissions trigger this protection. Teleports, respawns
and world changes clear the previous checkpoint.

### `Claims.PreventCushionMount`

```yaml
GriefPrevention:
  Claims:
    PreventCushionMount: false
```

Cushions were added in Minecraft 26.3. Placing and breaking one inside a claim always requires build trust.

- `false` (default): anyone may sit on a cushion, so a claim's furniture stays usable by visitors.
- `true`: sitting on a cushion inside a claim requires access trust.

### `Claims.ProtectStrawBeds`

```yaml
GriefPrevention:
  Claims:
    ProtectStrawBeds: true
```

Straw beds set a spawn point like a bed but break when slept in, and are deliberately absent from the vanilla `beds`
tag, so the usual bed rule does not cover them.

- `true` (default): using a straw bed in a claim requires access trust, the same level beds use.
- `false`: anyone may use them, and they are destroyed on use as in vanilla.

### `ActionBarMessages`

```yaml
GriefPrevention:
  ActionBarMessages:
  - UnprotectedChestWarning
  - ExternalLiquidBoundaryViolation
  - InternalLiquidBoundaryViolation
  - ExternalPistonBoundaryViolation
  - InternalPistonBoundaryViolation
  - NoPistonsOutsideClaims
  - TooDeepToClaim
  - NoEnoughBlocksForChestClaim
```

Message IDs listed here are shown in the action bar instead of chat. Each name must match a key from `messages.yml`;
an unrecognised name simply goes to chat.

The list above is the default, used only when the option is absent or empty. An existing `config.yml` keeps whatever
list it already has, so servers upgrading to v18.4.2 need to add the last three entries by hand — or delete the list
and let it regenerate — to move those warnings out of chat.

### `Claims.MaximumNumberOfClaimsPerPlayer`

```yaml
GriefPrevention:
  Claims:
    MaximumNumberOfClaimsPerPlayer: 0
```

The default number of claims a player may own.

- `0` (default): unlimited.
- A positive number: players at that many claims can't start another until they abandon one.

Per-player and per-rank limits come from the `griefprevention.maxclaims.<amount>` permission, which takes priority over this value, and `griefprevention.overrideclaimcountlimit` removes the limit entirely. See [Administrator's Guide › Claim Count Limits](Administrator-Guide#claim-count-limits).

## Alias File (`alias.yml`)

Located at `plugins/GriefPreventionData/alias.yml`. The important top-level knobs:

```yaml
enabled: true       # master switch for the alias system
standalone: true    # when false, only /claim and /aclaim are registered
```

- **`enabled: false`** disables the alias system entirely. All commands fall back to their internal English names.
- **`standalone: false`** keeps `/claim` and `/aclaim` but removes the per-command standalone aliases (`/trust`, `/abandonclaim`, etc.). Useful when another plugin owns those command names.

Each subcommand block under `commands.claim.subcommands` (and `commands.aclaim.subcommands`) controls:

- Whether the subcommand is enabled.
- What names / aliases it responds to.
- Its permission node.
- Tab-completion argument types.

The file itself carries extensive inline documentation; read it directly for the full schema.

## Upstream Options

All upstream GriefPrevention config options still work. If you are migrating from upstream GP, start there — the values you already have will keep doing what they did before. See [Migration](Migration) for the things that changed.
