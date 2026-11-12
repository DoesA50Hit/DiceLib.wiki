`Fx` plays effects by id from the server, `BodyPoints` gives points on an entity, and `PlayerAnims` plays player animations.

## Effects

An effect is an id like `mymod:spell/flare`, sent to every client within 64 blocks (`Fx.RANGE`). DiceLib doesn't draw effect files itself. Each client passes the id to its registered [effect players](#effect-players), and if none plays it, the call's fallback particles are drawn instead.

| Call | Plays |
|---|---|
| `Fx.at(level, id, point, scale, fallback)` | at a point, scaled by `scale` |
| `Fx.at(level, id, point, scale, yaw, fallback)` | the same, turned to `yaw`. Author the effect facing +Z |
| `Fx.on(entity, id, scale, fallback)` | at the entity's feet, following it |
| `Fx.line(level, id, from, to, fallback)` | between two points. Author it 1 block long along +X and it's stretched to fit |
| `Fx.line(level, id, from, to, thickness, fallback)` | the same, scaled by `thickness` across the line |

`Fx.Fallback.burst`, `ring`, `sphere`, `column` and `line` build fallbacks, sized in blocks. Effects are one-shot and don't rotate with the entity they're on. For something lasting, see [repeated effects](#sounds-and-repeated-effects).

```java
Fx.at(level, MyMod.id("bloom"), target.position(), 6, Fx.Fallback.ring(ParticleTypes.HAPPY_VILLAGER, 6));
```
`Fx.hideOnYourself(id)` hides an `on` effect from the player it surrounds while in first person, for shells and domes. Call it once at startup.

## Effect players

Register one at client setup with `ClientFx.addPlayer`. Players are tried in order. Return true if you played the effect, false to pass it on.

Photon example (effects at `assets/<ns>/fx/<path>.fx`):

```java
ClientFx.addPlayer((level, entity, payload) -> {
    if (!FXHelper.listAllFX().contains(payload.id())) return false;
    FX fx = FXHelper.getFX(payload.id());
    if (entity != null) {
        EntityEffectExecutor executor = new EntityEffectExecutor(fx, level, entity, EntityEffectExecutor.AutoRotate.NONE);
        executor.setScale(new Vector3f(payload.scale(), payload.scale(), payload.scale()));
        executor.start();
    } else {
        new BlockEffectExecutor(fx, level, BlockPos.containing(payload.from())).start();
    }
    return true;
});
```
The payload has `id()`, `entity()` (-1 for none), `from()`, `to()`, `scale()`, `yaw()` (NaN if unturned) and `fallback()`.

## Thrown effects

`Fx.fly(level, id, from, to, ticks, arc, fallback, onArrive)` moves an effect from `from` to `to`, rising `arc` blocks at the midpoint, and runs `onArrive` when it lands. The client steps it, so it's one packet regardless of length. A new copy plays each tick, so keep the effect short. `Fx.travel(from, to, speed)` gives the ticks for a given speed.

```java
Vec3 from = BodyPoints.chest(target), to = BodyPoints.chest(caster);
int ticks = Fx.travel(from, to, 0.8);
Fx.fly(level, MyMod.id("mote"), from, to, ticks, 1.5,
        Fx.Fallback.line(ParticleTypes.END_ROD),
        () -> Heals.heal(caster, caster, 2));
```

## Sounds and repeated effects

`Fx.sound(level, pos, sound, volume, pitch)` and `Fx.sound(entity, sound, volume, pitch)` play a sound to nearby players. Both take a `SoundEvent` or `Holder<SoundEvent>`, and an optional `SoundSource`.

`Fx.onFor(entity, id, scale, fallback, every, ticks)` replays an effect on an entity every `every` ticks for `ticks`. It stops if the entity dies or leaves and returns the `Scheduler` task.

```java
Fx.onFor(target, MyMod.id("brand"), 1, Fx.Fallback.burst(ParticleTypes.FLAME, 0.4f, 6), 20, 200);
Fx.sound(target, SoundEvents.FIRECHARGE_USE, 0.8f, 1.2f);
```
## Body points

| Call | Is |
|---|---|
| `BodyPoints.chest(entity)` | 60% up the bounding box |
| `BodyPoints.middle(entity)` | halfway up the bounding box |
| `BodyPoints.ahead(entity, distance)` | in front of the chest, level |
| `BodyPoints.hand(entity, mainHand)` | roughly the hand |
| `BodyPoints.shoulder(entity, side)` | above a shoulder (1 right, -1 left) |
| `BodyPoints.local(entity, forward, right, up)` | a point in the entity's frame, from its feet |
| `BodyPoints.flatLook(entity)` | look direction without pitch |

## Player animations

`PlayerAnims` plays Player Animation Library animations from the server.

| Call | Does |
|---|---|
| `PlayerAnims.play(entity, id)` | plays `id` on a player with a 3 tick blend. Non-players are skipped |
| `PlayerAnims.hold(entity, id)` | the same for a looping animation, also shown to players who come into view later |
| `PlayerAnims.stop(entity)` | blends back to standing |

`mymod:sword.slash` refers to the animation `sword.slash` in any file under `assets/mymod/player_animations/`. Files use Blockbench's bedrock format with bones `head`, `body`, `right_arm`, `left_arm`, `right_leg` and `left_leg`. The player faces -Z with the right arm at +X. Bones an animation doesn't use keep moving normally.

Use `hold` for looping animations (`"loop": true`), since `play` only reaches players watching at that moment. DiceLib's layer is at priority 1500, above emotes, and shows arms in first person.

```java
PlayerAnims.hold(player, MyMod.id("shield.raise"));
// later
PlayerAnims.stop(player);
```
### Cues and stop conditions

`PlayerAnims.of(entity, id)` gives more control, then `play()` starts it.

```java
PlayerAnims.of(caster, MyMod.id("staff.channel"))
        .looping()
        .length(60)
        .at(20, entity -> pulse(entity))
        .at(40, entity -> pulse(entity))
        .stopWhenHurt()
        .stopWhenMoving()
        .onEnd((entity, end) -> {
            if (end == PlayerAnims.End.DONE) release(entity);
        })
        .play();
```

| Call | Does |
|---|---|
| `speed(factor)` | playback speed |
| `fadeIn(ticks)` | blend-in time (default 3) |
| `mirrored()` | swaps left and right |
| `looping()` | same as `hold` |
| `length(ticks)` | how long the server considers it playing. Without it, it never ends with `DONE` |
| `at(tick, entity -> ...)` | runs on the server at that tick if still playing |
| `stopWhenHurt()` | ends when the entity takes damage |
| `stopWhenMoving()` | ends when the entity moves more than half a block |
| `stopOnItemSwap()` | ends when the main hand item changes |
| `stopWhen(entity -> ...)` | ends when the condition is true |
| `onEnd((entity, end) -> ...)` | runs once with the reason |

`End` is `DONE`, `STOPPED`, `REPLACED`, `HURT`, `MOVED`, `SWAPPED`, `CONDITION` or `GONE`.

The server can't read animation files, so `length` and cue ticks are up to you. They're server ticks and ignore `speed`. `play()` returns a `Playing` handle with `id()`, `tick()`, `isPlaying()` and `stop()`. `PlayerAnims.playing(entity)` returns the current one, and `PlayerAnims.stop(entity, fadeOut)` stops with a custom blend-out.

On mobs the animation is skipped, but cues, stop conditions and `onEnd` still run.

PAL's docs: docs.zigythebird.com/pal/intro
