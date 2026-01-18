This is the home page of the HardPlus wiki.

# Terms

In this wiki, "player" refers to an authorized online player.  
HardPlus won't work at all by default. You have to assign permissions to each player or group.

> [!WARNING]
> Due to the limitations of how certain modules work, there are some aspects that cannot be "turned off" or "permission-based".  
> Check out these pages for more details.
> * [Wither Skeleton Bow](Wither-Skeleton-Bow)

# Permission & WorldGuard Flag List

| #                       | Permission                         | WorldGuard Flag                    |
|-------------------------|------------------------------------|------------------------------------|
| Cold Damage             | `hardplus.cold-damage`             | `hardplus-cold-damage`             |
| Creeper Charge          | `hardplus.creeper-charge`          | `hardplus-creeper-charge`          |
| Creeper Explode         | `hardplus.creeper-explode`         | `hardplus-creeper-explode`         |
| Damage Critical         | `hardplus.damage-critical`         | `hardplus-damage-critical`         |
| Damage Give             | `hardplus.damage-give`             | `hardplus-damage-give`             |
| Damage Take             | `hardplus.damage-take`             | `hardplus-damage-take`             |
| Dangerous Nether Chest  | `hardplus.dangerous-nether-chest`  | `hardplus-dangerous-nether-chest`  |
| Fast Air                | `hardplus.fast-air`                | `hardplus-fast-air`                |
| Fire Forever            | `hardplus.fire-forever`            | `hardplus-fire-forever`            |
| Hunger Debuff           | `hardplus.hunger-debuff`           | `hardplus-hunger-debuff`           |
| Lava Death              | `hardplus.lava-death`              | `hardplus-lava-death`              |
| Mob Target              | `hardplus.mob-target`              | `hardplus-mob-target`              |
| No Fire Resistance      | `hardplus.no-fire-resistance`      | `hardplus-no-fire-resistance`      |
| No Passive Health Regen | `hardplus.no-passive-health-regen` | `hardplus-no-passive-health-regen` |
| No Sweep                | `hardplus.no-sweep`                | `hardplus-no-sweep`                |
| No Water                | `hardplus.no-water`                | `hardplus-no-water`                |
| Sharp Cut               | `hardplus.sharp-cut`               | `hardplus-sharp-cut`               |
| Uncooked Poison         | `hardplus.uncooked-poison`         | `hardplus-uncooked-poison`         |
| Wither Skeleton Bow     | `hardplus.wither-skeleton-bow`     | `hardplus-wither-skeleton-bow`     |

# Config

With configuration, each module can be turned on/off globally.

* `module.<module name>.enable`: If set to `false`, the module won't work at all. Default is `true`.

Some modules have config keys like `module.<module name>.timer.delay` and `module.<module name>.timer.period`.  
These values are for timers, so do not change them unless you notice a performance impact on your server!

* `module.<module name>.timer.delay`: How long should the timer wait to work after HardPlus is loaded, in ticks.
* `module.<module name>.timer.period`: How often should the timer run, once in given ticks.
