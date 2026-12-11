**Language:** **English** | [简体中文](Blocks-and-Altars-zh)

# Blocks, Ports & Ritual Altars

MachineryJS registers zero hardcoded machines. Instead, you register controllers, reusable ports, and ritual pedestals directly in `kubejs/startup_scripts/` using KubeJS's `StartupEvents.registry('block', ...)`.

---

## 1. Controller Block (`machineryjs:controller`)

```js
StartupEvents.registry('block', event => {
  event.create('kubejs:electric_blast_furnace', 'machineryjs:controller')
    .displayName('Electric Blast Furnace')
    .workingBlockState(true) // Default true: adds formed & working blockstate properties
    .controllerSlots(1)      // Optional internal slots (upgrade cards / circuits / altar core)
    .slotLimit(64)           // Max stack size per controller slot (1..64)
    .facing('horizontal')    // 'horizontal' (default) or .noFacing()
    .formedTexture('kubejs:block/ebf_formed')   // Optional formed texture override
    .workingTexture('kubejs:block/ebf_working') // Optional working texture override
})
```

### All `ControllerBlockBuilder` Methods

| Method | Description |
| --- | --- |
| `.workingBlockState(enabled?)` | Adds `formed` & `working` boolean blockstate properties (enabled by default). |
| `.controllerSlots(count)` | Adds `0..27` internal item slots directly on the controller. |
| `.slotLimit(limit)` | Max stack size (`1..64`) per controller slot. |
| `.facing('horizontal' \| 'none')` / `.noFacing()` | Controls whether the controller has horizontal `facing` rotation. |
| `.formedTexture(tex)` / `.workingTexture(tex)` | Auto-generates blockstate variants for formed/working textures. |
| `.formedModel(id)` / `.workingModel(id)` | Uses custom block model IDs for formed/working states. |
| `.worldInteraction(enabled?)` | Enables direct right-click item insert/extract in world (auto-enables `controllerSlots >= 1`). |
| `.displayItem(x?, y?, z?, scale?, rotate?, bob?)` | Renders slot `#0` floating in 3D above the controller (no GeckoLib required). |
| `.altar(offsetY?)` | One-line central altar preset: `controllerSlots(1).slotLimit(1).worldInteraction(true).displayItem(0.5, offsetY, 0.5, 0.65)`. |

---

## 2. Reusable Port Blocks (6 Built-in Roles)

Ports can be shared across as many different multiblock machines as you like!

| Block Type ID | Role Name (in `where` / `portLimit`) | Capability |
| --- | --- | --- |
| `machineryjs:item_input_port` | `item_input` | `IItemHandler` (insert-only externally) |
| `machineryjs:item_output_port` | `item_output` | `IItemHandler` (extract-only externally) |
| `machineryjs:fluid_input_port` | `fluid_input` | `IFluidHandler` (fill-only + bucket click) |
| `machineryjs:fluid_output_port` | `fluid_output` | `IFluidHandler` (drain-only + bucket click) |
| `machineryjs:energy_input_port` | `energy_input` | `IEnergyStorage` (receive-only FE) |
| `machineryjs:energy_output_port` | `energy_output` | `IEnergyStorage` (extract-only FE) |

### All `PortBlockBuilder` Methods

| Method | Applies To | Description |
| --- | --- | --- |
| `.slots(count)` | Item ports | `1..54` inventory slots (default `9`). |
| `.slotLimit(limit)` | Item ports | `1..64` max stack size per slot (default `64`). |
| `.capacity(amount)` | Fluid / Energy | Fluid mB per tank (`>= 1000`) or FE capacity (`>= 1000`). |
| `.tanks(count)` | Fluid ports | `1..4` independent fluid tanks (default `1`). |
| `.maxReceive(fe)` / `.maxExtract(fe)` / `.maxTransfer(fe)` | Energy ports | FE/tick transfer limit. |
| `.autoPull(bool)` / `.autoPush(bool)` / `.autoTransfer(bool)` | All ports | Default state of auto logistics (pull from / push to adjacent inventories/tanks/cables). |
| `.portTier(tier)` | All ports | Custom tier tag (e.g. `'lv'`, `'steel'`) checked by `.portTier(...)` in multiblock blueprints. |
| `.worldInteraction(enabled?)` | Item ports | Direct right-click insert/extract in world without popping open a GUI. |
| `.displayItem(x?, y?, z?, scale?, rotate?, bob?)` | Item ports | Native 3D floating & rotating item rendering above the port. |
| `.pedestal(offsetY?)` | Item ports | One-line pedestal preset: `slots(1).slotLimit(1).worldInteraction(true).displayItem(0.5, offsetY, 0.5, 0.65)`. |

