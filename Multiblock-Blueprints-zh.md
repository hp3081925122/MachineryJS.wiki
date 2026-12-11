**语言：** [English](Multiblock-Blueprints) | **简体中文**

# 多方块蓝图与结构规则

所有多方块蓝图均在 `kubejs/server_scripts/` 中通过 `MachineryEvents.multiblock(event => ...)` 编写，完整支持 `/reload` 热重载（会自动同步至客户端全息投影、界面、JEI 与 EMI）。

---

## 1. 蓝图朝向与坐标系

- 图层顺序为**自底向上**（下标 `0` 为最底层）。
- 每层由等长字符串数组构成俯视图：
  - **首行**：机器背面。
  - **末行**：控制器正面。
  - **`@`**：控制器方块所在格（可用 `.controllerSymbol('M')` 修改符号）。
- 自动适配水平四朝向（`NORTH` / `SOUTH` / `EAST` / `WEST`），纯正交旋转不镜像翻转。
- 未用 `.where(...)` 定义的空格 `' '` 和下划线 `'_'` 默认视为**任意方块**；若要求内部必须镂空，请显式写 `.where(' ', 'air')`。

支持 `.pattern([[...], [...]])` 或链式 `.aisle(...)` 两种等价写法：

```js
MachineryEvents.multiblock(event => {
  event.create('kubejs:electric_blast_furnace')
    .controller('kubejs:electric_blast_furnace') // 省略时默认与机器 ID 同名
    .displayName('电力高炉')
    .pattern([
      ['CCC', 'CCC', 'C@C'], // 第 0 层（底）
      ['KKK', 'K K', 'KKK'], // 第 1 层（中）
      ['CCC', 'CCC', 'CCC']  // 第 2 层（顶）
    ])
})
```

---

## 2. 符号匹配规则（`.where`）

### 字符串简写

```js
.where('B', 'minecraft:stone_bricks')
.where('T', '#c:storage_blocks/iron') // 1.20.1 为 '#forge:storage_blocks/iron'
.where('F', 'minecraft:furnace[lit=true]')
.where(' ', 'air')
.where('*', 'any')
```

### 回调精细配置

```js
.where('C', p => p
  .block('kubejs:steel_casing')
  .block('minecraft:iron_block')           // 允许多个候选方块
  .tag('#minecraft:stone_bricks')          // 支持方块标签
  .property('axis', 'y')                   // 可选必需方块状态属性
  .allowPorts(['item_input', 'item_output', 'fluid_input', 'energy_input'])
  .allowPortTiers(['steel', 'titanium'])   // 限制可放置的仓室等级
  .predicate(state => state.lightEmission > 0, '发光方块') // 自定义谓词
  .description('钢制外壳或仓室')            // 错块诊断自定义显示名称
)
```

---

## 3. 弹性仓室约束与共享控制

```js
.portLimit('item_input', 1, 4)    // 最少 1 个，最多 4 个
.portLimit('item_output', 1, 4)
.portLimit('energy_input', 1, 2)
.portTier('energy_input', ['steel', 'hv']) // 按角色限制全局允许的仓室等级
.allowSharedPorts(false)          // 默认 false：禁止两台控制器共享同一个仓室
```

---

## 4. 可变层数多方块（`.repeatableLayer`）

支持工业高炉、蒸馏塔、多节反应堆等纵向可扩展结构：

```js
.repeatableLayer(1, 1, 4) // 第 1 层可纵向叠 1~4 层（上限 32，不可指定控制器所在层）
```

- 匹配引擎从 `maxRepeat` 向 `minRepeat` 贪心匹配，优先命中最高有效叠层数。
- 空间索引自动注册最大高度包围盒，在高处加层或拆块会立即触发重新校验。
- 所有生命周期钩子与 UI 动态文本可通过 `ctx.repeatCount` 读取实际叠层数。
- JEI 与 EMI 结构页右侧自动显示 `可叠层: 1~4`。

---

## 5. 缺电策略与工作音效简写

```js
.onEnergyLoss('pause') // 默认：缺电暂停推进，保留进度且不吞料
.onEnergyLoss('decay') // 每缺电 1 tick 回退 2 tick 进度（最低归零），不吞料
.onEnergyLoss('reset') // 断电直接进度归零，待复电重新推进，不吞料

.workingSound('minecraft:block.blastfurnace.fire_crackle')           // 默认音量 0.6、音高 1.0、每 20 tick 播放一次
.workingSound('minecraft:block.blastfurnace.fire_crackle', 0.6, 1.0, 20)
```

---

## 6. 高性能空间索引与跨区块 `SUSPENDED` 保护

- **绝不每 tick 扫描 3D 矩阵**：每台控制器将世界包围盒登记到按维度与区块分桶的空间索引（`MultiblockSpatialIndex`），仅在包围盒内有方块变化时触发重验（辅以可配置的低频兜底间隔 `.fallbackCheckInterval(100)`）。
- **跨区块挂起冻结**：校验前先检查所跨全部区块是否均已加载且处于 tick 状态，绝不触发强加载。邻区块卸载时，已成型控制器自动切入 `SUSPENDED` 挂起态：
  - 保留当前运行配方与进度；
  - 绝不误拆结构、不触发 `onBreak`、不拆除代理块或解绑仓室；
  - 回到区块加载完成后无缝恢复为 `FORMED` 并继续完成配方。
