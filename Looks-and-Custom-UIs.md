Holograms, mob panels, the dialogue box, subtitles and speech bubbles each take a style id like `dicelib:default`. The client checks for a custom UI (`CustomUis`) registered under that id for the surface, and otherwise uses a look (`Looks`). Unknown ids fall back to `dicelib:default`. Built-in ids are in `ui.UiLooks`. Register looks and custom UIs during `FMLClientSetupEvent`.

| Surface | Set with |
|---|---|
| hologram | `Holograms...style(id)`, or `"style"` in a template |
| mob panel | `MobPanels...style(id)` |
| spoken line | `Speech...style(id)` |
| dialogue tree | `"style"` in its file |

## Looks

A `Look` holds colours and backgrounds for every surface. Built in: `UiLooks.DEFAULT` (vanilla-style panels) and `UiLooks.GLASS` (dark glass with cyan edges).

| Part | Draws |
|---|---|
| `hologram`, `mobPanel`, `dialogue`, `subtitle`, `bubble` | each surface's box: a `Background`, `padding` and `gap` |
| `title`, `text`, `dim` | headings, body text and secondary text |
| `subtitleSpeaker`, `subtitleText`, `bubbleText` | subtitle and bubble text |
| `divider` | divider colour |
| `bar`, `barHeight` | bar background and height |
| `button`, `buttonHeight`, `choiceHeight` | buttons and dialogue choices (normal, hovered, disabled) |

Text is `Look.Text(color, shadow)` with ARGB colours.

| Background | Is |
|---|---|
| `Background.panel()` | vanilla's window panel |
| `Background.inset()` | a sunken box like an inventory slot |
| `Background.rect(color)` | a flat colour |
| `Background.rounded(fill, radius, border, borderColor)` | rounded corners with an optional border |
| `Background.sprite(id)` | a GUI sprite from `textures/gui/sprites/`, nine-sliced per its `.mcmeta` |
| `Background.NONE` | nothing |

Any `(graphics, x, y, width, height) -> ...` lambda also works as a background.

```java
Looks.register(MyMod.id("parchment"), Looks.DEFAULT.toBuilder()
        .hologram(new Look.Box(Look.Background.sprite(MyMod.id("parchment")), 8, 4))
        .dialogue(new Look.Box(Look.Background.sprite(MyMod.id("parchment")), 8, 6))
        .title(new Look.Text(0xFF5A3A10, false))
        .text(new Look.Text(0xFF3B2A14, false))
        .divider(0x405A3A10)
        .build());
```
`backgrounds(background)` replaces every box's background while keeping padding and gap.

## Custom UIs

`CustomUis` replaces DiceLib's drawing for one surface under an id.

| Register | Gets | Returns |
|---|---|---|
| `CustomUis.hologram(id, hologram -> ...)` | `HologramPayload`: `width()`, `panel()`, `disabled()`, `data()`, `follow()` | a `PanelUi` |
| `CustomUis.mobPanel(id, panel -> ...)` | `MobPanelPayload`: `entity()`, `title()`, `body()`, `width()`, `color()` | a `PanelUi` |
| `CustomUis.dialogue(id, node -> ...)` | the first `DialogueNodePayload` | a `Screen` implementing `DialogueScreen.View` |
| `CustomUis.speech(id, (graphics, line, typed, bubble, partialTick) -> ...)` | the current line, typed text and bubble position | draws every frame |

### Holograms and mob panels

`PanelUi` draws in GUI pixels from its top left:

| Method | Does |
|---|---|
| `width()`, `height()` | size |
| `render(graphics, mouseX, mouseY, partialTick)` | draws it. On holograms the mouse is the crosshair position |
| `buttonAt(mouseX, mouseY)` | the button id at a point, or null |
| `tick()` | each client tick. Return true to redraw a hologram |
| `mouseClicked(mouseX, mouseY, button)` | left (0) or right (1) click on a hologram |
| `mouseScrolled(mouseX, mouseY, amount)` | scroll on a hologram. Return true to block hotbar scrolling |
| `update(newer)` | the server resent the hologram. Return true to keep this instance |
| `animated()` | true redraws every frame |
| `removed()` | the hologram is gone |

