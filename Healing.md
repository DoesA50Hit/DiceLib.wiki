`Heals` heals entities and tracks where each heal came from. It also handles absorption and cheating death. Server only.

## Heals

`Heals.heal(source, target, amount)` heals the target and records the source, which can be the caster, anything they own, or null. It returns the health actually gained. Vanilla's `LivingHealEvent` still fires.

`Heals.of(source, target, amount)` gives more options:

```java
float healed = Heals.of(caster, ally, 4)
        .overheal(200)
        .fx(MyMod.id("mend"))
        .sound(SoundEvents.AMETHYST_BLOCK_CHIME, 1, 1.2f)
        .heal();
```
| Call | Does |
|---|---|
| `Heals.percent(source, target, fraction)` | a heal of `fraction` of max health |
| `times(multiplier)` | scales the amount |
| `overheal(ticks)` | healing past max health becomes absorption for `ticks` |
| `fx(id)`, `fx(id, scale)`, `fx(id, scale, fallback)`, `sound(sound, volume, pitch)` | played on the target if anything was healed ([Effects and Animations](Effects-and-Animations)). The default fallback is a burst of hearts |
| `onHealed(amount -> ...)` | runs with the amount healed, overheal included, if more than 0 |
| `heal()` | heals and returns the health gained |

| Event | Cancellable | Fires | Can change |
|---|---|---|---|
| `Heals.HealEvent.Heal` | yes | before healing | `setAmount` |
| `Heals.HealEvent.Healed` | no | after, if anything was healed | `getAmount()` is the amount healed |

`getEntity()` is the healed entity and `getSource()` the source. `getHealer()` is the living entity behind the source, found through `TraceableEntity` and `OwnableEntity`. `Heals.healerOf(entity)` does the same for any entity.

```java
@EventBusSubscriber(modid = MyMod.MODID)
public final class HealerRewards {
    @SubscribeEvent
    static void onHealed(Heals.HealEvent.Healed event) {
        if (event.getHealer() instanceof ServerPlayer healer && event.getEntity() != healer) {
            healer.giveExperiencePoints(Math.round(event.getAmount()));
        }
    }

    private HealerRewards() {
    }
}
```
## Absorption, survival and health

| Call | Does |
|---|---|
| `Heals.absorb(target, amount, ticks)` | adds absorption, up to 10 extra hearts, for `ticks`. Uses the hidden `dicelib:extra_absorption` effect |
| `Heals.absorb(target, amount, ticks, room)` | the same with your own effect (one with a `MAX_ABSORPTION` modifier) |
| `Heals.survive(target, health)` | sets health to exactly `health` with no heal rules or events. For cheating death, not healing |
| `Heals.fraction(entity)` | health / max health |
| `Heals.missing(entity)` | missing health |

```java
// survive the first death at half health
@SubscribeEvent
static void onDeath(LivingDeathEvent event) {
    if (!(event.getEntity() instanceof ServerPlayer player) || player.getTags().contains("mymod_charm_spent")) return;
    player.addTag("mymod_charm_spent");
    event.setCanceled(true);
    Heals.survive(player, player.getMaxHealth() / 2);
}
```
