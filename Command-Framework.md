Commands are annotated classes that get turned into Brigadier trees on every `RegisterCommandsEvent`. The annotations are nested in `CommandRegistry` (`org._50dozenhits.dice_library.command`).

```java
@Command("heal")
@Permission(value = "mymod.heal", permissionLevel = Permission.PermissionLevel.GAMEMASTER)
public class HealCommand {
    @Execute                                                          // /heal
    public boolean self(@SenderArg ServerPlayer player) {
        player.setHealth(player.getMaxHealth());
        return true;
    }

    @Execute                                                          // /heal <target> <amount>
    public boolean other(@EntityArg(name = "target", value = EntityArg.Type.PLAYER) ServerPlayer target,
                         @FloatArg(min = 0) float amount) {
        target.heal(amount);
        return true;
    }
}
```
Register the root class in your mod constructor:

```java
CommandRegistry.registerCommand(HealCommand.class);
```
## Classes and methods

| Annotation | On | Meaning |
|---|---|---|
| `@Command(value, subCommands)` | class | one literal per value (aliases). `subCommands` are child classes with their own `@Command` |
| `@Execute` | method | an executor. Its parameters become the argument chain |
| `@Permission(value, permissionLevel)` | class or method | see [Permissions](#permissions) |

- Executors return `boolean` (1 or 0), `int` or `void` (1).
- Every parameter needs `@SenderArg` or a matching argument annotation. Mismatches throw at server start.
- A class can have one executor with only `@SenderArg` parameters, which runs on the bare literal.
- Classes and methods can be private. Each class needs a no-arg constructor.
- Executors that share leading nodes are merged.

### A command tree

```java
@Command(value = {"soulforge", "sf"}, subCommands = {SoulforgeCommand.Status.class, SoulforgeCommand.Tune.class})
@Permission(value = "mymod.soulforge", permissionLevel = Permission.PermissionLevel.PLAYER)
public class SoulforgeCommand {
    public enum Element { METAL, STEAM, INK }

    @Execute
    public boolean help(@SenderArg CommandSourceStack source) {
        source.sendSuccess(() -> Component.literal("Use /soulforge status or /soulforge tune"), false);
        return true;
    }

    @Command("status")
    public static class Status {
        @Execute
        public boolean self(@SenderArg ServerPlayer player) {
            player.sendSystemMessage(Component.literal("Level " + player.experienceLevel));
            return true;
        }

        @Execute
        @Permission(value = "mymod.soulforge.status.others", permissionLevel = Permission.PermissionLevel.GAMEMASTER)
        public boolean other(@SenderArg CommandSourceStack source,
                             @EntityArg(name = "player", value = EntityArg.Type.PLAYER) ServerPlayer player) {
            source.sendSuccess(() -> Component.literal(player.getScoreboardName() + ": level " + player.experienceLevel), false);
            return true;
        }
    }

    @Command("tune")
    public static class Tune {
        // /soulforge tune up|down <amount>
        @Execute
        public int shift(@SenderArg ServerPlayer player, @LiteralArg({"up", "down"}) String direction,
                         @IntegerArg(min = 1, max = 10) int amount) {
            int delta = direction.equals("up") ? amount : -amount;
            player.giveExperienceLevels(delta);
            return player.experienceLevel;
        }

        // /soulforge tune element <metal|steam|ink>
        @Execute
        public boolean element(@SenderArg ServerPlayer player, @LiteralArg("element") String literal, @EnumArg Element element) {
            player.getPersistentData().putString("mymod_tuned", element.name());
            return true;
        }

        // /soulforge tune name <word> [times]
        @Execute
        public boolean name(@SenderArg ServerPlayer player, @LiteralArg("name") String literal, @TextArg(name = "word") String word) {
            return name(player, literal, word, 1);
        }

        @Execute
        public boolean name(@SenderArg ServerPlayer player, @LiteralArg("name") String literal, @TextArg(name = "word") String word,
                            @IntegerArg(value = "times", min = 1, max = 5) int times) {
            player.sendSystemMessage(Component.literal(word.repeat(times)));
            return true;
        }
    }
}
```
## Errors

A `CommandSyntaxException` shows as a normal red command error. Any other exception is logged, and the sender sees "The command failed: <message>" with a result of 0.

```java
@Command("refund")
public class RefundCommand {
    private static final SimpleCommandExceptionType NOTHING_SPENT =
            new SimpleCommandExceptionType(Component.literal("Nothing to refund"));
    private static final DynamicCommandExceptionType TOO_MUCH =
            new DynamicCommandExceptionType(amount -> Component.literal("Can't refund " + amount));

    @Execute
    public boolean refund(@SenderArg ServerPlayer player, @IntegerArg(min = 1) int amount) throws CommandSyntaxException {
        int spent = player.getPersistentData().getInt("mymod_spent");
        if (spent == 0) throw NOTHING_SPENT.create();
        if (amount > spent) throw TOO_MUCH.create(amount);
        player.getPersistentData().putInt("mymod_spent", spent - amount);
        player.giveExperienceLevels(amount);
        return true;
    }
}
```
## Argument names

Names come from the annotation if given, otherwise from the parameter name (compile with `-parameters`, see [Setup](Setup)). Duplicate names on one executor are rejected.

## Built-in argument types

| Annotation | Java type | Brigadier | Name from |
|---|---|---|---|
| `@SenderArg` | `CommandSourceStack`, `ServerPlayer`, `Player`, `Entity`, `ServerLevel`, `MinecraftServer` | none | |
| `@LiteralArg({"a", "b"})` | `String` | one literal per value, passing the one typed | |
| `@BooleanArg` | `boolean` | `bool()` | `value` |
| `@IntegerArg(min, max)` | `int` | `integer` | `value` |
| `@LongArg(min, max)` | `long` | `longArg` | `value` |
| `@FloatArg(min, max)` | `float` | `floatArg` | `value` |
| `@DoubleArg(min, max)` | `double` | `doubleArg` | `value` |
| `@TextArg(name, value = WORD/STRING/GREEDY_STRING)` | `String` | `word` / `string` / `greedyString` | `name` |
| `@UuidArg` | `UUID` | `uuid()` | `value` |
| `@EnumArg` | any enum | one lower case literal per constant | |
| `@EntityArg(name, value = ENTITY/ENTITIES/PLAYER/PLAYERS)` | `EntitySelector`, `ServerPlayer`, `Entity`, `Collection` | `entity()` ... `players()` | `name` (default `entity`) |
| `@ResourceLocationArg` | `ResourceLocation` | `id()` | `value` |
| `@BlockPosArg` | `BlockPos` | `blockPos()` | `value` (`pos`) |
| `@Vec3Arg(name, value = NORMAL/CENTER)` | `Vec3` | `vec3` | `name` |
| `@DimensionArg` | `ServerLevel` | `dimension()` | `value` (`dimension`) |
| `@CompoundTagArg` | `CompoundTag` | `compoundTag()` | `value` |
| `@ItemArg` | `ItemInput` | `item` | `value` (`item`) |
| `@AttributeArg` | `Holder` | attribute registry | `value` (`attribute`) |
| `@MobEffectArg` | `Holder` | mob effect registry | `value` (`effect`) |
| `@GameModeArg` | `GameType` | `gameMode()` | `value` (`mode`) |
| `@DiceCommands.DialogueArg` | `ResourceLocation` | dialogue tree id with suggestions | `value` (`dialogue`) |
| `@DiceCommands.HologramArg` | `ResourceLocation` | hologram template id with suggestions | `value` (`template`) |

`@EntityArg` resolves the selector for `ServerPlayer`, `Entity` and `Collection` parameters. `EntitySelector` is passed unresolved. Number ranges default to the type's full range.

## Optional arguments and suggestions

`@OptionalArg` makes a parameter and everything after it optional. Missing values are null (or 0/false for primitives), so use boxed types when that matters.

```java
// /coins give 5 [reason] [times]
@Execute
public boolean give(@SenderArg ServerPlayer player, @LiteralArg("give") String literal, @IntegerArg(min = 1) int amount,
                    @OptionalArg @TextArg String reason, @OptionalArg @IntegerArg Integer times) {
    int repeats = times == null ? 1 : times;
    return true;
}
```

Optional arguments drop from the end, so `/coins give 5 3` reads `3` as the reason.

`@Suggest` sets tab completions, either fixed values or a `SuggestionProvider` class with a no-arg constructor. Suggestions don't restrict input.

```java
@Suggest({"red", "green", "blue"}) @TextArg String colour
@Suggest(from = OnlineGuilds.class) @TextArg String guild
```

## Permissions

`@Permission("modid.path")` registers a NeoForge permission node. The value needs at least one dot. If two annotations share a node, the first one's level is used.

Senders with the vanilla permission level can run it. Players without it can still run it if the PermissionAPI grants the node, so permission mods like LuckPerms can hand out single commands.

| Placed on | Applies to |
|---|---|
| a class | its literal and everything under it. Hidden from tab completion if not allowed |
| a method | that executor's first argument node, also checked at run time |
| neither, on a class with only sub commands | shown only to senders who can use something under it |

```java
@Command("warden")
@Permission(value = "mymod.warden", permissionLevel = Permission.PermissionLevel.PLAYER)
public class WardenCommand {
    @Execute
    public boolean info(@SenderArg CommandSourceStack source) {
        return true;
    }

    @Execute
    @Permission(value = "mymod.warden.summon", permissionLevel = Permission.PermissionLevel.GAMEMASTER)
    public boolean summon(@SenderArg CommandSourceStack source, @LiteralArg("summon") String l, @BlockPosArg BlockPos pos) {
        Warden warden = EntityType.WARDEN.create(source.getLevel());
        if (warden == null) return false;
        warden.moveTo(pos.getX() + 0.5, pos.getY(), pos.getZ() + 0.5, 0, 0);
        return source.getLevel().addFreshEntity(warden);
    }
}
```

## Custom argument types

Register a factory for an annotation and Java type before commands are built (the mod constructor works). It runs for every place the parameter appears, so create new node builders each time.

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.PARAMETER)
public @interface ElementArg {
    String value() default "element";
}
```
```java
public final class ExampleArguments {
    private static final DynamicCommandExceptionType UNKNOWN =
            new DynamicCommandExceptionType(id -> Component.literal("Unknown element " + id));

