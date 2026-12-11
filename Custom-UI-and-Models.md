**Language:** **English** | [简体中文](Custom-UI-and-Models-zh)

# Custom UI, Models & Optional Compat

## 1. Zero-Config Default UI & Declarative `.ui(ui => ...)`

If you omit `.ui(...)`, MachineryJS automatically renders a clean default GUI containing an energy bar, progress bar, error/status panel, status indicator, redstone mode button (`R`), hologram preview toggle (`P`), survival assist build button (`B`), controller slots (if any), and player inventory.

To build a custom layout:

```js
.ui(ui => ui
  .size(176, 194)
  // .background('kubejs:textures/gui/my_machine.png', 176, 194) // Optional custom texture
  .energyBar(10, 20, 14, 68)             // Input energy bar (.outputEnergyBar for generators)
  .fluidBar(28, 20, 16, 68, 0)           // Input fluid tank #0 (.outputFluidBar for outputs)
  .progressBar(52, 20, 92, 14, null, 'right') // Directions: 'right' | 'left' | 'up' | 'down'
  .errorPanel(52, 38, 92, 50)            // Displays missing/wrong block coordinates or live status
  .statusIndicator(154, 18)              // Green = working, Blue = idle, Yellow = suspended, Red = unformed
  .redstoneButton(150, 34)               // Cycles Ignored / High / Low
  .previewButton(150, 54)                // Toggles world hologram
  .buildButton(150, 74)                  // Survival inventory-consuming assist build
  .controllerSlot(0, 80, 92)             // Binds controller internal slot #0
  .label(10, 96, 'Coil:', 0x404040)
  .dynamicText(42, 96, 0x1D5E7A, ctx => `${ctx.machineData.coilTemp || 1800}K x${ctx.repeatCount}`)
  .button(108, 92, 36, 16, 'boost', 'Mode', ctx => {
    ctx.machineData.boost = !ctx.machineData.boost
    ctx.markDirty()
  })
  .playerInventory(8, 112)
)
```

---

## 2. Hologram Preview & Survival Assist Build

- **World Hologram Preview** (Iris / Oculus shader-compatible):
  - **Empty-hand Sneak + Right-Click** on a controller (or click the `P` button in UI) to toggle the in-world hologram.
  - **Sneak + Mouse Scroll** near an active hologram to slice layer by layer.
  - Missing blocks appear as cyan ghost previews; wrong blocks pulse red.
- **Survival Inventory-Consuming Assist Build**:
  - Click the **`B`** button in the controller UI, OR **Sneak + Right-Click** an unformed controller while holding any block item.
  - Scans bottom-to-top, consumes matching blocks and required ports from your survival inventory (prioritizing port minimums and never overwriting existing solid blocks), and prints concise actionbar feedback.

---

## 3. Optional JEI & EMI Integration

When **JEI** or **EMI** is installed (no hard dependency required):
- **Multiblock Structure Category**: Interactive 3D rotatable multiblock preview (drag to rotate / scroll or click to slice layers), repeatable layer badge (`Layers: min~max`), port count rules, and summarized material list.
- **Multiblock Processing Category**: Multi-item/fluid inputs and outputs, catalyst/chance tooltips, controller-slot catalyst above the progress arrow, duration & FE summary, and wrapped `.jeiInfo(...)` condition lines.
- Automatically hot-syncs after `/reload`.

---

## 4. Optional GeckoLib Unified Formed Models (`.formedGeoModel`)

When **GeckoLib** is installed, you can transform a formed multiblock into a single unified animated `.geo.json` model while safely hiding constituent vanilla or modded blocks with `machineryjs:formed_proxy` placeholder blocks:

```js
// Shorthand (hides all ordinary structure blocks, keeps ports visible)
.formedGeoModel(
  'kubejs:geo/ebf.geo.json',
  'kubejs:textures/block/ebf.png',
  'kubejs:animations/ebf.animation.json'
)

// Full builder
.formedGeoModel(m => m
  .geo('kubejs:geo/ebf.geo.json')
  .texture('kubejs:textures/block/ebf.png')
  .animation('kubejs:animations/ebf.animation.json') // Optional: omit for static geo models
  .idleAnimation('idle')       // Looped while formed & idle
  .workingAnimation('working') // Looped while actively running a recipe
  .offset(0, 0, 1)             // Local offset (auto-rotated with controller facing; +Z = toward back)
  .scale(1.0)
  .hideController(true)        // Hides controller block model while formed (default true)
  .hideSymbols(['C', 'K'])     // Optional: omit to hide all ordinary non-port blocks
  .autoGlowing(false)          // Enable GeckoLib _glowing emissive layer
)
```

### Proxy Block Safety Guarantees
- **Graceful fallback**: If GeckoLib is **not** installed, MachineryJS logs one warning, keeps all original blocks visible, and never crashes.
- **Zero-Mixin Sodium / Iris compatibility**: Ordinary blocks are swapped to invisible `machineryjs:formed_proxy` blocks (never touching ports or any block with a `BlockEntity`).
- **Full property proxying & anti-dupe**: Proxies forward the original block's hitbox, harvest tool tier (`canHarvestBlock`), mining speed, explosion resistance/drops, step sounds, light emission, and Creative middle-click pick-block, and are immune to pistons.
- **Unified interaction & lossless restore**: Right-clicking any proxied block opens the owning controller's GUI. Breaking any proxy drops the exact original block and immediately restores all remaining blocks; breaking the controller restores 100% of original blocks.
