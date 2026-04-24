# Permissions

All permissions start with `griefprevention.` unless noted. Defaults match `plugin.yml`.

## Player Permissions (default: `true`)

| Permission | Default | Description |
|---|---|---|
| `griefprevention.claims` | `true` | Required for claim-related slash commands. |
| `griefprevention.createclaims` | `true` | Allows players to create claims with the shovel. |
| `griefprevention.abandonallclaims` | `true` | Allows `/abandonallclaims`. |
| `griefprevention.buysellclaimblocks` | `true` | Allows `/buyclaimblocks` and `/sellclaimblocks`. |
| `griefprevention.trapped` | `true` | Allows `/trapped`. |
| `griefprevention.givepet` | `true` | Allows `/givepet`. |
| `griefprevention.unlockdrops` | `true` | Allows `/unlockdrops`. |
| `griefprevention.ignore` | `true` | Allows `/ignore`, `/unignore`, and `/ignorelist`. |
| `griefprevention.witherexplosions` | `true` | Allows `/witherexplosions` (**GP3D addition**). |

## Admin Permissions (default: `op`)

| Permission | Default | Description |
|---|---|---|
| `griefprevention.adminclaims` | `op` | Create, delete, and build in administrative claims. |
| `griefprevention.adminclaims.convert` | `op` | **GP3D addition.** Use `/makeadmin` and `/makebasic` to convert claims between basic and admin ownership. |
| `griefprevention.claimslistother` | `op` | Access `/claimslist <player>` for other players. |
| `griefprevention.ignoreclaims` | `op` | Allows `/ignoreclaims` admin override mode. |
| `griefprevention.deleteclaims` | `op` | Delete and resize other players' claims. |
| `griefprevention.deleteclaimsinworld` | `op` | Allows `/deleteclaimsinworld` and `/deleteuserclaimsinworld`. |
| `griefprevention.transferclaim` | `op` | Allows `/transferclaim`. |
| `griefprevention.adjustclaimblocks` | `op` | Adjust bonus claim blocks, set accrued blocks. |
| `griefprevention.restorenature` | `op` | Allows `/restorenature`. |
| `griefprevention.restorenatureaggressive` | `op` | Allows `/restorenatureaggressive` and `/restorenaturefill`. |
| `griefprevention.softmute` | `op` | Allows `/softmute`. |
| `griefprevention.separate` | `op` | Allows `/separate` and `/unseparate`. |
| `griefprevention.claimbook` | `op` | Allows `/claimbook`. |
| `griefprevention.unlockothersdrops` | `op` | Allows `/unlockdrops <player>`. |
| `griefprevention.reload` | `op` | Allows `/gpreload`. |
| `griefprevention.visualizenearbyclaims` | `op` | Shift+right-click with the investigation tool to see all nearby claims. |
| `griefprevention.seeclaimsize` | `op` | See another player's claim size with the investigation tool. |
| `griefprevention.seeinactivity` | `op` | See how long a claim owner has been offline via the investigation tool. |
| `griefprevention.overrideclaimcountlimit` | `op` | Bypass the total claim-count limit. |
| `griefprevention.spam` | `op` | Bypass spam protection. |
| `griefprevention.lava` | `op` | Place lava where they have build permission (still not near other players). |
| `griefprevention.notignorable` | `op` | Cannot be ignored via `/ignore`. |

## Eavesdrop Permissions

GP3D splits the single upstream `griefprevention.eavesdrop` permission into finer-grained nodes. All default `op`.

| Permission | Default | Description |
|---|---|---|
| `griefprevention.eavesdrop` | `op` | Blanket / legacy permission — grants PM and softmute eavesdropping. |
| `griefprevention.eavesdrop.pm` | `op` | **GP3D addition.** See private (`/tell`-style) messages only. |
| `griefprevention.eavesdrop.softmute` | `op` | **GP3D addition.** See soft-muted messages only. |
| `griefprevention.eavesdrop.signs` | `op` | See newly-placed signs as chat messages. |
| `griefprevention.eavesdrop.immune` | `op` | Exempt from being eavesdropped (for staff who need privacy). |
| `griefprevention.eavesdropimmune` | `op` | Legacy alias for the above — players with this can't have their PMs eavesdropped. |

## Other / Feature Permissions

| Permission | Default | Description |
|---|---|---|
| `griefprevention.checkclaimexpiry` | `false` | Allows `/checkclaimexpiry`. |
| `griefprevention.premovementchat` | `false` | Chat before moving (bypasses anti-bot delay). |
| `griefprevention.extendclaim.toolbypass` | `false` | Use `/extendclaim` without holding the modification tool. |
| `griefprevention.deathblow` | — | Bundled in `griefprevention.admin.*`. |

## Permission Bundle

`griefprevention.admin.*` is a convenience node that grants the full admin bundle:

- `griefprevention.ignoreclaims`
- `griefprevention.adminclaims`
- `griefprevention.adminclaims.convert`
- `griefprevention.adjustclaimblocks`
- `griefprevention.deleteclaims`
- `griefprevention.spam`
- `griefprevention.lava`
- `griefprevention.eavesdrop`
- `griefprevention.deathblow`
- `griefprevention.softmute`
- `griefprevention.reload`
- `griefprevention.visualizenearbyclaims`
- `griefprevention.overrideclaimcountlimit`
- `griefprevention.transferclaim`
- `griefprevention.claimslistother`
- `griefprevention.separate`
- `griefprevention.eavesdrop.signs`
- `griefprevention.eavesdrop.pm`
- `griefprevention.eavesdrop.softmute`
- `griefprevention.eavesdrop.immune`
- `griefprevention.claimbook`
- `griefprevention.notignorable`
- `griefprevention.seeinactivity`
- `griefprevention.deleteclaimsinworld`
- `griefprevention.unlockothersdrops`
- `griefprevention.seeclaimsize`
- `griefprevention.restorenature`
- `griefprevention.restorenatureaggressive`

Grant this to senior staff who need everything. Use the narrower nodes for junior staff with scoped responsibilities.
