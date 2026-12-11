**Language:** **English** | [简体中文](Home-zh)

# MachineryJS Wiki

**MachineryJS** is a KubeJS-first multiblock machinery and ritual altar framework for modpack authors.  
Register custom controllers, reusable ports, ritual pedestals, hot-reloadable blueprints, recipes, declarative GUIs, and optional GeckoLib unified models directly in KubeJS scripts — with zero custom Java code required.

---

## Requirements & Compatibility

| Dependency | Requirement | Notes |
| --- | --- | --- |
| **Minecraft / Loader** | `1.21.1 NeoForge` / `1.20.1 Forge` | Unified KubeJS script syntax across both versions |
| **KubeJS** | Required | KubeJS 7 (`1.21.1`) / KubeJS 6 (`1.20.1`) |
| **HPSlib** | Required | Shared UI panels, CJK text wrapping & JEI/EMI utilities |
| **JEI** | Optional | Interactive 3D structure viewer + process recipes |
| **EMI** | Optional | Native 3D structure viewer + process recipes |
| **GeckoLib** | Optional | Unified animated `.geo.json` formed multiblock models |

---

## Documentation Map

| Guide | What You'll Learn |
| --- | --- |
| [Blocks & Altars](Blocks-and-Altars) | Registering controllers, 6 port types, `.pedestal()` / `.altar()` world right-click item interaction & native 3D floating item display |
| [Multiblock Blueprints](Multiblock-Blueprints) | `MachineryEvents.multiblock`, `.pattern()` / `.aisle()`, `.where()`, flexible ports, `.repeatableLayer()`, `.onEnergyLoss()`, `.workingSound()`, cross-chunk `SUSPENDED` safety |
| [Recipes & Lifecycle Hooks](Recipes-and-Hooks) | `event.recipes.machineryjs.process()`, catalysts, chance outputs, FE generation, `.data()`, `.jeiInfo()`, `.requireControllerSlot()`, all lifecycle hooks & `MachineContextJS` |
| [Custom UI, Models & Compat](Custom-UI-and-Models) | Zero-config fallback UI, `.ui(ui => ...)` widgets, survival assist build, shader-safe hologram, JEI/EMI pages, optional GeckoLib `.formedGeoModel()` & proxy placeholder blocks |
| [Commands & FAQ](Commands-and-FAQ) | `/machineryjs list / check / build`, ProbeJS typings, and common troubleshooting |

---

## 2-Minute Quick Start

### 1. Startup Script (`kubejs/startup_scripts/my_machine.js`)

```js
StartupEvents.registry('block', event => {
  event.create('kubejs:simple_crusher', 'machineryjs:controller')
    .displayName('Simple Crusher')

  event.create('kubejs:basic_item_in', 'machineryjs:item_input_port')
    .displayName('Basic Item Input Bus')
    .slots(9)

  event.create('kubejs:basic_item_out', 'machineryjs:item_output_port')
    .displayName('Basic Item Output Bus')
    .slots(9)

  event.create('kubejs:basic_energy_in', 'machineryjs:energy_input_port')
    .displayName('Basic Energy Input Hatch')
    .capacity(100000)
})
```

### 2. Server Script (`kubejs/server_scripts/my_machine.js` — Hot-Reloadable with `/reload`)

```js
MachineryEvents.multiblock(event => {
  event.create('kubejs:simple_crusher')
    .aisle('SSS', 'SSS', 'S@S') // Layer 0 (bottom), '@' = controller
    .aisle('SSS', 'S S', 'SSS') // Layer 1 (middle)
    .aisle('SSS', 'SSS', 'SSS') // Layer 2 (top)
    .where('S', p => p
      .block('minecraft:stone_bricks')
      .allowPorts(['item_input', 'item_output', 'energy_input'])
    )
    .where(' ', 'air')
    .portLimit('item_input', 1, 2)
    .portLimit('item_output', 1, 2)
    .portLimit('energy_input', 1, 2)
})

ServerEvents.recipes(event => {
  event.recipes.machineryjs.process('kubejs:simple_crusher')
    .duration(80)
    .energyPerTick(32)
    .itemIn('minecraft:cobblestone')
    .itemOut('minecraft:gravel')
    .itemOut('minecraft:flint @ 25%')
})
```
