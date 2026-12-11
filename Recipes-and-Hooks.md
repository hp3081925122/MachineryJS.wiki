**Language:** **English** | [简体中文](Recipes-and-Hooks-zh)

# Recipes & Lifecycle Hooks

## 1. Process Recipes (`event.recipes.machineryjs.process`)

Register recipes in `kubejs/server_scripts/` inside `ServerEvents.recipes(event => ...)`:

```js
ServerEvents.recipes(event => {
  event.recipes.machineryjs.process('kubejs:electric_blast_furnace')
    .duration(100)                              // Ticks (default 100)
    .energyPerTick(64)                          // Consumes 64 FE/t
    // .generateEnergyPerTick(256)              // Or generate 256 FE/t into energy_output ports
    // .energyTotal(5000)                       // Optional one-time FE consumed on recipe start
    .priority(10)                               // Higher priority recipes are tested first
    .itemIn('2x minecraft:raw_iron')            // Item or #tag with count
    .itemIn('minecraft:coal', 0.5)              // 50% consumption chance
    .catalystItem('minecraft:blaze_powder')     // Required but not consumed (chance = 0)
    .fluidIn('minecraft:water', 250)            // Fluid ID or #tag + mB
    .catalystFluid('minecraft:lava', 100)       // Required fluid, not consumed
    .itemOut('3x minecraft:iron_ingot')
    .itemOut('minecraft:gold_nugget @ 35%')     // Shorthand chance syntax (also accepts .itemOut(item, 0.35))
    .fluidOut('minecraft:water', 100, 0.5)      // Fluid output with optional chance
    .requireControllerSlot(0, 'minecraft:blaze_rod') // Must be present in controller slot #0 (shown as JEI/EMI catalyst)
    .data({ minTemp: 3600, tier: 'hv' })        // Custom metadata accessible via ctx.recipeData
    .jeiInfo('Requires 3600K Gold Coils')       // Rendered in JEI & EMI recipe pages
    .id('kubejs:ebf/iron_smelting')
})
```

> **Zero Item Loss Guarantee:** If output ports are full when a recipe finishes, the machine holds at 100% progress and waits until output space is freed — outputs are never voided.

---

## 2. Lifecycle & Modifier Hooks

Attach hooks to any machine inside `MachineryEvents.multiblock`:

```js
MachineryEvents.multiblock(event => {
  event.create('kubejs:electric_blast_furnace')
    // ... pattern & ports ...
    .baseParallel(1)
    .workingTickInterval(10) // How often onWorkingTick runs while active (default 10 ticks)
    .onForm(ctx => {
      let goldCoils = ctx.countMatched('K', 'minecraft:gold_block')
      ctx.machineData.coilTemp = goldCoils >= 8 * ctx.repeatCount ? 3600 : 1800
    })
    .onBreak(ctx => {
      ctx.playSound('minecraft:block.anvil.land', 0.4, 0.8)
    })
    .beforeRecipe(ctx => {
      let minTemp = ctx.recipeData.minTemp || 0
      let curTemp = ctx.machineData.coilTemp || 1800
      if (curTemp < minTemp) {
        ctx.cancel(`Temperature too low: need ${minTemp}K`)
      }
    })
    .modifyDuration((ctx, baseTicks) => {
      return Math.max(1, Math.floor(baseTicks / ctx.repeatCount))
    })
    .modifyParallel((ctx, baseParallel) => {
      let chip = ctx.getControllerSlot(0)
      return (!chip.empty && chip.id === 'minecraft:diamond') ? 4 : baseParallel
    })
    .modifyEnergy((ctx, baseFePerTick) => {
      return baseFePerTick
    })
    .onWorkingTick(ctx => {
      ctx.spawnParticle('minecraft:flame', 0, 1, -1, 3)
    })
    .onFinish(ctx => {
      ctx.playSound('minecraft:entity.experience_orb.pickup', 0.5, 1.2)
    })
})
```

---

## 3. `MachineContextJS` Reference

| Property / Method | Type | Description |
| --- | --- | --- |
| `ctx.level` | `Level` | World containing the controller |
| `ctx.pos` | `BlockPos` | Controller world position |
| `ctx.facing` | `Direction` | Controller horizontal facing |
| `ctx.machineId` | `ResourceLocation` | Machine ID |
| `ctx.formed` / `ctx.working` / `ctx.suspended` | `boolean` | Current state flags |
| `ctx.progress` / `ctx.duration` / `ctx.parallel` | `number` | Current active recipe metrics |
| `ctx.repeatCount` | `number` | Matched `.repeatableLayer(...)` stack count (always `1` for fixed machines) |
| `ctx.recipe` / `ctx.recipeId` | `MultiblockRecipe?` / `ResourceLocation?` | Current recipe being checked or executed |
| `ctx.recipeData` / `ctx.getRecipeData(key)` | `Map<String, Object>` | Metadata declared via `.data({...})` on the recipe |
| `ctx.machineData` | `Map<String, Object>` | Persistent per-controller NBT map (auto-saved with world!) |
| `ctx.totalEnergy` / `ctx.maxEnergy` | `number` | Aggregated FE across bound `energy_input` ports |
| `ctx.countMatched(symbol, blockOrTag)` | `number` | Counts matched blocks of `symbol` matching a block ID or `#tag` (auto-unwraps formed proxy blocks) |
| `ctx.getControllerSlot(index)` | `ItemStack` | Reads item in controller slot `index` |
| `ctx.setControllerSlot(index, stack)` | `void` | Replaces item in controller slot `index` (ideal for altar center transforms) |
| `ctx.spawnItem(stack, relX, relY, relZ)` | `void` | Spawns an item entity at controller-relative coordinates (auto-rotated) |
| `ctx.getPorts(role)` | `BlockPos[]` | Bound port positions for `'item_input'`, `'fluid_output'`, etc. |
| `ctx.spawnParticle(id, relX, relY, relZ, count, ...)` | `void` | Spawns particles at controller-relative coordinates (auto-rotated) |
| `ctx.playSound(soundId, volume, pitch)` | `void` | Plays a sound at the controller |
| `ctx.cancel(reason?)` | `void` | Rejects the candidate recipe in `beforeRecipe` and displays `reason` in controller UI |
| `ctx.markDirty()` | `void` | Marks controller NBT dirty after mutating `machineData` |