Holograms are drawn to a texture and redrawn on `tick()` or crosshair movement. Mob panels draw every frame. Clicks still go through the server's checks, so `buttonAt` must return a real button id from the panel. Extra data goes in the hologram's `data` tag.

```java
// server
CompoundTag data = new CompoundTag();
data.putInt("number", 42);
Holograms.at(level, pos).style(MyMod.id("ticket")).data(data).width(150)
        .content(p -> p.title(Component.literal("Ferry to the Isle")).button("claim", Component.literal("Claim"), MyFerry::claim))
        .spawn();
```
```java
// client
CustomUis.hologram(MyMod.id("ticket"), hologram -> new PanelUi() {
    final int number = hologram.data().getInt("number");
    final Component title = hologram.panel().parts().getFirst() instanceof HologramPanel.Title t ? t.text() : Component.empty();

    public int width() { return hologram.width(); }
    public int height() { return 44; }

    public void render(GuiGraphics graphics, int mouseX, int mouseY, float partialTick) {
        Font font = Minecraft.getInstance().font;
        graphics.fill(0, 0, width(), 44, 0xFFF2E3B6);
        graphics.drawString(font, "#" + number, 4, 18, 0xFF5A3A0A, false);
        graphics.drawString(font, title, 36, 6, 0xFF3A2A0A, false);
        graphics.fill(36, 24, width() - 6, 38, "claim".equals(buttonAt(mouseX, mouseY)) ? 0xFF6A8A2A : 0xFF4A6A1A);
        graphics.drawCenteredString(font, "Claim", 36 + (width() - 42) / 2, 27, 0xFFFFFFFF);
    }

    public String buttonAt(int x, int y) {
        return x >= 36 && x < width() - 6 && y >= 24 && y < 38 ? "claim" : null;
    }
});
```
`PanelRenderer` is DiceLib's default `PanelUi` and can be wrapped.

### Hologram screens

Extend `HologramScreen` (in `client.hologram`) to build a hologram like a vanilla `Screen`. The crosshair acts as the mouse, and vanilla widgets like `Button`, `EditBox` and `Checkbox` work.

```java
public final class ShopScreen extends HologramScreen {
    public static final ResourceLocation ID = MyMod.id("shop");
    private static final ResourceLocation BACKGROUND = MyMod.id("textures/gui/shop.png");
    private EditBox amount;

    public ShopScreen(HologramPayload hologram) {
        super(hologram, 176, 96);
    }

    @Override
    protected void init() {
        amount = addRenderableWidget(new EditBox(font, 8, 44, 60, 18, Component.literal("Amount")));
        amount.setValue("1");
        addRenderableWidget(Button.builder(Component.literal("Buy"), button -> {
            CompoundTag order = new CompoundTag();
            order.putString("amount", amount.getValue());
            send("buy", order);
        }).bounds(76, 43, 50, 20).build());
        addRenderableWidget(Button.builder(Component.literal("Leave"), button -> press("leave")).bounds(8, 70, 50, 20).build());
    }

    @Override
    protected void renderBackground(GuiGraphics graphics, int mouseX, int mouseY, float partialTick) {
        graphics.blit(BACKGROUND, 0, 0, 0, 0, width, height, 256, 256);
        graphics.drawString(font, "Ferry tickets", 8, 8, 0xFF3A2A0A, false);
        graphics.drawString(font, "Coins: " + data().getInt("coins"), 8, 24, 0xFF5A3A0A, false);
    }
}
```
Register with `CustomUis.hologram(ShopScreen.ID, ShopScreen::new)`.

