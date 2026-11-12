## Scheduler

Runs code later on the server.

| Call | Runs |
|---|---|
| `Scheduler.after(ticks, () -> ...)` | once, after `ticks` |
| `Scheduler.after(entity, ticks, entity -> ...)` | the same, skipped if the entity is gone |
| `Scheduler.repeat(interval, times, run -> ...)` | `times` times, every `interval` ticks. `run` starts at 0 |
| `Scheduler.repeat(entity, interval, times, (entity, run) -> ...)` | the same, stopping early if the entity is gone |

"Gone" means removed from the world or dead. Every call returns a `Scheduler.Task` with `cancel()` and `isDone()`. Delays are in server ticks, with a minimum of 1. A task that throws is logged and dropped. Tasks aren't saved.

```java
Scheduler.after(target, 20, marked -> marked.hurt(caster.damageSources().mobAttack(caster), 6));

Scheduler.repeat(target, 20, 5, (burning, run) -> {
    burning.hurt(caster.damageSources().onFire(), 2);
    if (run == 4) burning.clearFire();
});
```

## CasterState

Holds a value per caster in memory, like a held chain or summoned golems. It's cleared when the caster dies, leaves the level or the server stops, and `onClear` runs on whatever is dropped. Server only.

```java
public final class ExampleHolds {
    public static final CasterState<Tether> HOLDS = CasterState.create((caster, chain) -> chain.retract());
}
```
```java
ExampleHolds.HOLDS.put(caster, Tether.spawn(level, TetherLook.CHAIN, caster.position()).from(caster, true).to(target).extend(4));
Tether held = ExampleHolds.HOLDS.get(caster);
ExampleHolds.HOLDS.remove(caster);
```
| Call | Does |
|---|---|
| `put(caster, value)` | sets it. The previous value goes through `onClear` |
| `get(caster)`, `getOrCreate(caster, supplier)`, `has(caster)` | |
| `remove(caster)` | removes it and runs `onClear` |
| `take(caster)` | removes it without `onClear` |
| `CasterState.clearAll(caster)` | clears every store for that caster |

## Cooldowns

Cooldowns by id on any entity. They're saved, kept through death and count game time.

```java
public static final ResourceLocation FIREBALL = MyMod.id("fireball");

static void cast(LivingEntity caster) {
    if (!Cooldowns.tryStart(caster, FIREBALL, 100)) return;
    // ...
}
```

| Call | Does |
|---|---|
| `Cooldowns.tryStart(entity, id, ticks)` | starts it and returns true if ready, otherwise returns false |
| `Cooldowns.start(entity, id, ticks)` | starts it, replacing any running one. 0 or less clears it |
| `Cooldowns.ready(entity, id)`, `remaining(entity, id)` | whether it's ready, and ticks left |
| `Cooldowns.progress(entity, id, partialTick)` | 0 at start to 1 when ready |
| `Cooldowns.reduce(entity, id, ticks)` | shortens it |
| `Cooldowns.clear(entity, id)`, `clearAll(entity)` | ends one or all |
| `Cooldowns.all(entity)` | running cooldowns by id |

Changes are server side. Players' own cooldowns are synced to them, so a HUD can read `Cooldowns.progress` on the client. Other entities' cooldowns aren't synced.

## While

Applies something only while a condition holds. Call it every tick (or whenever the condition might change) and it only touches the entity when the value flips. Call it once with `false` to clean up.

| Call | Does |
|---|---|
| `While.modifier(entity, attribute, id, amount, operation, on)` | attribute modifier on while `on` |
| `While.scaledModifier(entity, attribute, id, amount, operation)` | keeps a modifier at `amount`. 0 removes it |
| `While.effect(entity, effect, amplifier, on)` | keeps an effect up while `on`, without particles. Leaves the same effect from other sources alone |

```java
@SubscribeEvent
static void onTick(PlayerTickEvent.Post event) {
    if (!(event.getEntity() instanceof ServerPlayer player)) return;
    boolean on = player.isSprinting() && player.getItemBySlot(EquipmentSlot.FEET).is(MyItems.HASTE_BOOTS.get());
    While.modifier(player, Attributes.MOVEMENT_SPEED, MyMod.id("haste_boots"), 0.1, AttributeModifier.Operation.ADD_MULTIPLIED_BASE, on);
}
```
## Temporary enchantments

`TempEnchants` adds an enchantment (or Unbreakable) to an item for a while. The original state is stored in the `dicelib:temp_enchants` component and restored when time is up. Items are checked every second in player inventories and on the ground, and when a container is opened. Anvils and grindstones reject these items.

```java
Holder<Enchantment> sharpness = level.registryAccess().registryOrThrow(Registries.ENCHANTMENT).getHolderOrThrow(Enchantments.SHARPNESS);
long until = level.getGameTime() + 400;
TempEnchants.raise(sword, sharpness, 3, until);
TempEnchants.unbreakable(sword, until);
```
Raising the same enchantment again keeps the higher level and later end time. `TempEnchants.revert(stack, now)` removes anything that has expired, and `TempEnchants.isTemporary(stack)` checks for temporary enchantments.
