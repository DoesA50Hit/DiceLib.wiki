A hologram is a panel in the world that only chosen players see. `viewers` decides who sees it and `interactors` who can press its buttons (by aiming and right-clicking). A mob panel is a small HUD panel tied to a mob. Both are controlled by the server.

## A hologram

`Holograms.at(level, pos)` starts a builder at the panel's centre and `spawn()` shows it. `content(p -> ...)` lists its parts top to bottom.

```java
public final class PartyBoard {
    public static Hologram open(ServerLevel level, Vec3 wall) {
        JsonObject leave = new JsonObject();
        leave.addProperty("command", "tag @s remove party");
        JsonObject leader = new JsonObject();
        leader.addProperty("flag", "party_leader");
        return Holograms.at(level, wall)
                .facing(Direction.NORTH)
                .width(150)
                .range(16)
                .viewers(Audience.anyOf(Audience.tagged("party"), Audience.permission(2)))
                .interactors(Audience.tagged("party"))
                .content(p -> p.title(Component.literal("Drowned Halls"))
                        .text("party", Component.literal("Party: 1/4"))
                        .divider()
                        .button("descend", Component.literal("Descend"), PartyBoard::descend, List.of(UiActions.ref("dicelib:flag", leader)))
                        .button("leave", Component.literal("Leave the party"), UiActions.ref("dicelib:command", leave)))
                .spawn();
    }

    public static void joined(Hologram board, int members) {
        board.text("party", Component.literal("Party: " + members + "/4"));
    }

    private static void descend(ServerPlayer leader, Hologram board) {
        board.update(p -> p.title(Component.literal("Drowned Halls")).text(Component.literal("The way down is open.")));
    }
}
```

