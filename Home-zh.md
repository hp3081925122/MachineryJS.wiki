**语言：** [English](Home) | **简体中文**

# MachineryJS 中文文档

**MachineryJS** 是面向整合包作者的 KubeJS 优先多方块机器与祭坛框架。  
无需编写任何 Java 模组代码，直接在 KubeJS 脚本中注册控制器、跨机器复用仓室、祭坛基座、支持 `/reload` 热重载的多方块蓝图、加工配方、声明式界面以及可选的 GeckoLib 整体动画模型。

---

## 环境要求与兼容

| 依赖 | 要求 | 说明 |
| --- | --- | --- |
| **Minecraft / 加载器** | `1.21.1 NeoForge` / `1.20.1 Forge` | 双版本脚本语法保持一致 |
| **KubeJS** | 必需 | `1.21.1` 使用 KubeJS 7，`1.20.1` 使用 KubeJS 6 |
| **HPSlib** | 必需 | 提供通用 UI 面板、中英混排换行与 JEI/EMI 适配基础 |
| **JEI** | 可选 | 自动提供可旋转 3D 多方块结构页与加工配方页 |
| **EMI** | 可选 | 原生提供 3D 多方块结构页与加工配方页 |
| **GeckoLib** | 可选 | 支持 `.formedGeoModel(...)` 成型整体动画模型 |

---

## 文档目录

| 指南 | 内容概览 |
| --- | --- |
| [方块、仓室与祭坛](Blocks-and-Altars-zh) | 控制器与 6 类仓室注册、`.pedestal()` / `.altar()` 世界右键放物与原生 3D 悬浮物品展示 |
| [多方块蓝图与结构规则](Multiblock-Blueprints-zh) | `MachineryEvents.multiblock`、`.pattern()` / `.aisle()`、`.where()`、弹性仓室、`.repeatableLayer()`、`.onEnergyLoss()`、`.workingSound()` 与跨区块 `SUSPENDED` 保护 |
| [配方与生命周期钩子](Recipes-and-Hooks-zh) | `event.recipes.machineryjs.process()`、催化剂、概率输出、发电、`.data()`、`.jeiInfo()`、`.requireControllerSlot()`、完整生命周期钩子与 `MachineContextJS` |
| [自定义 UI、整体模型与联动](Custom-UI-and-Models-zh) | 免配置默认 UI、`.ui(ui => ...)` 控件、生存背包辅助搭建、光影安全全息投影、JEI/EMI 页面、可选 GeckoLib `.formedGeoModel()` 与代理占位方块 |
| [指令与常见问题](Commands-and-FAQ-zh) | `/machineryjs list / check / build`、ProbeJS 类型提示与常见排错 |

---

## 两分钟快速上手

### 1. 启动期脚本（`kubejs/startup_scripts/my_machine.js`）

```js
StartupEvents.registry('block', event => {
  event.create('kubejs:simple_crusher', 'machineryjs:controller')
    .displayName('简易粉碎机')

  event.create('kubejs:basic_item_in', 'machineryjs:item_input_port')
    .displayName('基础物品输入总线')
    .slots(9)

  event.create('kubejs:basic_item_out', 'machineryjs:item_output_port')
    .displayName('基础物品输出总线')
    .slots(9)

  event.create('kubejs:basic_energy_in', 'machineryjs:energy_input_port')
    .displayName('基础能量输入仓')
    .capacity(100000)
})
```

### 2. 服务端脚本（`kubejs/server_scripts/my_machine.js`，支持 `/reload`）

```js
MachineryEvents.multiblock(event => {
  event.create('kubejs:simple_crusher')
    .aisle('SSS', 'SSS', 'S@S') // 第 0 层（底），'@' 为控制器
    .aisle('SSS', 'S S', 'SSS') // 第 1 层（中）
    .aisle('SSS', 'SSS', 'SSS') // 第 2 层（顶）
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