    public static void register() {
        CommandRegistry.registerArgument(ElementArg.class, ExampleElement.class, (arg, handler) -> {
            String name = handler.name(arg.value());
            handler.addNode(Commands.argument(name, StringArgumentType.word())
                    .suggests((context, builder) -> SharedSuggestionProvider.suggest(
                            Arrays.stream(ExampleElement.values()).map(ExampleElement::id), builder)));
            handler.addValueExtractor(context -> {
                String typed = StringArgumentType.getString(context, name);
                for (ExampleElement element : ExampleElement.values()) {
                    if (element.id().equals(typed)) return element;
                }
                throw UNKNOWN.create(typed);
            });
        });
    }
}
```
```java
@Command("attune")
public class AttuneCommand {
    @Execute
    public boolean attune(@SenderArg ServerPlayer player, @ElementArg ExampleElement element) {
        player.sendSystemMessage(Component.literal("Attuned to " + element.id()));
        return true;
    }
}
```
Several nodes make alternative branches, each with its own value:

```java
CommandRegistry.registerArgument(OnOffArg.class, boolean.class, (arg, handler) -> {
    handler.addNode(Commands.literal("on"));
    handler.addValueExtractorToLastNode(context -> true);
    handler.addNode(Commands.literal("off"));
    handler.addValueExtractorToLastNode(context -> false);
});
```

| `ArgumentNodeHandler` | Use |
|---|---|
| `addNode(builder)` | adds a node. Several make alternative branches |
| `addValueExtractor(context -> value)` | reads the value for branches without their own. May throw `CommandSyntaxException` |
| `addValueExtractorToLastNode(context -> value)` | the value for the branch just added |
| `name(annotationName)` | the annotation's name, or the parameter name if blank |
| `getAutoGeneratedArgumentName()` | the parameter name |
| `getBuildContext()` | for item, block and registry arguments |
| `getParameter()` | the reflected `Parameter` |

Later registrations override earlier ones, including built-ins. Lookup tries the exact type first, then registered supertypes.

## Building on another dispatcher

`CommandBuilder.build` puts a command class on any dispatcher:

```java
CommandDispatcher<CommandSourceStack> dispatcher = new CommandDispatcher<>();
CommandBuilder.build(HealCommand.class, dispatcher, CommandBuildContext.simple(level.registryAccess(), level.enabledFeatures()));
int result = dispatcher.execute("heal @s 4", player.createCommandSourceStack().withPermission(2));
```
