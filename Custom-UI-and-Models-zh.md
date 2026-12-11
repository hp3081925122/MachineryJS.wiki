**语言：** [English](Custom-UI-and-Models) | **简体中文**

# 自定义 UI、整体模型与联动

## 1. 免配置默认界面与声明式 `.ui(ui => ...)`

不写 `.ui(...)` 时，MachineryJS 会自动生成一套完整可用的默认界面（含能量条、进度条、状态/错块诊断栏、状态指示灯、红石开关 `R`、全息投影 `P`、生存辅助搭建 `B`、控制器自带槽位与玩家背包）。

如需自定义布局：

```js
.ui(ui => ui
  .size(176, 194)
  // .background('kubejs:textures/gui/my_machine.png', 176, 194) // 可选自定义背景贴图
  .energyBar(10, 20, 14, 68)             // 输入能量条（发电可用 .outputEnergyBar）
  .fluidBar(28, 20, 16, 68, 0)           // 输入流体槽 #0（输出可用 .outputFluidBar）
  .progressBar(52, 20, 92, 14, null, 'right') // 方向：'right' | 'left' | 'up' | 'down'
  .errorPanel(52, 38, 92, 50)            // 展示缺块/错块坐标或实时运行状态
  .statusIndicator(154, 18)              // 绿=运行 蓝=空闲 黄=跨区块挂起 红=未成型
  .redstoneButton(150, 34)               // 切换红石模式：忽略 / 高电平 / 低电平
  .previewButton(150, 54)                // 开关世界内全息投影
  .buildButton(150, 74)                  // 生存模式背包辅助搭建按钮
  .controllerSlot(0, 80, 92)             // 绑定控制器自带槽位 #0
  .label(10, 96, '温度:', 0x404040)
  .dynamicText(42, 96, 0x1D5E7A, ctx => `${ctx.machineData.coilTemp || 1800}K x${ctx.repeatCount}`)
  .button(108, 92, 36, 16, 'boost', '模式', ctx => {
    ctx.machineData.boost = !ctx.machineData.boost
    ctx.markDirty()
  })
  .playerInventory(8, 112)
)
```

---

## 2. 世界全息投影与生存背包辅助搭建

- **世界内全息投影**（兼容 Iris / Oculus 光影）：
  - **空手潜行右键**控制器（或点击 UI 中的 `P` 按钮）开关全息投影。
  - 站在激活的全息投影附近**潜行 + 滚轮**可逐层切片查看。
  - 缺块显示青色微缩预览，错块以半透明红色预警盒标出。
- **生存模式背包辅助搭建**：
  - 点击控制器界面中的 **`B`** 按钮，或**手持任意方块潜行右键**未成型控制器。
  - 自底向上扫描结构缺口，自动从背包匹配并消耗对应结构方块与仓室（优先满足各仓室下限、绝不覆盖已有实体方块），并在动作栏提示放置结果或缺失方块。

---

## 3. 可选 JEI / EMI 联动

安装 **JEI** 或 **EMI** 时自动启用（均为可选软依赖）：
- **多方块结构分类**：交互式 3D 可旋转结构预览（拖拽旋转、滚轮/点击切层）、可变叠层范围标注（`可叠层: min~max`）、仓室数量约束与底部材料汇总槽。
- **多方块加工分类**：多物品/多流体输入输出、催化剂与概率提示、进度箭头上方的控制器槽位催化剂、耗时与 FE 能耗摘要，以及底部自动换行的 `.jeiInfo(...)` 条件说明。
- 支持 `/reload` 热同步刷新。

---

## 4. 可选 GeckoLib 成型整体模型（`.formedGeoModel`）

安装 **GeckoLib** 后，可在多方块成型时将普通原版/外模组结构方块安全替换为不可见的代理占位方块（`machineryjs:formed_proxy`），并由控制器统一渲染完整带动画的 `.geo.json` 大模型：

```js
// 简写（默认隐藏全部普通结构方块并保留仓室可见）
.formedGeoModel(
  'kubejs:geo/ebf.geo.json',
  'kubejs:textures/block/ebf.png',
  'kubejs:animations/ebf.animation.json'
)

// 精细配置
.formedGeoModel(m => m
  .geo('kubejs:geo/ebf.geo.json')
  .texture('kubejs:textures/block/ebf.png')
  .animation('kubejs:animations/ebf.animation.json') // 可选：纯静态模型可省略
  .idleAnimation('idle')       // 成型待机循环动画
  .workingAnimation('working') // 配方运行循环动画
  .offset(0, 0, 1)             // 局部坐标偏移（随控制器朝向自动旋转，+Z 指向机器背面）
  .scale(1.0)
  .hideController(true)        // 成型时隐藏控制器自身原方块模型（默认 true）
  .hideSymbols(['C', 'K'])     // 可选：不写则默认隐藏全部普通非仓室方块
  .autoGlowing(false)          // 开启 GeckoLib _glowing 发光层
)
```

### 代理占位方块安全机制
- **零崩溃降级**：未安装 GeckoLib 时仅记录一次告警，保留全部原方块可见，绝不报错也不隐身。
- **零 Mixin 兼容 Sodium / Iris**：仅替换无 `BlockEntity` 的普通结构方块，绝不替换仓室或箱子/管道等带方块实体的方块。
- **完整属性代理与防刷物**：完整代理原方块的碰撞箱、采集工具等级（`canHarvestBlock`）、挖掘速度、抗爆与爆炸掉落、脚步音效、发光亮度与创造中键取块，且免疫活塞推动。
- **统一交互与无损还原**：右键任意代理占位方块直接打开所属控制器界面；生存挖掉任意代理块精准掉落该格原方块并瞬间还原其余方块；破坏控制器或结构失型时 100% 无损还原全部原方块。
