This is the home page of the HardPlus wiki.

# Terms

In this wiki, "player" refers to an authorized online player.<br>
HardPlus won't work at all by default. You have to assign permissions to each player or group.

> [!CAUTION]
> Due to the limitations of how certain modules work, there are some aspects that cannot be "turned off" or "permission-based".  
> Check out these pages for more details.
> * [Wither Skeleton Bow](Wither-Skeleton-Bow)

# Permission & WorldGuard Flag List

Please note that WorldGuard Flag takes precedence over permission. Even if the player doesn't have HardPlus permission, when he enters area where WorldGuard flags are in effect, he will take effect of corresponding HardPlus module.

| #                                                  | Permission                         | WorldGuard Flag                    |
|----------------------------------------------------|------------------------------------|------------------------------------|
| [Cold Damage](cold-damage)                         | `hardplus.cold-damage`             | `hardplus-cold-damage`             |
| [Creeper Charge](creeper-charge)                   | `hardplus.creeper-charge`          | `hardplus-creeper-charge`          |
| [Creeper Explode](creeper-explode)                 | `hardplus.creeper-explode`         | `hardplus-creeper-explode`         |
| [Damage Critical](damage-critical)                 | `hardplus.damage-critical`         | `hardplus-damage-critical`         |
| [Damage Give](damage-give)                         | `hardplus.damage-give`             | `hardplus-damage-give`             |
| [Damage Take](damage-take)                         | `hardplus.damage-take`             | `hardplus-damage-take`             |
| [Dangerous Nether Chest](dangerous-nether-chest)   | `hardplus.dangerous-nether-chest`  | `hardplus-dangerous-nether-chest`  |
| [Fast Air](fast-air)                               | `hardplus.fast-air`                | `hardplus-fast-air`                |
| [Fire Forever](fire-forever)                       | `hardplus.fire-forever`            | `hardplus-fire-forever`            |
| [Hunger Debuff](hunger-debuff)                     | `hardplus.hunger-debuff`           | `hardplus-hunger-debuff`           |
| [Lava Death](lava-death)                           | `hardplus.lava-death`              | `hardplus-lava-death`              |
| [Mob Target](mob-target)                           | `hardplus.mob-target`              | `hardplus-mob-target`              |
| [No Fire Resistance](no-fire-resistance)           | `hardplus.no-fire-resistance`      | `hardplus-no-fire-resistance`      |
| [No Passive Health Regen](no-passive-health-regen) | `hardplus.no-passive-health-regen` | `hardplus-no-passive-health-regen` |
| [No Sweep](no-sweep)                               | `hardplus.no-sweep`                | `hardplus-no-sweep`                |
| [No Water](no-water)                               | `hardplus.no-water`                | `hardplus-no-water`                |
| [Sharp Cut](sharp-cut)                             | `hardplus.sharp-cut`               | `hardplus-sharp-cut`               |
| [Uncooked Poison](uncooked-poison)                 | `hardplus.uncooked-poison`         | `hardplus-uncooked-poison`         |
| [Wither Skeleton Bow](wither-skeleton-bow)         | `hardplus.wither-skeleton-bow`     | `hardplus-wither-skeleton-bow`     |

# Config

With configuration, each module can be turned on/off globally.

* `module.<module name>.enable`: If set to `false`, the module won't work at all. Default is `true`.

Some modules have config keys like `module.<module name>.timer.delay` and `module.<module name>.timer.period`.<br>
These values are for timers, so do not change them unless you notice a performance impact on your server!

* `module.<module name>.timer.delay`: How long should the timer wait to work after HardPlus is loaded, in ticks.
* `module.<module name>.timer.period`: How often should the timer run, once in given ticks.