---

## 3. World Interaction Matrix (Altars & Pedestals)

| Block | Right-Click Holding Item | Empty-Hand Right-Click | Sneak + Empty-Hand Right-Click |
| --- | --- | --- | --- |
| **Input Pedestal** | Places item onto pedestal (no GUI) | Extracts item to hand (no GUI) | Opens port GUI (toggle auto-transfer) |
| **Output Pedestal** | Extracts output item to inventory | Extracts output item to hand | Opens port GUI |
| **Altar Controller** | Places item onto central slot | Extracts center item; **if empty, opens Controller GUI** | Toggles structure hologram (Sneak + block assists build when unformed) |

---

## 4. Complete Arcane Altar Example

### Startup Script (`kubejs/startup_scripts/altar_example.js`)

```js
StartupEvents.registry('block', event => {
  event.create('kubejs:arcane_altar', 'machineryjs:controller')
    .displayName('Arcane Altar Core')
    .altar(1.2)

  event.create('kubejs:arcane_pedestal', 'machineryjs:item_input_port')
    .displayName('Arcane Offering Pedestal')
    .pedestal(1.15)

  event.create('kubejs:arcane_output_pedestal', 'machineryjs:item_output_port')
    .displayName('Arcane Relic Pedestal')
    .pedestal(1.15)
})
```

### Server Script (`kubejs/server_scripts/altar_example.js`)

```js
MachineryEvents.multiblock(event => {
  event.create('kubejs:arcane_altar')
    .controller('kubejs:arcane_altar')
    .pattern([
      [
        'BBBBB',
        'BGGGB',
        'BGAGB',
        'BGGGB',
        'BBBBB'
      ],
      [
        'P O P',
        '     ',
        '  @  ',
        '     ',
        'P   P'
      ]
    ])
    .where('B', 'minecraft:stone_bricks')
    .where('G', 'minecraft:chiseled_stone_bricks')
    .where('A', 'minecraft:obsidian')
    .where('O', p => p.allowPort('item_output'))
    .where('P', p => p.allowPort('item_input'))
    .portLimit('item_input', 4, 4)
    .portLimit('item_output', 1, 1)
    .workingSound('minecraft:block.beacon.ambient', 0.6, 1.2, 30)
    .workingTickInterval(5)
    .onWorkingTick(ctx => {
      ctx.spawnParticle('minecraft:enchant', 0, 1, 0, 6)
    })
    .onFinish(ctx => {
      ctx.spawnParticle('minecraft:totem_of_undying', 0, 1, 0, 16)
      ctx.playSound('minecraft:ui.toast.challenge_complete', 0.7, 1.1)
    })
})

ServerEvents.recipes(event => {
  event.recipes.machineryjs.process('kubejs:arcane_altar')
    .duration(100)
    .itemIn('minecraft:diamond')
    .itemIn('minecraft:gold_ingot')
    .itemIn('minecraft:blaze_powder')
    .itemIn('minecraft:ender_pearl')
    .requireControllerSlot(0, 'minecraft:iron_sword')
    .itemOut('minecraft:diamond_sword')
    .jeiInfo('Place an Iron Sword on the central altar and 4 offerings on pedestals')
})
```

> **Tip:** Want the ritual to transform the centerpiece item directly on the central altar without a separate output pedestal? Call `ctx.setControllerSlot(0, 'minecraft:diamond_sword')` inside `.onFinish(ctx => ...)`!