| Builder call | Does |
|---|---|
| `billboard()` | faces each viewer, staying upright (default) |
| `facing(yaw)`, `facing(direction)`, `facingToward(point)` | fixed facing, like a sign. `facingToward` turns once and stays |
| `follow(entity, offset)` | follows an entity and is removed with it |
| `width(pixels)` | width in GUI pixels (140). Height comes from the parts |
| `scale(scale)` | 1 is 64 pixels per block |
| `range(blocks)` | view distance (24) |
| `viewers(audience)`, `interactors(audience)` | who sees it and who can press buttons ([Audiences](#audiences)) |
| `style(id)` | a look or custom UI ([Looks and Custom UIs](Looks-and-Custom-UIs)) |
| `data(tag)` | a `CompoundTag` sent to clients, for custom UIs |
| `lifetime(ticks)`, `idleTimeout(ticks)` | removed after a time, or after no button presses for a time |
| `tiedTo(player)`, `tiedTo(player, condition)` | removed when the player logs out, or when the condition fails |
| `onRemove((hologram, reason) -> ...)` | runs once when removed |
| `onMessage((player, hologram, action, data) -> ...)` | receives messages from a custom screen ([Hologram screens](Looks-and-Custom-UIs#hologram-screens)) |
| `saved()` | persists with the level ([Saved holograms](#saved-holograms-and-templates)) |

A spawned `Hologram` can be changed with `update(p -> ...)`, `set(key, part)`, `text(key, text)`, `bar(key, value)`, `move(pos)`, `viewers(audience)`, `interactors(audience)`, `data(tag)` and `data(player, tag)` (one viewer only). `remove()` removes it and `viewers()` lists current viewers. `Holograms.get(level, id)`, `all(level)` and `nearest(level, pos, within)` look holograms up.

Viewers are rechecked every 10 ticks. Audience changes apply immediately. Clients stop drawing past 48 blocks.

Fixed holograms show their mirrored back from behind, and their buttons still work. Templates use `"billboard"` and `"yaw"`.

## Removal

Holograms made in code last until `remove()` or a server stop, and saved ones until `remove()`. The timers and ties above can be combined, and the first to trigger wins. They're checked every 10 ticks.

On a spawned hologram, `lifetime(ticks)` and `idleTimeout(ticks)` restart the timer (0 disables it). `keepAlive()` resets the idle timer, `expiresIn()` gives ticks left (-1 for never) and `tie()` returns the tie. Saved holograms keep their timers through restarts, paused while the server is off. A saved hologram tied to a player waits for them to log back in.

`onRemove` gets a `Hologram.RemoveReason`: `REMOVED`, `EXPIRED`, `IDLE`, `ENTITY_GONE`, `OWNER_GONE` or `CONDITION_FAILED`. `Holograms.HologramRemovedEvent` fires afterwards for all holograms, including saved ones. Neither fires on server stop or level unload.

```java
public final class PathChoice {
    public static Hologram open(ServerPlayer player) {
        Vec3 eyes = player.getEyePosition();
        Vec3 spot = eyes.add(player.getLookAngle().multiply(1, 0, 1).normalize().scale(2));
        JsonObject quest = new JsonObject();
        quest.addProperty("flag", "on_crossroads_quest");
        return Holograms.at(player.serverLevel(), spot)
                .facingToward(eyes)
                .viewers(Audience.players(player))
                .idleTimeout(600)
                .tiedTo(player, UiActions.ref("dicelib:flag", quest))
                .content(p -> p.title(Component.literal("Choose a path"))
                        .button("left", Component.literal("Left"), (chooser, menu) -> choose(chooser, menu, "left"))
                        .button("right", Component.literal("Right"), (chooser, menu) -> choose(chooser, menu, "right")))
                .onRemove((menu, reason) -> {
                    if (reason == Hologram.RemoveReason.IDLE) player.sendSystemMessage(Component.literal("The choice fades."));
                })
                .spawn();
    }

    private static void choose(ServerPlayer player, Hologram menu, String path) {
        player.sendSystemMessage(Component.literal("You take the " + path + " path."));
        UiActions.setFlag(player, "on_crossroads_quest", false);
        menu.remove();
    }

    private PathChoice() {
    }
}
```

## Parts

| Builder | JSON | Shows |
|---|---|---|
| `title(text)` | `{"type": "title", "text": ...}` | a centred heading |
| `text(text)`, `text(key, text)` | `{"type": "text", "key": ..., "text": ...}` | wrapped text |
| `button(id, text, handler)`, `button(id, text, action)` | `{"type": "button", "id": ..., "text": ..., "action": ...}` | a button, with optional conditions last (`"if"` in JSON) |
| `item(item, text)` | `{"type": "item", "item": {"id": ...}, "text": ...}` | an item with text |
| `bar(key, text, value, max, color)` | `{"type": "bar", "key": ..., "value": 3, "max": 10, "color": "#3ca0ff"}` | a labelled bar |
| `health()` | `{"type": "health"}` | the followed mob's health |
| `divider()`, `spacer(height)` | `{"type": "divider"}`, `{"type": "spacer", "height": 4}` | a line or a gap |
| `row(r -> ...)` | `{"type": "row", "parts": [...]}` | parts side by side |

A button runs a handler `(player, hologram) -> ...` or a `UiActions` call ([Dialogue › Actions and conditions](Dialogue#actions-and-conditions)). It's greyed out for players who fail its conditions or aren't interactors.

## Audiences

An `Audience` picks players, without any distance check.

| Java | JSON | Matches |
|---|---|---|
| `Audience.everyone()` | `{"type": "everyone"}` | every player |
| `Audience.players(...)` | `{"type": "players", "players": ["<uuid>"]}` | specific players |
| `Audience.team(name)` | `{"type": "team", "team": "red"}` | a scoreboard team |
| `Audience.tagged(tag)` | `{"type": "tagged", "tag": "party"}` | players with that tag |
| `Audience.permission(level)` | `{"type": "permission", "level": 2}` | players with that permission level |
| `Audience.condition(id, args)` | `{"type": "condition", "condition": {"id": ...}}` | players passing a registered condition |
| `Audience.allOf(...)`, `anyOf(...)`, `not(...)` | `{"type": "all_of", "of": [...]}`, `any_of`, `not` | combinations |
| `Audience.of(predicate)` | none | anything, not saveable |

## Clicks

The server validates every click (hologram unchanged, player is a viewer and interactor, within 8 blocks, conditions pass), then fires `Holograms.HologramEvent.Click` (cancellable) and runs the button. Right-clicks on a panel never reach the block behind it.

## Saved holograms and templates

`saved()` holograms persist with the level. Their buttons must use `UiActions`, audiences can't use predicates, and they can't follow entities or have `onRemove`/`onMessage` listeners. `spawn()` throws otherwise.

Templates live at `data/<namespace>/dicelib/holograms/<path>.json`. `Holograms.fromTemplate(level, pos, id)` returns a builder from one.

```json
{
  "width": 140,
  "range": 24,
  "billboard": true,
  "style": "dicelib:default",
  "viewers": {"type": "everyone"},
  "interactors": {"type": "permission", "level": 2},
  "parts": [
    {"type": "title", "text": "Arena"},
    {"type": "text", "key": "round", "text": "Round 1"},
    {"type": "button", "id": "next", "text": "Next round", "action": {"id": "dicelib:command", "command": "function example:next_round"}}
  ]
}
```

Only `parts` is required. `yaw` sets the facing when `"billboard": false`, and `"lifetime"` and `"idle_timeout"` set timers in ticks.

## Mob panels

`MobPanels.on(mob)` builds a panel and `show()` shows it, replacing any existing one. See [Dialogue › Spoken lines](Dialogue#spoken-lines) for an example.

| Builder call | Does |
|---|---|
| `beside()` | next to the mob with corner brackets (default) |
| `pinned(corner)` | in `TOP_LEFT`, `TOP_RIGHT`, `MIDDLE_LEFT` or `MIDDLE_RIGHT`, with a line to the mob |
| `to(audience)`, `range(blocks)` | who sees it and how far (32) |
| `title(text)`, `icon(item)`, `mobIcon()` | heading (default: mob name) and icon |
| `health()` | the mob's health, read client side |
| `line(key, text)`, `bar(key, text, value, max, color)`, `parts(p -> ...)` | content below the heading ([Parts](#parts)) |
| `throughWalls(false)` | hidden when the mob is out of sight |
| `color(argb)`, `width(pixels)`, `style(id)` | bracket colour, width (110) and look |

The returned `MobPanel` has `set(key, text)`, `bar(key, value)`, `part(key, part)`, `title`, `icon`, `pinned`, `beside`, `to` and `hide()`. Changes are batched per tick. It's removed when the mob dies or leaves. `MobPanels.get(mob)` finds it.

## Commands

Permission level 2, nodes `dicelib.command.hologram.<action>`.

| Command | Does |
|---|---|
| `/dicelib hologram place <template> [saved]` | places a template in front of you |
| `/dicelib hologram place <template> billboard\|fixed [saved]` | the same with forced facing |
| `/dicelib hologram face <id>\|nearest billboard\|fixed` | changes a hologram's facing |
| `/dicelib hologram list` | holograms in this dimension, with timers |
| `/dicelib hologram templates` | every template |
| `/dicelib hologram remove <id>`, `remove nearest` | removes one |
