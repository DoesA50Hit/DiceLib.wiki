Body parts are GeckoLib models drawn on players over their armour, like wings, horns or tails. Everything here is client side, in `client.render.bodypart`, and registered during `FMLClientSetupEvent`.

| Call | Does |
|---|---|
| `BodyParts.register(part)` | defines a part |
| `BodyParts.add(group, uses...)` | sets which parts a group wears. A group is any id, like a race or class |
| `BodyParts.setSource(player -> worn)` | what each player wears right now |

Parts aren't drawn on invisible players. Players can set `bodyParts.show` in `config/dicelib-client.toml` to `ALL`, `OTHERS` or `NONE`.

## Parts

A part `ns:name` uses:

| File | Holds |
|---|---|
| `assets/ns/geo/bodypart/name.geo.json` | the model, with the player's feet at y 0 (neck at 24 px) |
| `assets/ns/animations/bodypart/name.animation.json` | animations |
| `assets/ns/textures/bodypart/name_<color>.png` | one per colour, plus `name_<color>_glow.png` for rare colours |
| `assets/ns/textures/bodypart/name_mark_<marking>.png` | one per marking, drawn over the colour |

```java
@EventBusSubscriber(modid = MyMod.MODID, value = Dist.CLIENT, bus = EventBusSubscriber.Bus.MOD)
public final class ExampleParts {
    public static final ResourceLocation HORNS = MyMod.id("horns");
    public static final ResourceLocation WINGS = MyMod.id("wings");
    public static final ResourceLocation TAILS = MyMod.id("tails");

    @SubscribeEvent
    static void setup(FMLClientSetupEvent event) {
        BodyParts.register(BodyPart.builder(HORNS).anchor(28, 0).fidgets("fidget_tilt", "fidget_nod").build());
        BodyParts.register(BodyPart.builder(WINGS).on(BodyPart.Attach.BODY).anchor(20, 2.5f)
                .loop("idle", BodyPart.flight("idle", "glide", "flap"))
                .fidgets("fidget_stretch", "fidget_ruffle")
                .shapeAnimations("sixfold", "fidget_sixfold_left", "fidget_sixfold_right")
                .build());
        BodyParts.register(BodyPart.builder(TAILS).on(BodyPart.Attach.BODY).loop("sway").anchor(12, 2)
                .bones(BodyPart.fan("tail_", 9, 13, -55)).build());

        BodyParts.add(MyMod.id("demon"), BodyParts.use(HORNS));
        BodyParts.add(MyMod.id("wyrmkin/elder"), BodyParts.use(TAILS, 9));
        BodyParts.add(MyMod.id("wyrmkin"), BodyParts.use(TAILS, 3), BodyParts.use(WINGS));

        // wyrmkin/young falls back to wyrmkin
        BodyParts.setParent(id -> {
            String path = id.getPath();
            return path.contains("/") ? id.withPath(path.substring(0, path.lastIndexOf('/'))) : null;
        });

        BodyParts.setSource(player -> {
            if (player.getTeam() == null) return List.of();
            ResourceLocation group = MyMod.id(player.getTeam().getName());
            BodyParts.Look look = new BodyParts.Look("crimson", false, "none", false, "ram", 1);
            return BodyParts.wear(BodyParts.of(group), look);
        });
    }

    private ExampleParts() {
    }
}
```
| `BodyPart.Builder` | Default | Does |
|---|---|---|
| `on(HEAD or BODY)` | `HEAD` | what it's attached to |
| `loop(name)` | `idle` | the looping animation |
| `loop(resting, player -> name)` | | picks the loop each frame. No fidgets unless it returns `resting`. `BodyPart.flight(idle, glide, flap)` picks by flight state |
| `anchor(y, z)` | 0, 0 | the point (in pixels) scale works around |
| `fidgets(names...)` | none | one plays every 8 to 20 seconds while resting |
| `hit(name)` | `hit` | plays when the wearer is hurt |
| `shapeAnimations(shape, fidgets...)` | | while this shape is worn, `<name>` plays `<name>_<shape>` instead, with these fidgets |
| `bones((bone, count, player) -> ...)` | | poses bones each frame after animations. `BodyPart.fan(prefix, max, spread, lift)` shows the first `count` bones fanned out |

`hit` overrides the loop and fidgets while it plays.

## Groups

`BodyParts.add(group, uses...)` replaces a group's parts and `BodyParts.remove(group)` clears them. `BodyParts.of(group)` returns the group's parts, falling back through its parents. `BodyParts.setParent(id -> parent)` defines parents, returning null at the top.

## What each player wears

`BodyParts.setSource` runs every frame for every drawn player, so only read data the client already has. Each `Worn` pairs a `Use` with a `BodyParts.Look`, and `BodyParts.wear(uses, look)` applies one look to a list.

| `BodyParts.Look` | Picks |
|---|---|
| `color`, `rareColor` | the colour texture. Rare also draws the `_glow` texture at full bright |
| `markings`, `rareMarkings` | the marking texture (`none` for nothing). Rare draws at full bright |
| `shape` | shows bones named `s_<shape>` or `s_<shape>_...` and hides other `s_` bones |
| `scale` | size around the anchor |

`BodyParts.Look.PLAIN` is the `default` colour, no markings, no shape, scale 1.
