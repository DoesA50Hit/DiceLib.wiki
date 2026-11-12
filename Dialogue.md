`Speech` shows spoken lines as subtitles above the hotbar, optionally with a bubble over the speaker. `Dialogues` runs conversation trees from datapack JSON. Both run on the server. Their appearance comes from [Looks and Custom UIs](Looks-and-Custom-UIs).

## Spoken lines

`Speech.of(entity, text)` is a line said by an entity, using its name and position. `Speech.of(name, text)` has no entity and is heard around a spot (`at(level, pos)`) or by specific players (`to(players)`). `send()` sends it and returns who received it.

```java
public final class BossTaunts {
    public static MobPanel showPanel(LivingEntity boss) {
        return MobPanels.on(boss)
                .range(48)
                .pinned(MobPanels.Corner.TOP_LEFT)
                .title(Component.literal("The Hollow King"))
                .icon(new ItemStack(Items.WITHER_SKELETON_SKULL))
                .health()
                .line("phase", Component.literal("Phase 1"))
                .bar("rage", Component.literal("Rage"), 0, 100, 0xFFC03030)
                .show();
    }

    public static void opening(LivingEntity boss) {
        Speech.of(boss, Component.literal("Another crown-seeker. Kneel, or be knelt."))
                .bubble()
                .voice(SoundEvents.WITHER_AMBIENT, 1.4f)
                .send();
    }

    public static void phaseTwo(LivingEntity boss, MobPanel panel) {
        Speech.of(boss, Component.literal("Enough. No more holding back."))
                .range(48).bubble().interrupt().voice(SoundEvents.WITHER_AMBIENT, 1.1f).send();
        panel.set("phase", Component.literal("Phase 2")).bar("rage", 100);
    }
}
```

