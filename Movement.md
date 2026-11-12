`Dashes` moves a caster over a few ticks. `Teleports` moves an entity in one jump. Both run on the server.

## Dashes

Each tick a dash sets the caster's motion (synced to players) and cancels fall damage, then stops the caster at the end. `start()` takes the first step immediately and returns the `Scheduler` task. A caster has one dash at a time, so a new one interrupts the old. `Dashes.cancel(caster)` stops a dash and `Dashes.dashing(caster)` checks for one.

```java
public final class ExampleLunge {
    public static void lunge(LivingEntity caster) {
        Vec3 velocity = BodyPoints.flatLook(caster).scale(0.9);
        Dashes.along(caster, velocity, 6)
                .onHit(Targets.Relation.NON_ALLIES, hit -> hit.hurt(caster.damageSources().mobAttack(caster), 4))
                .start();
    }

    public static boolean pounce(LivingEntity caster) {
        LivingEntity target = Targets.lookedAt(caster, 12, Targets.Relation.NON_ALLIES);
        if (target == null) return false;
        Dashes.to(caster, target, 1.2, 20)
                .onContact(hit -> {
                    if (hit.hurt(caster.damageSources().mobAttack(caster), 8)) {
                        Knockback.away(hit, caster.position(), 0.8, 0.3);
                    }
                })
                .start();
        return true;
    }

    private ExampleLunge() {
    }
}
```
| Call | Does |
|---|---|
| `Dashes.along(caster, velocity, ticks)` | along `velocity` (blocks per tick) for `ticks`. With no y component gravity still applies, so the caster runs along the ground |
| `Dashes.to(caster, target, speed, maxTicks)` | straight at `target` for at most `maxTicks`. Stops on contact or if the target is gone |
| `onHit(relation, target -> ...)` | once for each matching entity the dash passes through |
| `onContact(target -> ...)` | `to` only: when the caster reaches the target |
| `onFinish(caster -> ...)` | when the dash ends normally. Not when interrupted |
| `onEnd((caster, end) -> ...)` | however it ends, with `DONE`, `CONTACT`, `TARGET_GONE`, `WALL` or `INTERRUPTED` |
| `stopAtWalls()` | ends the dash when the caster hits a block |

```java
caster.setInvulnerable(true);
Dashes.along(caster, BodyPoints.flatLook(caster).scale(0.9), 8)
        .stopAtWalls()
        .onEnd((dasher, end) -> dasher.setInvulnerable(false))
        .start();
```

## Teleports

Every teleport posts `Teleports.MoveTeleport`, an `EntityTeleportEvent`, so listeners can change the target or cancel it. `Teleports.to(entity, target)` and `Teleports.blink(entity, distance)` set one up and `go()` runs it, returning where the entity landed or empty if refused. Riders are dismounted first.

### Exact or safe

`to(...).go()` lands exactly at the target, even inside a wall. `safe()` looks for the nearest spot the entity fits in, with ground below and no fluid or `dicelib:unsafe_to_land` blocks. The tag covers fire, lava, magma, cactus, berry bushes, wither roses, powder snow, cobwebs and portals.

```java
Teleports.to(caster, marked)
        .safe(4, 3)
        .orAnyway()
        .facingToward(target.getEyePosition())
        .go();

// straight down onto the ground below a point
Optional<Vec3> landed = Teleports.to(caster, point).safe(0, 8).go();
```
| Call | Does |
|---|---|
| `safe()` | nearest safe spot within `SAFE_SPREAD` (3) horizontally and `SAFE_REACH` (4) vertically. Refused if none |
| `safe(spread, reach)` | the same with custom sizes. Spread 0 only searches vertically |
| `orAnyway()` | with `safe`: use the exact spot if no safe one is found |
| `in(level)` | `to` only: teleport to another level |
| `facing(yaw, pitch)`, `facingToward(point)` | rotation on arrival. Otherwise it keeps its rotation |
| `stop()` | clears motion on arrival |
| `fx(depart, arrive, fallback)` | effects at both ends ([Effects and Animations](Effects-and-Animations)). Either id may be null |
| `trail(id, fallback)` | a line effect between both ends |
| `sound(sound, volume, pitch)` | played at both ends |
| `preview()` | where it would land, without moving or posting the event |
| `go()` | teleports and returns where it landed |

### Blinks

`blink(entity, distance)` jumps up to `distance` blocks where the entity looks. It stops at the first wall and lands at the farthest visible safe spot. Blinks are safe by default and follow the ground over steps and drops.

| Call | Does |
|---|---|
| `flat()` | ignores the look's pitch |
| `direction(vector)` | any direction instead of the look |
| `throughBlocks()` | walls don't stop it |
| `anywhere()` | lands at the far end, safe or not |
| `atLeast(blocks)` | refused if it can't go that far (default 1) |
| `safe(spread, reach)`, `orAnyway()` and the rest | as for `to` |

### Other teleports

```java
public final class ExampleShadowStep {
    public static boolean step(LivingEntity caster) {
        return Teleports.blink(caster, 8)
                .flat()
                .throughBlocks()
                .stop()
                .trail(MyMod.id("streak"), Fx.Fallback.line(ParticleTypes.SMOKE))
                .sound(SoundEvents.ENDERMAN_TELEPORT, 0.8f, 1.4f)
                .go()
                .isPresent();
    }

    public static boolean ambush(LivingEntity caster) {
        LivingEntity target = Targets.lookedAt(caster, 16, Targets.Relation.NON_ALLIES);
        if (target == null) return false;
        return Teleports.behind(caster, target, 1.5)
                .fx(null, MyMod.id("ambush"), Fx.Fallback.burst(ParticleTypes.SMOKE, 0.4f, 12))
                .go().isPresent();
    }

    public static boolean swap(LivingEntity caster) {
        LivingEntity target = Targets.lookedAt(caster, 16, Targets.Relation.NON_ALLIES);
        return target != null && Teleports.swap(caster, target);
    }

    private ExampleShadowStep() {
    }
}
```
| Call | Does |
|---|---|
| `Teleports.behind(entity, target, distance)` | a `to` behind the target, facing it, safe within 1 block |
| `Teleports.toLookedAt(entity, range)` | a `to` onto whatever the entity looks at, safe within 1 block |
| `Teleports.swap(a, b)` | swaps two entities. If either event is cancelled, neither moves and it returns false |
| `Teleports.teleport(entity, target)` | shorthand for `to(entity, target).go()` |
| `Teleports.toSpawn(player)` | to the player's respawn point without using an anchor charge. Posts no event |
| `Teleports.isSafe(entity, level, feet)` | whether the entity could stand there |
| `Teleports.findSafe(entity, level, near, spread, reach)` | the same search `safe` uses |
| `Teleports.randomSafeSpot(entity, centre, min, max)` | a random safe spot `min` to `max` blocks away |
| `Teleports.standableNear(level, pos)` | a spot with ground and two blocks of headroom within 3 blocks vertically |
