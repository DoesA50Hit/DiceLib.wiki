Props are visual-only entities. They can't be hit (except breakable tethers) and are never saved.

| Prop | What it is |
|---|---|
| `FloatingItem` | an item floating in place, orbiting, fanned, in a row, flying or stuck |
| `Formation` | a caster's floating items, kept at a count and arrangement |
| `Tether` (with `TetherLook`) | a line between two ends, drawn as links, glyphs or a ribbon |
| `AnimatedProp` | a GeckoLib model that plays one animation and leaves, with server cues |
| `EntityCopy` | a frozen copy of a living entity |

## FloatingItem

Draws an item at full brightness in one of four poses:

| Pose | Set with | Does |
|---|---|---|
| `ORBIT` | `orbit(holder, anchor, slot, slots, radius, height, speed, tip)` | circles its holder (or `anchor` if the holder is null), spaced evenly by slot, turning `speed` radians per tick |
| `ROW` | `row(holder, slot, slots, distance, height)` | a line `distance` in front of its holder, half a block apart |
| `FAN` | `fan(holder, slot, slots, reach, height)` | fanned out behind its holder's back like wings |
| `FREE` | `fly(...)` or `stay(...)` | moved by the server |

Fan slot 0 is the middle and later slots alternate outward, so removing the last few doesn't shift the rest.

`tip` is where an orbiting item points: `UP`, `DOWN`, `TANGENT` (along its circle) or `ALONG` (its own rotation). Rows and fans point up. Flying and stuck items point along their travel.

```java
for (int slot = 0; slot < 3; slot++) {
    FloatingItem.spawn(level, new ItemStack(Items.IRON_SWORD), BodyPoints.shoulder(caster, 1))
            .orbit(caster, Vec3.ZERO, slot, 3, 1.2f, 1.3f, 0.1f, FloatingItem.Tip.UP);
}
```
Orbit, row and fan positions are computed on both sides from game time, so they keep up with a moving holder. An item is removed with its holder.

### Flying

`fly(owner, velocity, range, hitsEntities, relation, onHit, stickTicks)` flies along `velocity` for `range` blocks. With `hitsEntities` it stops at the first matching living entity (never the owner). It always stops at blocks. `onHit` gets the entity hit (null for a block or max range) and the stop position, then the item sticks there for `stickTicks`. `sticksToTarget()` makes it move with the entity it hit, and `stuckIn()` returns that entity.

```java
FloatingItem.spawn(level, new ItemStack(Items.IRON_SWORD), BodyPoints.shoulder(caster, 1))
        .fly(caster, caster.getLookAngle().scale(1.6), 24, true, Targets.Relation.NON_ALLIES,
                (hit, at) -> {
                    if (hit != null) hit.hurt(caster.damageSources().mobAttack(caster), 5);
                },
                12);
```
| Call | Does |
|---|---|
| `stay(at, tip, ticks)` | stuck at `at` for `ticks`, then fades |
| `life(ticks)` | fades after `ticks`. -1 (default) is forever |
| `strike(target)` | a quick client-side dart at an entity and back (6 ticks). No damage |
| `scale(size)` | draw scale (default 1.1) |
| `spriteTurn(degrees)` | rotates the item sprite before pointing it. 45 (default) stands a sword upright, 0 for sprites already upright |
| `worldLit()` | uses world lighting instead of full bright |
| `item(stack)` | changes the item |

Effects played with `Fx.on` on a flying item follow it. A player's own orbiting items are hidden in front of the camera in first person.

## Formation

Keeps a caster's floating items in named groups. `keep` holds the `READY` group at a count and arranges it every tick. Other groups can be held for a while, like a shieldwall. Items vanish when the caster dies or leaves.

Formations aren't saved, so store the count yourself and pass it to `keep`.

