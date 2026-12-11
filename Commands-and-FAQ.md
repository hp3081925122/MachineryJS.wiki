**Language:** **English** | [简体中文](Commands-and-FAQ-zh)

# Commands & FAQ

## 1. Built-in Commands

| Command | Permission | Description |
| --- | --- | --- |
| `/machineryjs list` | All players | Lists all currently loaded multiblock definitions and their controller IDs. |
| `/machineryjs check` | All players | Forces immediate validation on the controller you are looking at, printing status (`FORMED` / `UNFORMED` / `SUSPENDED`), `repeatCount`, `proxiedBlocks`, bound ports, or exact missing/wrong block coordinates. |
| `/machineryjs build` | OP (`level 2`) | Instantly places the minimum valid blueprint around the controller you are looking at (great for rapid testing). |

---

## 2. TypeScript Typings for VS Code / ProbeJS

MachineryJS ships a complete TypeScript declaration file inside the JAR (`docs/machineryjs.d.ts`) and in the [GitHub repository](https://github.com/hp3081925122/MachineryJS/blob/1.21.1-neoforge/src/main/resources/docs/machineryjs.d.ts) covering `MachineryEvents`, `MachineryMachineBuilder`, `MachineryKeyBuilder`, `MachineryUiBuilder`, `MachineryGeoModelBuilder`, `MachineryMachineContext`, and `MachineryProcessRecipe`.

---

## 3. Frequently Asked Questions

### Why does my machine say `UNFORMED` even though the blocks look right?
- Run `/machineryjs check` while looking at the controller — it prints the exact world coordinates `(x, y, z)`, expected block, and actual block.
- Remember that spaces `' '` in `.pattern(...)` default to **any block** unless you explicitly wrote `.where(' ', 'air')`. If you wrote `.where(' ', 'air')`, make sure there are no torches, tall grass, or light blocks inside the hollow space.
- Check `.portLimit(...)` and `.portTier(...)` constraints!

### Why did my `.formedGeoModel(...)` machine stay as individual blocks?
- Confirm **GeckoLib** is installed in your modpack. Without GeckoLib, MachineryJS intentionally keeps original blocks visible instead of making the structure invisible.
- Check the resource paths: models must live under `assets/<namespace>/geo/*.geo.json`, textures under `assets/<namespace>/textures/*.png`, and animations under `assets/<namespace>/animations/*.animation.json`.

### Can I use `.formedGeoModel(...)` together with `.repeatableLayer(...)`?
- Technically both can be declared, but a single fixed `.geo.json` model has a fixed height and will not stretch dynamically across 1..4 layers. We recommend using `.formedGeoModel(...)` on fixed-dimension multiblocks and block-built aesthetics on variable-height towers.

### What happens if a player walks away from a cross-chunk multiblock?
- Nothing breaks! When an adjacent chunk unloads or stops ticking, the controller enters `SUSPENDED`, freezing recipe progress without firing `onBreak` or force-loading the chunk. When the chunk reloads, it seamlessly resumes.