| Call | Does |
|---|---|
| `range(blocks)` | how far the line reaches (default 32) |
| `audience(audience)` | filters players in range ([Holograms › Audiences](Holograms#audiences)) |
| `to(players)` | exactly these players, ignoring range and audience |
| `at(level, pos)` | where a speakerless line is said |
| `name(text)` | overrides the shown name |
| `bubble()` | adds a bubble over the speaker |
| `portrait(item)`, `speakerPortrait()` | an item or the speaker's head beside the name |
| `voice(sound, pitch)` | a blip while the text types |
| `ticks(ticks)` | how long it stays after typing (default 40 + 1 per character) |
| `interrupt()` | replaces the current line and clears the queue |
| `style(id)` | a look or custom UI ([Looks and Custom UIs](Looks-and-Custom-UIs)) |
| `recipients()` | who `send()` would reach |

Clients queue up to eight lines. Players can set `speech.bubbles` and `speech.typeSpeed` (characters per second, default 45, 0 for instant) in `config/dicelib-client.toml`.

## Dialogue trees

A tree lives at `data/<namespace>/dicelib/dialogues/<path>.json` with id `<namespace>:<path>`. Each node shows its lines, runs its actions, then offers choices. A node without choices goes to `next` or ends.

```json
{
  "speaker": "The Ferryman",
  "portrait": "speaker",
  "voice": "minecraft:entity.villager.ambient",
  "range": 8,
  "overhear": 12,
  "start": "greet",
  "nodes": {
    "greet": {
      "lines": ["Evening, {player}.", "Crossing costs one emerald."],
      "choices": [
        {"text": "Here, one emerald", "next": "paid",
         "if": [{"id": "dicelib:has_item", "item": "minecraft:emerald"}], "locked": true},
        {"text": "Is it safe at night?", "next": "night", "if": [{"id": "mymod:example_is_night"}]},
        {"text": {"translate": "dialogue.example.bye"}, "end": true}
      ]
    },
    "paid": {
      "lines": ["Hold on to that ticket."],
      "actions": [{"id": "dicelib:take", "item": "minecraft:emerald"}, {"id": "mymod:example_ferry_ticket"}],
      "end": true
    },
    "night": {
      "lines": [{"speaker": "A voice from the reeds", "line": "No."}],
      "close": false,
      "next": "greet"
    }
  }
}
```

| Field | Means |
|---|---|
| `speaker` | the shown name. Defaults to the speaker entity's name |
| `portrait` | `"speaker"`, an item id, or omitted |
| `voice`, `pitch` | typing sound and pitch (1) |
| `style` | a look or custom UI id (`dicelib:default`) |
| `range` | how far the player can move from the speaker before it ends (8) |
| `overhear` | radius in which other players see the lines as subtitles (0) |
| `start` | the first node (`"start"`) |
| `nodes` | node name to node |

| Node field | Means |
|---|---|
| `lines` | shown one at a time. `{"speaker": ..., "line": ...}` overrides the speaker for one line |
| `actions` | run when the node opens |
| `choices` | offered after the lines |
| `next` | the next node if there are no choices |
| `end` | `true` ends after this node |
| `close` | `false` disables Escape here |

| Choice field | Means |
|---|---|
| `text` | button text |
| `next`, `end` | where it leads. With neither, the choices show again |
| `if` | conditions that must all pass, otherwise hidden |
| `locked` | `true` shows failed choices greyed out instead of hiding them |
| `actions` | run when picked |

Text is any vanilla text component. Hidden choices never reach the client. `/dicelib dialogue list` reports missing nodes and unregistered actions or conditions.

### Placeholders

`{player}` and `{speaker}` are replaced on the server, in plain strings, `"text"` objects and translation `"with"` arguments:

```json
{"translate": "dialogue.mymod.toll", "with": ["{player}", "{mymod:coins}"]}
```
`Dialogues.placeholder(name, (player, speaker) -> ...)` registers your own at startup. Return null to leave it as written. Names are lower case and should start with your mod id.

```java
Dialogues.placeholder("mymod:coins", (player, speaker) -> Component.literal(String.valueOf(Coins.of(player))));
```
### Starting and ending

| Call | Does |
|---|---|
| `Dialogues.start(player, id)` | starts a tree with no speaker or range check |
| `Dialogues.start(player, id, speaker)` | with a speaker. Ends if the speaker dies or the player leaves `range` |
| `Dialogues.start(player, id, speaker, node)` | from a specific node |
| `Dialogues.bind(entity, id)`, `unbind(entity)`, `bound(entity)` | right-clicking the entity starts the tree. Saved with the entity |
| `Dialogues.end(player)` | ends it |
| `Dialogues.active(player)` | the current session (`tree()`, `node()`, `speaker()`, `step()`) or null |
| `Dialogues.register(tree)` | a tree built in code, taking priority over a datapack one with the same id |

Right-clicking a bound entity replaces its normal interaction. Sneaking skips it. Starting a new dialogue ends the old one, and dialogues end when the player dies, logs out or changes dimension.

### The screen

The box sits at the bottom of the screen without pausing the game. Click, Space or Enter advances lines. Choices are picked by clicking or pressing 1 to 9. Escape closes it unless the node disables that. A custom dialogue UI replaces this screen ([Looks and Custom UIs › Dialogue](Looks-and-Custom-UIs#dialogue)). Stale or double clicks are ignored.

### Actions and conditions

Actions and conditions are registered in `UiActions` by id and used by dialogue choices, nodes, hologram buttons and audiences. In JSON, `"id"` names one and the other keys are its arguments.

| Built-in action | Arguments | Does |
|---|---|---|
| `dicelib:command` | `command`, `permission` (2) | runs a command as the player at that permission level |
| `dicelib:give`, `dicelib:take` | `item`, `count` (1) | gives or takes items |
| `dicelib:flag`, `dicelib:unflag` | `flag` | sets or clears a saved flag on the player |
| `dicelib:sound` | `sound`, `volume`, `pitch` | plays a sound to the player |
| `dicelib:dialogue` | `dialogue`, `node` | switches to another tree with the same speaker |
| `dicelib:close` | | ends the dialogue |

| Built-in condition | Arguments | Passes when |
|---|---|---|
| `dicelib:has_item` | `item`, `count` (1) | the player has that many |
| `dicelib:flag` | `flag` | the player has the flag |
| `dicelib:not` | `condition` | the inner condition fails |
| `dicelib:permission` | `level` (2) | the player has that permission level |

Register your own in your mod constructor. `UiActions.flagged(player, flag)` and `setFlag(player, flag, on)` access flags from code.

```java
@EventBusSubscriber(modid = MyMod.MODID)
public final class FerrymanDialogue {
    public static final ResourceLocation TREE = MyMod.id("example/ferryman");

    public static void init() {
        UiActions.action(MyMod.id("example_ferry_ticket"), (player, context, args) -> {
            ItemStack ticket = new ItemStack(Items.PAPER);
            ticket.set(DataComponents.CUSTOM_NAME, Component.literal("Ferry Ticket"));
            player.getInventory().add(ticket);
        });
        UiActions.condition(MyMod.id("example_is_night"), (player, context, args) -> player.level().isNight());
    }

    public static void hire(Entity ferryman) {
        Dialogues.bind(ferryman, TREE);
    }

    @SubscribeEvent
    static void onEnd(DialogueEvent.End event) {
        if (event.getSession().tree().id().equals(TREE) && event.getReason() == EndReason.TOO_FAR) {
            event.getServerPlayer().sendSystemMessage(Component.literal("The ferryman shrugs and goes back to his oars."));
        }
    }
}
```

`context` has `level()`, `speaker()`, `dialogue()` and `node()` for trees, and `hologram()` for holograms. Unknown ids do nothing and are logged once.

### Events

Server side.

| Event | Cancellable | Fires |
|---|---|---|
| `Dialogues.DialogueEvent.Start` | yes | before a tree starts: `getTree()`, `getSpeaker()`, `getNode()` |
| `Dialogues.DialogueEvent.Node` | no | when a node opens, before its actions |
| `Dialogues.DialogueEvent.Choice` | yes | when a choice is picked, before its actions: `getChoice()`, `getIndex()` |
| `Dialogues.DialogueEvent.End` | no | when it ends: `getReason()` is `FINISHED`, `CLOSED`, `ENDED`, `REPLACED`, `SPEAKER_GONE`, `TOO_FAR`, `PLAYER_GONE` or `BROKEN` |

## Commands

Permission level 2, nodes `dicelib.command.dialogue.<action>`.

| Command | Does |
|---|---|
| `/dicelib dialogue start <targets> <dialogue>` | starts a tree with no speaker |
| `/dicelib dialogue start <targets> <dialogue> at <node>` | from a node |
| `/dicelib dialogue start <targets> <dialogue> by <speaker>` | with a speaker |
| `/dicelib dialogue end <targets>` | ends their dialogues |
| `/dicelib dialogue bind <entity> <dialogue>`, `unbind <entity>` | binds or unbinds a right-click |
| `/dicelib dialogue list` | every tree, its node count and any problems |
| `/dicelib dialogue say <range> <text>` | a spoken line from the caller |

```mcfunction
/dicelib dialogue bind @e[type=villager,limit=1,sort=nearest] example/ferryman
/dicelib dialogue say 16 The bridge is out.
```