```java
@EventBusSubscriber(modid = MyMod.MODID)
public final class ExampleSwords {
    private static final Formation FAN = Formation.of(caster -> new ItemStack(Items.IRON_SWORD)).vanishFx(MyMod.id("sword_fade"));
    private static final String READY = "mymod_swords_ready";
    private static final int MAX = 5;

    @SubscribeEvent
    static void onTick(PlayerTickEvent.Post event) {
        if (!(event.getEntity() instanceof ServerPlayer player)) return;
        CompoundTag data = player.getPersistentData();
        if (!data.contains(READY)) data.putInt(READY, MAX);
        boolean shown = player.getOffhandItem().is(Items.NETHER_STAR) && !player.isInvisible();
        int count = shown ? data.getInt(READY) : 0;
        FAN.keep(player, count, (sword, slot, slots) -> sword.fan(player, slot, slots, 0.9f, player.getBbHeight() * 0.62f));
    }

    public static boolean send(ServerPlayer player) {
        CompoundTag data = player.getPersistentData();
        if (data.getInt(READY) <= 0) return false;
        data.putInt(READY, data.getInt(READY) - 1);
        Scheduler.after(player, 80, owner -> {
            CompoundTag saved = owner.getPersistentData();
            saved.putInt(READY, Math.min(MAX, saved.getInt(READY) + 1));
        });
        FAN.take(player).fly(player, player.getLookAngle().scale(1.6), 24, true, Targets.Relation.NON_ALLIES,
                (hit, at) -> {
                    if (hit != null) hit.hurt(player.damageSources().playerAttack(player), 5);
                },
                12);
        return true;
    }

    private ExampleSwords() {
    }
}
```
| Call | Does |
|---|---|
| `Formation.of(caster -> stack)` | create once as a static field. The function picks the item for new objects |
| `vanishFx(id)` | effect when one vanishes (default: crit sparks) |
| `keep(owner, count, arrange)` | keeps `READY` at `count`. `arrange` is `(item, slot, count) -> ...` |
| `take(owner)` | removes the last ready item so it can be sent, or makes a new one |
| `spawn(owner, at)` | a new item outside any group |
| `hold(owner, key, objects, ticks)` | holds `objects` as group `key`, replacing the previous one. -1 ticks is forever |
| `held(owner, key)` | the items in a group |
| `takeHeld(owner, key, n)` | takes up to `n` out of a group |
| `release(owner, key)`, `clear(owner)` | vanishes one group or all |

```java
// four swords in a row for 5 seconds, three thrown after 3
List<FloatingItem> wall = new ArrayList<>();
for (int slot = 0; slot < 4; slot++) {
    wall.add(FormationsExample.SWORDS.spawn(caster, caster.position()).row(caster, slot, 4, 1.2f, 0.9f));
}
FormationsExample.SWORDS.hold(caster, "wall", wall, 100);
Scheduler.after(caster, 60, owner -> {
    for (FloatingItem sword : FormationsExample.SWORDS.takeHeld(owner, "wall", 3)) {
        sword.fly(owner, owner.getLookAngle().scale(1.4), 20, true, Targets.Relation.NON_ALLIES, null, 10);
    }
});
```
```java
public final class FormationsExample {
    public static final Formation SWORDS = Formation.of(caster -> new ItemStack(Items.IRON_SWORD));
}
```
## Tether

A line between two ends. Each end is an entity or a fixed point. A `TetherLook` decides how it's drawn:

| Kind | Drawn as | Texture |
|---|---|---|
| `LINKS` | chain links, alternating a quarter turn | one link |
| `GLYPHS` | a string of flat signs | `cells` signs side by side |
| `RIBBON` | a scrolling, pulsing band that tapers at the far end | the band, repeating |

Built in: `TetherLook.CHAIN` and `TetherLook.RIBBON`. Register your own during common setup.

```java
public final class ExampleTethers {
    public static final TetherLook THORNS = TetherLook.register(TetherLook.links(MyMod.id("thorns"),
            MyMod.id("textures/tether/thorns.png"), 0.26f, 0.4f, 0.28f).minLight(6).breakFx(MyMod.id("example/thorns_break")));
    public static final TetherLook SCRIPT = TetherLook.register(TetherLook.glyphs(MyMod.id("script"),
            MyMod.id("textures/tether/script.png"), 0.34f, 0.34f, 0.32f, 4));
    public static final TetherLook LIGHT = TetherLook.register(TetherLook.ribbon(MyMod.id("light"), MyMod.id("textures/tether/light.png")).minLight(15));
}
```
`minLight` is the minimum light level it's drawn at (0 to 15).

