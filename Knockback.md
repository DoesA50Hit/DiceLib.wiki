`Knockback` shoves, pulls and leashes. Pushes scale with knockback resistance and are synced to players. `away`, `toward`, `along` and `push` post `LivingKnockBackEvent`. `pull` and `leash` don't.

| Call | Does |
|---|---|
| `Knockback.away(target, from, back, up)` | away from `from` along the ground by `back`, and up by `up` (roughly blocks per tick) |
| `Knockback.toward(target, to, strength, up)` | toward `to`, which pulls the target in |
| `Knockback.along(target, direction, strength, up)` | along `direction` on the ground (its y is ignored), and up by `up` |
| `Knockback.push(target, velocity)` | a push along any velocity |
| `Knockback.pull(entity, point, strength)` | any entity, projectiles included, drawn toward a point, faster the further away (at most `strength` blocks a tick), slowing what it was doing. Called every tick, it makes a vortex. Nothing within half a block moves |
| `Knockback.leash(target, anchor, radius)` | called every tick: past `radius` from `anchor`, the leash stops the way out and draws the target back, harder the further past |

```java
// a shockwave: every non-ally within 4 blocks is thrown 1.2 back from the caster and 0.4 up
for (LivingEntity target : Targets.around(caster, 4, Targets.Relation.NON_ALLIES)) {
    Knockback.away(target, caster.position(), 1.2, 0.4);
}

// a vortex for 3 seconds where the caster looks
Vec3 centre = Targets.eyeLine(caster, 16).getLocation();
Scheduler.repeat(caster, 1, 60, (owner, tick) -> {
    for (LivingEntity target : Targets.around(owner, centre, 8, Targets.Relation.NON_ALLIES)) {
        Knockback.pull(target, centre, 0.3);
    }
});
```
