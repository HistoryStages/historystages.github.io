---
title: visual.toml
description: "Lookup list for every key in visual.toml — what a player sees or hears."
sidebar_position: 2
---

# visual.toml

What a player sees or hears. Lives at `config/historystages/settings/visual.toml`, belongs to the
server, and is sent to every player who joins. →
[Config Files](/wiki/server/config-files) for how the three settings files relate ·
[gameplay.toml](/wiki/server/config-files/gameplay-toml) for what happens in the background.

This page is a lookup list. Each block links to the page that explains what it is for.

## `[visuals]`

![The config editor on its Visual tab](/img/editor/config-visual.webp)

→ Related: [Hidden Display](/wiki/stage-file/hidden-display) · [Research Scrolls](/wiki/in-game-tools/research/scrolls).

| Setting | Default | Description |
| :--- | :--- | :--- |
| `showTooltips` | `true` | Show information tooltips on locked items. |
| `showStageName` | `true` | If tooltips are enabled, name the required stage. |
| `showAllUntilComplete` | `true` | If an item belongs to several stages, list all of them until all are unlocked. |
| `showLockIcons` | `true` | Padlock overlay on locked items in inventories and JEI/EMI. |
| `showBoosterTooltips` | `true` | Tooltip on Research Pedestal booster blocks describing their speed/cost effect. |
| `showScrollTierTooltip` | `true` | Show the minimum required Pedestal tier on Research Scroll tooltips. |
| `openScrollBackdrop` | `60` | How far the world behind an open scroll is dimmed, in percent. `0` = not at all, `100` = black. |
| `showWelcomeMessage` | `true` | The welcome message shown to players when they join. |
| `showEditorButton` | `true` | The Stage Editor button in the pause menu. Operators can still open the editor with `/history debug editor`. |
| `groupInterchangeableStages` | `true` | List [interchangeable stages](/wiki/stage-file/interchangeable-stages) under a "One of:" line in the tooltip. Off, they are listed like any other stage. |

## `[structure_overlay]`