| `HologramScreen` | Does |
|---|---|
| `super(hologram, width, height)` | size in GUI pixels. The server's `width(...)` is ignored |
| `init()` | adds widgets. Runs before the first draw and on `rebuild()` |
| `addRenderableWidget(widget)`, `addRenderableOnly(...)`, `addWidget(...)`, `clearWidgets()` | as on a vanilla screen |
| `renderBackground(graphics, mouseX, mouseY, partialTick)` | drawn under the widgets |
| `press(buttonId)` | presses a panel button through the server's checks. False if disabled |
| `send(action, tag)` | sends a message to the hologram's `onMessage` on the server |
| `data()`, `hologram()` | the data tag and full payload |
| `onData(tag)` | the server resent the hologram. Call `rebuild()` if widgets depend on data |
| `type(editBox)` | gives an edit box keyboard focus |
| `redraw()`, `animated(true)` | redraw next frame, or every frame |
| `onTick()` | each client tick |

There's no dragging, so sliders jump to where they're clicked. Clicking a text box opens a transparent typing screen.

`send` only arrives from viewers and interactors within reach. The client chooses the action and tag, so validate them:

```java
public final class ShopCounter {
    private static final String COINS = "mymod_coins";

    public static Hologram open(ServerLevel level, Vec3 at, ServerPlayer customer) {
        Hologram shop = Holograms.at(level, at).style(MyMod.id("shop"))
                .content(p -> p.button("leave", Component.literal("Leave"), (player, hologram) -> hologram.remove()))
                .onMessage(ShopCounter::message)
                .spawn();
        showCoins(shop, customer);
        return shop;
    }

    private static void message(ServerPlayer player, Hologram shop, String action, CompoundTag data) {
        if (!action.equals("buy")) return;
        int amount;
        try {
            amount = Integer.parseInt(data.getString("amount"));
        } catch (NumberFormatException e) {
            return;
        }
        int coins = player.getPersistentData().getInt(COINS);
        if (amount < 1 || amount > 64 || amount > coins) return;
        player.getPersistentData().putInt(COINS, coins - amount);
        player.getInventory().add(new ItemStack(Items.PAPER, amount));
        showCoins(shop, player);
    }

    private static void showCoins(Hologram shop, ServerPlayer player) {
        CompoundTag own = new CompoundTag();
        own.putInt("coins", player.getPersistentData().getInt(COINS));
        shop.data(player, own);
    }

    private ShopCounter() {
    }
}
```
Saved holograms can't have `onMessage`. Use `Holograms.HologramEvent.Message` (cancellable, `getAction()`, `getData()`) instead.

### Dialogue

A custom dialogue screen extends `Screen` and implements `DialogueScreen.View`:

| Method | Does |
|---|---|
| `style()` | the style id it was opened for |
| `show(node)` | the next node arrived |
| `endFromServer()` | the server ended the dialogue. Close without replying |

Reply with `DialogueScreen.reply(node, choice)`, where `choice` is a choice index, `Dialogues.ADVANCE` or `Dialogues.CLOSE`. Reply `CLOSE` from `removed()` when `node.canClose()`. The node has `name()`, the speaker's entity id, `lines()`, `choices()` (`open()` is false for locked ones), `canClose()`, `last()`, `voice()` and `portrait()`.

### Speech

A custom speech UI draws the current line on the HUD each frame. It gets the line (`name()`, `text()`, `portrait()`, `speaker()`), the `typed` text so far, and `bubble` (position and scale above the speaker, or null). Queueing, typing and voice are still handled by DiceLib.

```java
CustomUis.speech(MyMod.id("caption"), (graphics, line, typed, bubble, partialTick) -> {
    Font font = Minecraft.getInstance().font;
    int width = font.width(typed) + 12, x = (graphics.guiWidth() - width) / 2;
    graphics.fill(x, 8, x + width, 26, 0xC0201008);
    graphics.drawString(font, typed, x + 6, 13, 0xFFF4E2C0, false);
});
```
