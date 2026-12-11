**语言：** [English](Blocks-and-Altars) | **简体中文**

# 方块、仓室与祭坛

MachineryJS 不内置写死的机器方块。所有控制器、可跨机器复用的仓室与祭坛基座，均由你在 `kubejs/startup_scripts/` 中通过 KubeJS 的 `StartupEvents.registry('block', ...)` 按需自注册。

---

## 1. 控制器方块（`machineryjs:controller`）

```js
StartupEvents.registry('block', event => {
  event.create('kubejs:electric_blast_furnace', 'machineryjs:controller')
    .displayName('电力高炉控制器')
    .workingBlockState(true) // 默认 true：自动带 formed 与 working 方块状态
    .controllerSlots(1)      // 控制器自带物品槽位数（升级卡/编程电路/祭坛中心物品）
    .slotLimit(64)           // 控制器单格最大堆叠数（1..64）
    .facing('horizontal')    // 'horizontal'（默认）或 .noFacing()
    .formedTexture('kubejs:block/ebf_formed')   // 可选：成型态贴图
    .workingTexture('kubejs:block/ebf_working') // 可选：运行态贴图
})
```

### `ControllerBlockBuilder` 方法列表

| 方法 | 说明 |
| --- | --- |
| `.workingBlockState(enabled?)` | 启用 `formed` / `working` 状态属性（默认开启）。 |
| `.controllerSlots(count)` | 为控制器增加 `0..27` 个自带物品槽位。 |
| `.slotLimit(limit)` | 限制控制器槽位的单格最大堆叠上限（`1..64`）。 |
| `.facing('horizontal' \| 'none')` / `.noFacing()` | 控制是否启用水平四向朝向。 |
| `.formedTexture(tex)` / `.workingTexture(tex)` | 自动生成成型态/运行态方块模型与 BlockState。 |
| `.formedModel(id)` / `.workingModel(id)` | 为成型态/运行态指定自定义方块模型 ID。 |
| `.worldInteraction(enabled?)` | 开启世界内直接右键存取中心槽位（自动确保 `controllerSlots >= 1`）。 |
| `.displayItem(x?, y?, z?, scale?, rotate?, bob?)` | 在控制器上方原生渲染槽位 `#0` 的 3D 悬浮物品（无需 GeckoLib）。 |
| `.altar(offsetY?)` | 中央祭坛一键预设：等价于 `controllerSlots(1).slotLimit(1).worldInteraction(true).displayItem(0.5, offsetY, 0.5, 0.65)`。 |

---

## 2. 通用可复用仓室（6 类内置角色）

同一套仓室可同时供多台不同的多方块机器复用：

| 方块类型 ID | 蓝图角色名（`where` / `portLimit`） | 外部能力 |
| --- | --- | --- |
| `machineryjs:item_input_port` | `item_input` | 仅外部输入物品 |
| `machineryjs:item_output_port` | `item_output` | 仅外部输出物品 |
| `machineryjs:fluid_input_port` | `fluid_input` | 仅外部输入流体（支持桶/储罐右键） |
| `machineryjs:fluid_output_port` | `fluid_output` | 仅外部输出流体（支持桶/储罐右键） |
| `machineryjs:energy_input_port` | `energy_input` | 仅外部输入 FE 能量 |
| `machineryjs:energy_output_port` | `energy_output` | 仅外部输出 FE 能量 |

### `PortBlockBuilder` 方法列表

| 方法 | 适用类型 | 说明 |
| --- | --- | --- |
| `.slots(count)` | 物品仓 | 槽位数量（`1..54`，默认 `9`）。 |
| `.slotLimit(limit)` | 物品仓 | 单格最大堆叠数（`1..64`，默认 `64`）。 |
| `.capacity(amount)` | 流体 / 能量仓 | 单槽流体 mB 容量（`>= 1000`）或 FE 电量上限（`>= 1000`）。 |
| `.tanks(count)` | 流体仓 | 独立储罐槽数（`1..4`，默认 `1`）。 |
| `.maxReceive(fe)` / `.maxExtract(fe)` / `.maxTransfer(fe)` | 能量仓 | 每 tick 最大充放 FE 速率。 |
| `.autoPull(bool)` / `.autoPush(bool)` / `.autoTransfer(bool)` | 全部仓室 | 是否默认开启自动向相邻容器/管道拉取或推送。 |
| `.portTier(tier)` | 全部仓室 | 自定义仓室等级标记（如 `'steel'`），配合蓝图 `.portTier(...)` 限制等级。 |
| `.worldInteraction(enabled?)` | 物品仓 | 开启世界内直接右键存取，普通点击不弹出工业界面。 |
| `.displayItem(x?, y?, z?, scale?, rotate?, bob?)` | 物品仓 | 在方块上方原生渲染 3D 悬浮旋转物品。 |
| `.pedestal(offsetY?)` | 物品仓 | 祭坛基座一键预设：等价于 `slots(1).slotLimit(1).worldInteraction(true).displayItem(0.5, offsetY, 0.5, 0.65)`。 |

---

## 3. 祭坛与基座交互规则

| 方块类型 | 手持物品右键 | 空手右键 | 潜行 + 空手右键 |
| --- | --- | --- | --- |
| **输入基座** | 直接放上基座（不弹 UI） | 直接取回手上（不弹 UI） | 打开仓室界面 |
| **输出基座** | 直接拿走成品（防误放杂物） | 直接拿走成品 | 打开仓室界面 |
| **祭坛控制器** | 直接放入中心槽位 | 中心有物时直接取回；**为空时打开控制器界面** | 开关全息投影（未成型时潜行持方块触发背包辅助搭建） |

---

## 4. 完整奥术祭坛示例

### 启动期脚本（`kubejs/startup_scripts/altar_example.js`）

```js
StartupEvents.registry('block', event => {
  event.create('kubejs:arcane_altar', 'machineryjs:controller')
    .displayName('奥术祭坛核心')
    .altar(1.2)

  event.create('kubejs:arcane_pedestal', 'machineryjs:item_input_port')
    .displayName('奥术献祭基座')
    .pedestal(1.15)

  event.create('kubejs:arcane_output_pedestal', 'machineryjs:item_output_port')
    .displayName('奥术圣物台')
    .pedestal(1.15)
})
```

### 服务端脚本（`kubejs/server_scripts/altar_example.js`）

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
    .jeiInfo('将铁剑右键置于中央祭坛，四周基座放入祭品即可启动仪式')
})
```

> **提示：** 如果希望仪式直接原地转化中央祭坛上的物品而不需要单独的输出基座，只需在 `.onFinish(ctx => ...)` 中调用 `ctx.setControllerSlot(0, 'minecraft:diamond_sword')` 即可。