→ Explained on [Dimensions & Structures](/wiki/locking/world/dimensions-and-structures#structures).

| Setting | Default | Description |
| :--- | :--- | :--- |
| `structureBorderEnabled` | `true` | Render a force-field-style border on the walls of locked structures when you get close. |
| `structureBorderDistance` | `8.0` | How close, in blocks, before the border becomes visible. It fades in as you approach. Range 1.0–32.0. |
| `structureLockOverlayEnabled` | `true` | While standing inside a locked structure, tint the whole screen red. |
| `structureLockOverlayOpacity` | `0.30` | Opacity of that red overlay. Range 0.0–1.0. |

## `[zone_overlay]`

→ Explained on [Zones](/wiki/locking/world/zones).

Zones are areas a pack author draws themselves, and each one carries its own switch for whether it shows a wall or tints the screen at all. This block only answers **how much** — there is deliberately no second switch here that could contradict the zone's own.

| Setting | Default | Description |
| :--- | :--- | :--- |
| `zoneBorderDistance` | `8.0` | How close, in blocks, before a locked zone's wall becomes visible. It fades in as you approach. `0` turns the wall off entirely. Range 0.0–32.0. |
| `zoneLockOverlayOpacity` | `0.30` | Opacity of the red tint while you stand inside a locked zone. `0.0` turns it off. Range 0.0–1.0. |
| `zoneBorderFullView` | `false` | Draw the wall far past the usual few blocks, so a whole side is visible at once. It still fades with distance — the wall is worked out from the blocks in front of you, and the further it reaches the more of them there are. |
| `zoneBorderOutline` | `false` | Also draw a wireframe of every shape in a locked zone, fading in from about fifty blocks out. More use while laying a pack out than while playing one. |
| `zoneBorderColor` | `#E61414` | Colour of both the wall and the wireframe. |

Zones read these rather than the structure values above, because a pack can gate a whole region as a zone and a single hut as a structure, and wanting to see the region from further off says nothing about the hut.

## `[jade]` (requires Jade)

→ See [Mod Compatibility](/wiki/server/mod-compatibility).

| Setting | Default | Description |
| :--- | :--- | :--- |
| `showInfo` | `true` | Show stage information on locked blocks in the Jade overlay. |
| `showStageName` | `true` | If Jade info is enabled, name the required stage. |
| `showAllUntilComplete` | `true` | If a block belongs to several stages, list all of them until all are unlocked. |
| `groupInterchangeableStages` | `true` | Same as in `[visuals]`, for the Jade overlay. |

## `[dimension_lock]` and `[mob_lock]`

→ Explained on [Dimensions & Structures](/wiki/locking/world/dimensions-and-structures#dimensions) and [Entities & Spawns](/wiki/locking/creatures-and-trade/entities-and-spawns#attacklock).

Both blocks carry the same three keys; they control only the feedback, not the lock itself.

| Setting | Default | Description |
| :--- | :--- | :--- |
| `useActionbar` | `true` | Show a short message in the actionbar. |
| `showInChat` | `false` | Also send the message to chat. |
| `showStagesInChat` | `true` | If the chat message is on, list the required stages with it. |

## `[trade_lock]`

→ Explained on [Merchant Trades](/wiki/locking/creatures-and-trade/merchant-trades#what-the-player-sees).

Controls the notice shown **inside** the trade window when a merchant has nothing left to offer once the trade locks have been applied. Without it an emptied merchant is indistinguishable from a merchant who happens to have no stock, which reads as a bug.

| Setting | Default | Description |
| :--- | :--- | :--- |
| `showStagesInWindow` | `false` | Also name the stages holding the offers back. |

Off by default, unlike the dimension and mob switches. Those answer "why can I not go there", where naming the stage is the whole help; a merchant with nothing to offer is a puzzle some packs would rather keep as one.

## `[individual_stages]`

→ Explained on [Global vs Individual Stages](/wiki/start-here/global-vs-individual).

| Setting | Default | Description |
| :--- | :--- | :--- |
| `showSilverLockIcons` | `true` | Silver lock icon on items locked by individual stages. |
| `showIndividualTooltips` | `true` | Tooltip information for items locked by individual stages. |

## `[recipe_book]`

→ Explained on [Recipes](/wiki/locking/items-and-recipes/recipes#what-players-see).

| Setting | Default | Description |
| :--- | :--- | :--- |
| `hideLockedRecipesInBook` | `true` | Hide locked recipes from the **vanilla** recipe book at the crafting table. Covers both halves of recipe gating: a recipe id named on a stage, and an item whose locked actions include `recipe`. |

**This is a change from before 6.0.0**, where a locked recipe stayed visible in the book and simply refused to craft. Turning it off restores that. The book belongs to one player, so it is filtered per player — an individual stage reaches it.

## `[jei_hiding]`

→ Explained on [Recipes](/wiki/locking/items-and-recipes/recipes#what-players-see).

The section and the keys are named after JEI, but they drive EMI too.

| Setting | Default | Description |
| :--- | :--- | :--- |
| `hideLockedItemsInJei` | `false` | Remove locked items from the JEI and EMI ingredient panels entirely instead of marking them with a lock overlay. |
| `hideLockedRecipesInJei` | `false` | Hide locked recipes. JEI only catches vanilla recipe types by their output, brewing included since 6.3.0; EMI hides every recipe the lock overlay would mark. |
| `lockedItemMultiStagePolicy` | `STRICT` | How items assigned to several stages behave. `STRICT` = locked while any assigned stage is still locked. `LENIENT` = unlocked as soon as any assigned stage is. |
| `showLockOverlay` | `true` | Darken locked recipes in JEI and EMI and block hovering their slots. Off, a locked recipe looks like any other; hiding it is still `hideLockedRecipesInJei`. <Since v="6.2.0" /> |
| `lockOverlayExemptions` | none | JEI and EMI categories the recipe lock leaves alone entirely: no overlay, hover works, nothing hidden. `create:mixing` names one category, `create` every category of that mod. For pages that only show where things come from. Just Enough Resources is always left alone. <Since v="6.2.0" /> |

In the [config editor](/wiki/in-game-tools/in-game-editor#the-config-editor) `lockOverlayExemptions` is a picker over the categories JEI or EMI actually has, grouped by mod, with a **Whole mod** option per mod. Entries for mods that are not installed are kept when you save.

## `[slot_lock]`

→ Explained on [Slots](/wiki/locking/items-and-recipes/slots#the-tooltip). <Since v="6.2.0" />

The tooltip shown when a player hovers a locked slot in `overlay` mode.

| Setting | Default | Description |
| :--- | :--- | :--- |
| `showTooltip` | `true` | Show the tooltip at all. |
| `tooltipLines` | built-in defaults | Which lines it shows (title, the entry's hint, the required stages), in which order, with which text and colour. Easiest to edit with the layout editor under **Slot Lock** in the config editor. |
| `showAllUntilComplete` | `true` | While several stages gate one slot, list all of them with their status, not only the missing ones. |

## `[notifications]`

![The moment a stage opens: a toast in the corner and a line in chat](/img/ingame/unlock-toast.webp)

| Setting | Default | Description |
| :--- | :--- | :--- |
| `broadcastChat` | `true` | Broadcast unlock messages to everyone on the server. |
| `unlockMessageFormat` | `"&aNew Era: {stage}"` | Format of the global unlock message. Supports `{stage}` and `&`-style colour codes. |
| `useActionbar` | `true` | Show unlock messages in the actionbar. |
| `useSounds` | `true` | Play a notification sound on unlock. |
| `useToasts` | `true` | Show an advancement-style toast on unlock. |
| `defaultStageIcon` | `"minecraft:book"` | Item used as the toast icon when a stage specifies no `icon` of its own. |

## `[notifications.individual]`

The same five settings again, for per-player stages. They are nested under `[notifications]` rather than kept in their own block so the two reaches sit side by side.

| Setting | Default | Description |
| :--- | :--- | :--- |
| `broadcastChat` | `true` | Broadcast individual unlock messages. |
| `unlockMessageFormat` | `"&a{player} unlocked: {stage}"` | Format of the individual unlock message. Supports `{player}` and `{stage}`. |
| `useActionbar` | `true` | Actionbar message on an individual unlock. |
| `useSounds` | `true` | Sound on an individual unlock. |
| `useToasts` | `true` | Toast on an individual unlock. |

## `[lock_messages]`

<Gallery items={[
  {src: "/img/ingame/message-block.webp", alt: "Using a locked block", wide: true},
  {src: "/img/ingame/message-creature.webp", alt: "Interacting with a locked creature", wide: true},
]} />

→ Related: [Hidden Display](/wiki/stage-file/hidden-display).

Overrides for the actionbar/chat messages shown when a player interacts with locked content. Each defaults to an empty string, which falls back to the built-in translation key — so existing localisations are preserved unless overridden. Override strings support `&`-style colour codes and, since 6.2.0, placeholders for what the player ran into — the table names which ones each message takes. Names are filled in the player's own language and keep the colour that was active before them. `{stage}` names only the stages blocking that exact action, and shows `???` for a stage that [hides its lock hints](/wiki/stage-file/hidden-display). The config editor offers the placeholders as chips next to each field.

| Setting | Falls back to | Shown when |
| :--- | :--- | :--- |
| `itemLocked` | `message.historystages.item_locked` | Interacting with a locked item. Takes `{item}`, `{stage}`. |
| `fluidLocked` | `message.historystages.fluid_locked` | Taking a locked fluid out of the world. Takes `{fluid}`, `{stage}`. |
| `tradeLocked` | `message.historystages.trade_locked` | A merchant has nothing left once the trade locks have been applied. |
| `blockLocked` | `message.historystages.block_locked` | Interacting with a locked block. Takes `{block}`, `{stage}`. |
| `cropLocked` | `message.historystages.crop_locked` | Bonemeal is refused on a [locked plant](/wiki/locking/world/plants). Takes `{block}` (the plant), `{stage}`. <Since v="6.3.0" /> |
| `entityItemLocked` | `message.historystages.entity_item_locked` | Interacting with armor stands or item frames holding locked items. Takes `{item}` (the displayed item), `{stage}`. |
| `enchantmentLocked` | `message.historystages.enchantment_locked` | Applying a locked enchantment via an anvil or enchanting table. Takes `{enchantment}`, `{item}`, `{stage}`. |
| `recipeLocked` | `message.historystages.recipe_locked` | Clicking a locked recipe in the recipe book. Takes `{item}` (what the recipe makes), `{stage}`. |
| `dimensionUnknown` | `message.historystages.dimension_unknown` | Entering a locked dimension. Takes `{dimension}`, `{stage}`. |
| `mobUnknown` | `message.historystages.mob_unknown` | Attacking a locked mob. Takes `{mob}`, `{stage}`. |
| `stageBlocked` | built-in text | A stage cannot be unlocked because a [logic block](/wiki/stage-file/logic-blocks#blocked-while) blocks it. `{stage}` is its name. |
| `stageRevoked` | built-in text, naming the cause | The toast when a [Revoke when](/wiki/stage-file/logic-blocks#revoke-when) block takes a stage away. `{stage}` is its name. |

## `[stage_logic]`

→ Explained on [Logic Blocks](/wiki/stage-file/logic-blocks).

| Setting | Default | Description |
| :--- | :--- | :--- |
| `blockedDisplay` | `REASON` | `REASON` lists the conditions that block a stage (pedestal, graph, tooltip); `PLAIN` only says that it is blocked. |
| `showInactiveCostHints` | `true` | Show "Would be cheaper while ..." hints for cost blocks whose condition does not hold yet. Cost changes in effect are always shown. |
| `showRevokeWarningOnStage` | `true` | Warn on a stage that a "Revoke when" block can take it away again (scroll tooltip, graph). |
| `showRevokeWarningOnTrigger` | `true` | Warn on a stage whose unlock would take away a stage the player owns (scroll tooltip, pedestal). |

## `[scroll_tooltip]`

→ Explained on [Research Scrolls](/wiki/in-game-tools/research/scrolls#the-scroll-tooltip).

| Setting | Default | Description |
| :--- | :--- | :--- |
| `lines` | built-in defaults | Ordered, per-section layout of the Research Scroll tooltip. See [Research System](/wiki/in-game-tools/research/scrolls#the-scroll-tooltip). |
| `hideFulfilledDependencies` | `false` | Hide dependencies the player already meets from the tooltip's dependency list. |

## `[open_scroll]`

→ Explained on [Research Scrolls](/wiki/in-game-tools/research/scrolls#the-open-scroll-document).

| Setting | Default | Description |
| :--- | :--- | :--- |
| `tabStyle` | `"icons"` | How the chapters are marked along the top: `"icons"` draws a small ink icon per chapter with the name on hover, `"words"` writes the names out. |
| `chapters` | built-in defaults | Ordered chapter layout of the [open scroll document](/wiki/in-game-tools/research/scrolls#the-open-scroll-document) (`overview`, `items`, `creatures`, `world`). |
| `lockedDisplay` | `"obscured"` | `"visible"` shows locked entries normally; `"obscured"` shows them as silhouettes with a redacted name. |
| `overviewBlocks` | built-in defaults | Which blocks (`icon`, `title`, `description`, `counts`) appear on the overview page, and in what order. |
| `showSearch` | `true` | Show a search bar. |
| `showEntryIds` | `true` | Show each entry's registry ID alongside its display name. |
| `entrySort` | `"defined"` | `"defined"` keeps the order listed in the stage; `"alphabetical"` sorts by name. |
| `inkHeading` | `#3F2D13` | Ink for headings. |
| `inkBody` | `#4A3416` | Ink for entries and the description. |
| `inkFaint` | `#7A5A2C` | Ink for group headings, the counts line and the sheet counter. |