| Call | Does |
|---|---|
| `Tether.spawn(level, look, at)` | a new tether with both ends at `at` |
| `from(entity, hand)`, `from(point)` | the start: an entity's right hand (`hand` true) or middle, or a point |
| `to(entity)`, `to(point)` | the end |
| `extend(ticks)` | shoots out over `ticks` |
| `lash(extend, hold, retract)` | shoots out, holds, pulls back and is removed |
| `retract()` | pulls back now and is removed |
| `life(ticks)` | removed after `ticks`, retracting over the last few |
| `sag(amount)` | how far the middle hangs, per block of length |
| `spin(radius, speed)` | the far end circles the start, like a flail |
| `end(blockState)` | a block hanging on the far end |
| `ribbon(width, flow, tint)` | ribbons only: width, `Flow.OUT`/`IN`/`STILL`, and an RGB tint |
| `breakable(owner, health, onBreak)` | can be hit by non-allies of `owner`. `onBreak` runs when it breaks |

A tether is removed when an entity at either end is.

```java
// lash out and yank the target in
Tether.spawn(level, TetherLook.CHAIN, BodyPoints.hand(caster, true))
        .from(caster, true)
        .to(target)
        .lash(4, 4, 4);
Scheduler.after(caster, 4, owner -> Knockback.toward(target, owner.position(), 1.2, 0.3));

Tether.spawn(level, TetherLook.RIBBON, target.position())
        .from(target, false).to(caster)
        .ribbon(0.3f, Tether.Flow.IN, 0xFFFFFF)
        .extend(5)
        .life(40);

// flail
Tether.spawn(level, TetherLook.CHAIN, caster.position())
        .from(caster, true)
        .spin(2.5f, 0.35f)
        .end(Blocks.HEAVY_CORE.defaultBlockState())
        .life(60);

// breakable hold
Tether hold = Tether.spawn(level, TetherLook.CHAIN, target.position())
        .from(caster, true).to(target)
        .sag(0.05f)
        .extend(5)
        .breakable(caster, 8, () -> target.removeEffect(MobEffects.MOVEMENT_SLOWDOWN));
target.addEffect(new MobEffectInstance(MobEffects.MOVEMENT_SLOWDOWN, 100, 3));
hold.life(100);
```
## AnimatedProp

A GeckoLib model that plays one animation and leaves. The model id `ns:name` loads `assets/ns/geo/prop/name.geo.json`, `assets/ns/animations/prop/name.animation.json` and `assets/ns/textures/prop/name.png`. The server can't read the animation, so time cues to its frames yourself.

```java
Vec3 dir = target.position().subtract(caster.position()).multiply(1, 0, 1).normalize();
Vec3 from = target.position().subtract(dir.scale(2.5));
AnimatedProp.spawn(level, MyMod.id("stone_serpent"), from, AnimatedProp.yawToward(from, target.position()))
        .animation("animation.stone_serpent.strike")
        .life(30)
        .reach(4)
        .on(12, serpent -> {
            if (target.isAlive()) target.hurt(caster.damageSources().mobAttack(caster), 8);
        });
```
| Call | Does |
|---|---|
| `AnimatedProp.spawn(level, model, at, yaw)` | spawns with its front (+Z in Blockbench) at `yaw` |
| `AnimatedProp.yawToward(from, to)` | the yaw from `from` to `to` |
| `animation(name)` | plays once and holds the last frame |
| `looping(name)` | loops |
| `life(ticks)` | lifetime (default 40) |
| `on(tick, prop -> ...)` | runs on the server on that tick, starting at 1 |
| `scale(size)` | draw scale |
| `glowing()` | full bright and translucent |
| `reach(blocks)` | render bounds from its feet (default 3) |
| `follow(entity)` | stays on `entity` and turns with it |

## EntityCopy

A frozen copy of a living entity. Player copies keep their skin, armour and held items. Mob copies are a fresh mob of the same type with the same items. Copies can't be hurt, don't move and aren't saved.

```java
EntityCopy.copy(caster).life(60).onEnd(decoy -> Fx.at(level, MyMod.id("smoke"), decoy.position(), 1,
        Fx.Fallback.burst(ParticleTypes.CLOUD, 0.6f, 20)));
caster.addEffect(new MobEffectInstance(MobEffects.INVISIBILITY, 60, 0, false, false));
```
| Call | Does |
|---|---|
| `EntityCopy.copy(entity)` | spawns a copy |
| `life(ticks)` | removed after `ticks`, running `onEnd` first. -1 (default) lasts until discarded |
| `onEnd(copy -> ...)` | |
| `owner()` | the player whose skin it uses |

Mobs won't retarget the copy on their own. Clear their target with `mob.setTarget(null)`.
