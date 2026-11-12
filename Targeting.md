`Targets` finds the entities an ability reaches, filtered to allies, enemies or both. The caster can be a player or a mob.

## Eye line

| Method | Returns |
|---|---|
| `eyeLine(caster, range)` | a `HitResult`: the nearest entity on the eye line (`EntityHitResult`), else the block that stops the line (`BlockHitResult`), else a miss |
| `lookedAt(caster, range, relation)` | the living entity looked at, when alive and of the relation, otherwise null |

The ray stops at the first block with a collision shape (fluids don't count) and skips spectators, the caster and unpickable entities.

```java
// an enemy in front of the caster within 16 blocks
LivingEntity enemy = Targets.lookedAt(caster, 16, Targets.Relation.NON_ALLIES);
if (enemy != null) enemy.hurt(caster.damageSources().mobAttack(caster), 5f);
```
## Areas

| Method | Returns |
|---|---|
| `inBox(origin, box, relation)` | living entities inside an `AABB`, not counting the origin |
| `around(origin, radius, relation)` | living entities within `radius` blocks of the origin's position |
| `around(origin, point, radius, relation)` | living entities whose feet are within `radius` of a point, the relation seen from `origin`. Never the origin |
| `touching(origin, point, radius, relation)`, `touching(level, point, radius, predicate)` | the same two searches by the hitbox instead of the feet: anyone whose hitbox comes within `radius` of the point, so a big mob whose side is in reach counts |
| `around(level, point, radius, predicate)` | every living entity within `radius` of a point that the predicate lets through, for searches with no caster |
| `cylinder(origin, base, radius, height, relation)` | everyone standing in an upright cylinder: `radius` around `base` along the ground, from `base` up `height` blocks |
| `projectilesAround(origin, point, radius, relation)` | projectiles in flight near a point, judged by who shot them. `NON_ALLIES` are those fired by anyone not allied with `origin`, and those with no shooter |
| `nearest(list, from)`, `nearest(list, from, count)` | the nearest of a list, or the `count` nearest in order |
| `byDistance(list, from)` | a copy of a list, nearest first |
| `isAlly(a, b)` | true for the same entity, when either side considers the other allied, when their owners are allied, or when an `allyRule` says so |
| `matches(origin, other, relation)` | the relation check alone |
| `targetable(entity)` | whether an ability can pick the entity at all: alive, not a spectator, not in the `dicelib:untargetable` tag |
| `allyRule(rule)` | adds a way for two entities to be allies. Register once at startup |

`Relation` is `ALLIES`, `NON_ALLIES` or `ANY`. Allies are checked with vanilla's `isAlliedTo` both ways, and again for each side's owner (a projectile's shooter, a summon's caster), so two summons of one caster are allies.

For your own party system, add a rule:

```java
Targets.allyRule((a, b) -> a instanceof Player x && b instanceof Player y && Parties.same(x, y));
```

Every search skips entities that aren't `targetable`. The `dicelib:untargetable` entity type tag starts with armour stands and DiceLib's entity copies.

```java
// every non-ally within 5 blocks takes 4 damage
for (LivingEntity target : Targets.around(caster, 5, Targets.Relation.NON_ALLIES)) {
    target.hurt(caster.damageSources().mobAttack(caster), 4f);
}
```
## Lines, cones and chains

| Method | Returns |
|---|---|
| `line(caster, range, width, relation)` | everyone the eye line passes within `width` blocks of, nearest first, up to the first block in the way |
| `cone(caster, range, angle, relation)` | everyone within `range` the caster can see, within `angle / 2` degrees of where it looks (`angle` is the full width) |
| `chain(caster, first, count, hop, relation)` | `first`, then the nearest not-yet-hit entity within `hop` blocks of the last one, `count` total. The caster is never included |
| `chain(caster, first, count, hop, relation, also)` | the same, hopping only to those the predicate `also` lets through |
| `segment(origin, from, to, width, relation)` | everyone within `width` blocks of the segment from `from` to `to`, nearest to `from` first. Blocks don't stop it |
| `blockStop(origin, from, to)` | where that segment hits its first block, or `to` |

`segment` and `blockStop` are for beams that don't start at the caster's eyes.

```java
// a beam from 20 blocks up, straight down to the ground where the caster looks
Vec3 spot = Targets.eyeLine(caster, 24).getLocation();
Vec3 sky = spot.add(0, 20, 0);
Vec3 ground = Targets.blockStop(caster, sky, spot.add(0, -20, 0));
for (LivingEntity target : Targets.segment(caster, sky, ground, 0.5, Targets.Relation.NON_ALLIES)) {
    target.hurt(caster.damageSources().mobAttack(caster), 5f);
}
```
```java
// a ricochet between up to 4 enemies within 6 blocks of each other
LivingEntity first = Targets.lookedAt(caster, 32, Targets.Relation.NON_ALLIES);
if (first != null) {
    for (LivingEntity target : Targets.chain(caster, first, 4, 6, Targets.Relation.NON_ALLIES)) {
        target.hurt(caster.damageSources().mobAttack(caster), 4f);
    }
}
```
For any other shape, filter the result of `inBox`.

## Control

`Control` takes over any `Mob` for a while. It doesn't use vanilla taming, so the mob goes back to normal when control ends.

```java
// the zombie fights for the caster for 30 seconds
if (!Control.of(caster, zombie).life(600).start()) {
    // it can't be controlled, or another mod refused
}
```

| Call | Does |
|---|---|
| `Control.of(owner, mob)` | control to set up, then `start()`. `start()` returns false when it is refused |
| `life(ticks)` | how long it lasts (600 by default) |
| `allowBosses()` | lets it work on bosses |
| `onEnd((mob, end) -> ...)` | runs when it ends, with `EXPIRED`, `RELEASED`, `REPLACED` or `GONE` (the mob died or was removed). Not kept through a restart |
| `Control.release(mob)` | ends it now |
| `Control.isControlled(mob)`, `owner(mob)`, `remaining(mob)` | whether it is controlled, by whom, and for how many more ticks |
| `Control.controlledBy(owner)` | the loaded mobs in the owner's level that it controls |
| `Control.canControl(owner, mob, bosses)` | whether `start()` would accept the mob |

Control is refused for mobs in the `c:bosses` tag (unless `allowBosses()`), mobs in the `dicelib:no_tame` entity type tag, and mobs with the `noTame` scoreboard tag. Nothing bypasses the last two.

A controlled mob won't target its controller or the controller's allies. It joins the controller's fights and follows the controller when idle, and `Targets.isAlly` counts it as the controller's ally. Brain-driven mobs like piglins and wardens stop attacking the controller but may not join its fights.

Control is saved with the mob. `Control.ControlEvent.Start` fires first and can be cancelled. `Control.ControlEvent.End` fires afterwards with the reason.
