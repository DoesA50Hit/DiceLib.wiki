`Zones` makes an area that pulses for a while. `Zones.at(level, centre, radius)` places one at a point and `Zones.on(entity, radius)` makes one that follows an entity and ends with it. Each pulse plays the zone's effect and sound and runs its rules on whoever is inside. The first pulse is immediate. `start()` returns the `Scheduler` task, and cancelling it ends the zone. Zones aren't saved.

```java
public final class MendingSpring {
    public static void place(LivingEntity caster) {
        if (!(caster.level() instanceof ServerLevel level)) return;
        Zones.at(level, caster.position(), 4)
                .every(20)
                .lasting(100)
                .fx(MyMod.id("spring"), Fx.Fallback.ring(ParticleTypes.SPLASH, 4))
                .onAllies(caster, (ally, pulse) -> Heals.of(caster, ally, 1).overheal(100).heal())
                .onEnemies(caster, (enemy, pulse) -> enemy.addEffect(new MobEffectInstance(MobEffects.MOVEMENT_SLOWDOWN, 30, 1), caster))
                .start();
    }

    private MendingSpring() {
    }
}
```
| Call | Does |
|---|---|
| `every(ticks)` | ticks between pulses (default 20) |
| `times(pulses)` | total pulses, including the first (default 1) |
| `lasting(ticks)` | pulses every `every` ticks until `ticks` have passed |
| `follow(entity)` | moves with the entity and ends when it dies or leaves |
| `height(blocks)` | an upright cylinder instead of a ball |
| `fx(id, fallback)`, `sound(sound, volume, pitch)` | played at the centre each pulse ([Effects and Animations](Effects-and-Animations)) |
| `onEnemies(caster, (target, pulse) -> ...)` | each pulse, on everyone inside not allied with `caster`. Never the caster |
| `onAllies(caster, (ally, pulse) -> ...)` | each pulse, on `caster` and its allies inside |
| `on(predicate, (entity, pulse) -> ...)` | each pulse, on everyone inside the predicate accepts |
| `onPulse((centre, pulse) -> ...)` | each pulse, with the zone's current centre |
| `onEnter(entity -> ...)` | for each entity that wasn't inside on the previous pulse |
| `onExit(entity -> ...)` | for each entity that left since the previous pulse, and everyone still inside at the last pulse. Not when the task is cancelled or the followed entity is gone |
| `hitboxes()` | counts any hitbox reaching into the ball, not just feet. Zones with a `height` still use feet |
| `center()`, `inside()` | the current centre and who is inside |

`onEnter` and `onExit` are checked on pulses, so they can be up to `every` ticks late, and they run for allies and enemies alike.

```java
// slowed while inside
Zones.at(level, centre, 4)
        .every(5)
        .lasting(200)
        .onEnter(entity -> While.modifier(entity, Attributes.MOVEMENT_SPEED, MyMod.id("mire"), -0.4, AttributeModifier.Operation.ADD_MULTIPLIED_TOTAL, true))
        .onExit(entity -> While.modifier(entity, Attributes.MOVEMENT_SPEED, MyMod.id("mire"), 0, AttributeModifier.Operation.ADD_MULTIPLIED_TOTAL, false))
        .start();
```
Pulse numbers start at 0. Distance is measured from the feet, so a ball reaches `radius` blocks up as well as out.
