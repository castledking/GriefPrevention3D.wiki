# Commands

> **Note on the unified `/claim` handler.** GriefPrevention3D ships a unified command surface configured in `plugins/GriefPreventionData/alias.yml`. With it enabled (the default), most commands on this page can also be invoked as `/claim <subcommand>` — for example `/claim trust <player>`, `/claim abandon`, `/claim explosions`. This page documents the **standalone** commands only, since they stay the canonical names. See [Key Features › Unified Command Handler](Key-Features#unified-command-handler) for how the unified form maps onto these standalone commands.

All permissions below start with `griefprevention.`. For example, "restorenature" is `griefprevention.restorenature`. See [Permissions](Permissions) for the full list.

## Player Commands

| Command | Description | Alias | Perm |
|---|---|---|---|
| `/AbandonClaim` | Deletes the claim you're standing in (or selected). | | abandonclaim |
| `/AbandonTopLevelClaim` | Deletes a claim and all its subdivisions. | | abandontoplevelclaim |
| `/AbandonAllClaims` | Deletes all of your claims. | | abandonallclaims |
| `/ClaimExplosions` | Toggles if explosions are allowed in the claim. | `/claimexplosion` | claimexplosions |
| `/WitherExplosions` | Toggles if wither explosions may damage blocks in the claim. | `/witherexplosion` | witherexplosions |
| `/ClaimPvp` | Toggles if PvP is enabled in the claim. | | claims |
| `/Trust` | Gives another player permission to build in your claim. Type `neighbor` grants neighbor trust (bypasses minimum distance). | `/tr` | trust |
| `/UnTrust` | Revokes any permissions granted to a player in your claim. | `/ut` | untrust |
| `/AccessTrust` | Gives a player permission to use your buttons, levers, and beds. | `/at` | accesstrust |
| `/ContainerTrust` | Gives a player permission to use buttons, levers, beds, crafting gear, containers, and animals. | `/ct` | containertrust |
| `/ManageTrust` | Grants a player manager trust, letting them `/trust` and `/untrust` others in your claim. | `/mt` | managetrust |
| `/NeighborTrust` | Grants a player neighbor trust, allowing them to bypass minimum distance checks for your claims. | `/distancetrust` | neighbortrust |
| `/PvPTrust` | Grants a player permission to fight players in your claim. Requires `AllowPvPTrust: true`. Also `/claim trust <player> pvp`. | | pvptrust |
| `/PvETrust` | Grants a player permission to fight animals in your claim. Requires `AllowPvETrust: true`. Also `/claim trust <player> pve`. | | pvetrust |
| `/TrustList` | Lists the permissions for the claim you're standing in (or selected). Shows inherited permissions and neighbor trust. | | claims |
| `/SubdivideClaims` | Switches your shovel to subdivision mode. | `/sc`, `/subdivideclaim` | subdivideclaims |
| `/3DSubdivideClaims` | Switches your shovel to 3D subdivision mode (Y-bounded subclaims). | `/3dsubdivideclaim`, `/3dsc`, `/sc3d` | 3dsubdivideclaims |
| `/ShapedClaims` | Switches your shovel to shaped-claim mode (orthogonal polygon claims and cuts). Requires `AllowShapedClaims: true`. | `/shapedclaim` | shapedclaims |
| `/ShapedSubdivideClaims` | Switches your shovel to shaped subdivision mode (orthogonal polygon subdivisions). Requires `AllowShapedSubClaims: true`. | `/ssc`, `/shapedsubdivideclaim`, `/shapedsubdivide` | shapedsubdivideclaims |
| `/RestrictSubclaim` | Restricts a subclaim so it inherits no permissions from the parent. If run in a top-level claim, restricts all its subdivisions at once. | `/rsc` | restrictsubclaim |
| `/BasicClaims` | Puts your shovel back in basic claims mode. | `/bc` | basicclaims |
| `/ExtendClaim` | Resizes the claim you're standing in (or selected) by pushing its boundary in the direction you're facing. | `/expandclaim`, `/resizeclaim` | extendclaim |
| `/MergeClaims` | Merges two of your claims into a single larger claim. Run once in the first claim, then again in the second. Can also right-click with golden shovel to finish. | `/mergeclaim` | mergeclaims |
| `/ClaimDistanceCheck` | Shows the configured minimum distance between claims and lists nearby claims. | `/checkclaimdistance` | checkclaimdistance |
| `/ClaimDistanceToggle` | Toggles whether all players can bypass minimum distance checks for the claim you're standing in. | `/toggleclaimdistance` | toggleclaimdistance |
| `/BuyClaimBlocks` | Converts server currency to claim blocks. | `/buyclaim` | buysellclaimblocks |
| `/SellClaimBlocks` | Converts claim blocks to server currency. | | buysellclaimblocks |
| `/GivePet` | Gives away a tamed animal. | | givepet |
| `/ClaimsList` | Lists your claims and claim-block totals. | `/claimlist`, `/listclaims` | claimslist |
| `/IgnorePlayer` | Ignores a player's chat messages. | `/ignore` | ignore |
| `/UnIgnorePlayer` | Un-ignores a player's chat messages. | `/unignore` | ignore |
| `/IgnoredPlayerList` | Lists all players currently ignored. | `/ignores`, `/ignored`, `/ignorelist`, `/ignoredlist`, `/listignores`, `/listignored`, `/ignoring` | ignore |
| `/Trapped` | Gets you out of a claim you're stuck inside. | | trapped |
| `/UnlockDrops` | Allows other players to pick up items you dropped when you died. | | unlockdrops |
| `/CheckClaimExpiry` | View claim expiration details for a player. | | checkclaimexpiry |

## Admin Commands

| Command                      | Description                                                                               | Alias                                                    | Perm                    |
| ---------------------------- | ----------------------------------------------------------------------------------------- | -------------------------------------------------------- | ----------------------- |
| `/AdminClaims`               | Switches the shovel tool to administrative claims mode.                                   | `/ac`                                                    | adminclaims             |
| `/3DAdminClaims`             | Switches the shovel to 3D admin claim mode (height-bounded, exact Y coordinates).         | `/adminclaim3d`, `/adminclaims3d`, `/3dadminclaim`       | adminclaims             |
| `/BasicClaims`               | Returns the shovel to basic claims mode.                                                  | `/bc`                                                    | claims                  |
| `/AdminClaimsList`           | Lists all administrative claims.                                                          |                                                          | adminclaims             |
| `/DeleteAllAdminClaims`      | Deletes all administrative claims. (Console only.)                                        |                                                          | adminclaims             |
| `/TransferClaim`             | Converts an administrative claim to a private claim.                                      | `/giveclaim`                                             | transferclaim           |
| `/aclaim transferplayer`     | Moves every claim, trust entry and claim block from one player to another: `/aclaim transferplayer <from> <to> [confirm]`. Shows what would move until you add `confirm`. Works from the console. |                                                          | transferplayer          |
| `/MakeAdmin`                 | Converts the basic claim you're standing in to an administrative claim.                   |                                                          | adminclaims.convert     |
| `/MakeBasic`                 | Converts the administrative claim you're standing in to a basic claim you own.            |                                                          | adminclaims.convert     |
| `/PermissionTrust`           | Grants trust to everyone holding a permission node: `/permissiontrust <permission> <access\|container\|build\|manage>`. | `/pt`                                                    | permissiontrust         |
| `/IgnoreClaims`              | Toggles ignore-claims mode for admin overrides.                                           | `/ic`                                                    | ignoreclaims            |
| `/DeleteClaim`               | Deletes the claim you're standing in, even if it's not yours.                             |                                                          | deleteclaims            |
| `/DeleteAllClaims`           | Deletes all of another player's claims.                                                   |                                                          | deleteclaims            |
| `/DeleteClaimsInWorld`       | Deletes all claims in a world. (Console only.)                                            | `/deleteallclaimsinworld`, `/clearclaimsinworld`         | deleteclaimsinworld     |
| `/DeleteUserClaimsInWorld`   | Deletes all non-admin claims in a world. (Console only.)                                  | `/deletealluserclaimsinworld`, `/clearuserclaimsinworld` | deleteclaimsinworld     |
| `/AdjustBonusClaimBlocks`    | Adds or subtracts bonus claim blocks for a player, or a group using `[bracketed]` syntax. | `/acb`                                                   | adjustclaimblocks       |
| `/AdjustBonusClaimBlocksAll` | Adds or subtracts bonus claim blocks for all online players.                              | `/acball`                                                | adjustclaimblocks       |
| `/SetAccruedClaimBlocks`     | Updates a player's accrued claim-block total.                                             | `/scb`                                                   | adjustclaimblocks       |
| `/RestoreNature`             | Switches the shovel tool to restoration mode.                                             | `/rn`                                                    | restorenature           |
| `/RestoreNatureAggressive`   | Switches the shovel to aggressive restoration mode.                                       | `/rna`                                                   | restorenatureaggressive |
| `/RestoreNatureFill`         | Switches the shovel to fill mode.                                                         | `/rnf`                                                   | restorenatureaggressive |
| `/SoftMute`                  | Toggles whether a player's messages reach only other soft-muted players.                  |                                                          | softmute                |
| `/Separate`                  | Forces two players to ignore each other in chat.                                          |                                                          | separate                |
| `/UnSeparate`                | Reverses `/separate`.                                                                     |                                                          | separate                |
| `/GPReload`                  | Reloads GriefPrevention's configuration settings.                                         |                                                          | reload                  |
| `/GPDebug`                   | Toggles debug mode.                                                                       |                                                          | debug                   |
| `/ClaimsList <player>`       | Lists information about another player's claim blocks and claims.                         |                                                          | claimslistother         |
| `/ClaimBook`                 | Gives a player the "How to Claim Land" manual.                                            |                                                          | claimbook               |
| `/UnlockDrops <player>`      | Unlocks drops for another player.                                                         |                                                          | unlockothersdrops       |

## Notes

- **`/3dadminclaims`** (and its alias `/aclaim mode admin3d`) is a GP3D addition. It uses the existing `griefprevention.adminclaims` permission. See [Administrator's Guide › 3D Administrative Claims](Administrator-Guide#3d-administrative-claims).
- **`/makeadmin` and `/makebasic`** are GP3D additions. They require `griefprevention.adminclaims.convert` (default `op`). Use them to move an existing claim between the "basic player-owned" and "administrative" pools without losing trust data. Run against a **selected subdivision** (right-click one of its corners with the golden shovel first) they instead flag that subdivision as staff-administered, or hand it back. See [Administrator's Guide › Converting Claims](Administrator-Guide#converting-claims-between-admin-and-basic).
- **`/witherexplosions`** is a GP3D addition. It is gated by `griefprevention.witherexplosions` (default `true`).
- **`/3dsubdivideclaims`, `/shapedclaims`, `/shapedsubdivideclaims`**, and the shaped-mode variants are GP3D additions. Shaped-mode commands hide themselves when `AllowShapedClaims: false`; `/shapedsubdivideclaims` hides itself when `AllowShapedSubClaims: false`.
- **`/pvptrust` and `/pvetrust`** are GP3D additions. They hide themselves unless `AllowPvPTrust` / `AllowPvETrust` is `true`. See [Key Features › PvP and PvE Combat Trust](Key-Features#pvp-and-pve-combat-trust).
- **`/managetrust` vs `/permissiontrust`**: `/managetrust <player>` grants manager trust. `/permissiontrust` grants trust to everyone holding a permission node and is staff-only (`griefprevention.permissiontrust`, default `false`).
- **`/extendclaim`** has aliases `/expandclaim` and `/resizeclaim`. When a shaped claim has a shift-click segment marker, `/expandclaim` operates on that segmented subsection instead of the whole side.
- **Selected-claim commands**: if you just resized a claim, most of the "claim-local" commands above (`/trust`, `/trustlist`, `/abandonclaim`, `/claimexplosions`, `/witherexplosions`) run against the **selected claim** even after you walk out of it. See [Key Features › Claim Selection](Key-Features#claim-selection).
