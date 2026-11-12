`Hits` deals damage and tracks where it came from. `Shots` fires projectiles that hit through it. Both run on the server.

## Hits

A hit's source can be the caster or anything they own, like a projectile, prop or summon. The living entity behind the source becomes the attacker, so a floating sword's hit counts as its owner's and the owner gets the kill. Damage goes through vanilla's `hurt`, so armour, enchantments, hurt time and damage events all apply.

```java
Hits.of(caster, target, 6)
        .knockback(0.8, 0.3)
        .fx(MyMod.id("slash"), Fx.Fallback.burst(ParticleTypes.CRIT, 0.4f, 8))
        .hit();

// the sword's owner is the attacker
Hits.of(sword, target, 4).type(DamageTypes.MAGIC).hit();
```

| Call | Does |
|---|---|
| `Hits.of(source, target, amount)` | a hit to set up, then `hit()` |
| `Hits.hit(source, target, amount)` | the same in one call |
| `times(multiplier)` | scales the amount |
| `type(damageType)` | the damage type. Defaults to player attack, mob attack, or magic when there's no attacker |
| `throughHurtTime()` | lands even during the target's hurt time |
| `knockback(back, up)` | a shove away from the source when it lands, on top of vanilla's |
| `fx(id, fallback)`, `sound(sound, volume, pitch)` | played on the target when it lands |
| `onHit(dealt -> ...)` | runs with what the target lost |
| `hit()` | returns what the target lost in health and absorption. 0 if cancelled, blocked or in hurt time |

## Events

Posted on `NeoForge.EVENT_BUS`, and only for hits made through `Hits`.

| Event | When |
|---|---|
| `Hits.HitEvent.Hit` | before damage. Cancellable, and `setAmount` changes the amount |
| `Hits.HitEvent.Landed` | after, with what the target lost. Not posted if the hit didn't land |

`getEntity()` is the target, `getSource()` the entity the hit came from, and `getAttacker()` the living entity behind it.

```java
// a quarter of the damage dealt comes back as health
@SubscribeEvent
static void onLanded(Hits.HitEvent.Landed event) {
    if (event.getAttacker() instanceof Player player && wearsLeechRing(player)) {
        Heals.heal(player, player, event.getAmount() / 4);
    }
}
```

## Shots

A shot is a projectile with no model that flies straight, arcs or homes. Players see its trail. It hits by its owner's relations ([Targeting](Targeting)) and deals damage through `Hits`.

```java
Shots.from(caster, BodyPoints.hand(caster, true), caster.getLookAngle().scale(1.5))
        .range(24)
        .pierce(2)
        .damage(5)
        .trail(MyMod.id("bolt"), Fx.Fallback.line(ParticleTypes.ELECTRIC_SPARK))
        .onEnd((shot, end) -> Fx.at(level, MyMod.id("burst"), shot.position(), 1, Fx.Fallback.burst(ParticleTypes.CRIT, 0.4f, 12)))
        .fire();

// a homing missile
Shots.from(caster, BodyPoints.chest(caster), new Vec3(0, 0.5, 0))
        .homing(target, 12)
        .life(100)
        .damage(8)
        .fire();
```

| Call | Does |
|---|---|
| `Shots.from(owner, from, velocity)` | a shot flying `velocity` blocks per tick. `Shots.from(level, null, from, velocity)` has no owner and hits anyone |
| `range(blocks)`, `life(ticks)` | max distance (32) and max lifetime (200) |
| `gravity(perTick)` | makes it arc. An arrow uses 0.05 |
| `homing(target, degreesPerTick)` | turns toward the target, keeping its speed |
| `width(blocks)` | how close it must pass a hitbox to hit (0.25) |
| `pierce(count)` | how many entities it passes through (0) |
| `relation(relation)` | who it hits, seen from its owner (`NON_ALLIES`). Never the owner |
| `throughBlocks()` | ignores blocks |
| `damage(amount)` | damage to each entity hit |
| `trail(id, fallback)`, `trail(id, fallback, every)` | a line effect along its path, every tick or every `every` ticks |
| `onHit((shot, target) -> ...)` | per entity hit, after damage |
| `onBlock((shot, blockHit) -> ...)` | when a block stops it |
| `onTick(shot -> ...)` | every tick, after moving |
| `onEnd((shot, end) -> ...)` | once when it ends, with the shot still in place |
| `fire()` | spawns it |

`Shots.End` is `RANGE`, `EXPIRED`, `BLOCK`, `HIT` (out of pierce) or `STOPPED` (`shot.stop()`). `shot.velocity(vector)` redirects it. Shots aren't saved.
