**语言：** [English](Recipes-and-Hooks) | **简体中文**

# 配方与生命周期钩子

## 1. 多方块加工配方（`event.recipes.machineryjs.process`）

在 `kubejs/server_scripts/` 的 `ServerEvents.recipes(event => ...)` 中注册：

```js
ServerEvents.recipes(event => {
  event.recipes.machineryjs.process('kubejs:electric_blast_furnace')
    .duration(100)                              // 耗时 tick（默认 100）
    .energyPerTick(64)                          // 每 tick 消耗 64 FE
    // .generateEnergyPerTick(256)              // 或每 tick 向能量输出仓发电 256 FE
    // .energyTotal(5000)                       // 可选：配方启动时一次性扣除 FE
    .priority(10)                               // 优先级越高越先匹配
    .itemIn('2x minecraft:raw_iron')            // 物品 ID 或 #标签（支持数量）
    .itemIn('minecraft:coal', 0.5)              // 50% 概率消耗
    .catalystItem('minecraft:blaze_powder')     // 催化剂（必须存在但不消耗）
    .fluidIn('minecraft:water', 250)            // 流体 ID 或 #标签 + mB
    .catalystFluid('minecraft:lava', 100)       // 流体催化剂（不消耗）
    .itemOut('3x minecraft:iron_ingot')
    .itemOut('minecraft:gold_nugget @ 35%')     // 概率输出简写（也支持 .itemOut(item, 0.35)）
    .fluidOut('minecraft:water', 100, 0.5)      // 流体输出与可选概率
    .requireControllerSlot(0, 'minecraft:blaze_rod') // 要求控制器槽位 #0 放入指定物品/标签（自动显示为 JEI/EMI 催化剂）
    .data({ minTemp: 3600, tier: 'hv' })        // 配方元数据，钩子中通过 ctx.recipeData 读取
    .jeiInfo('需要 3600K 金块线圈')             // 自动渲染在 JEI / EMI 配方页底部
    .id('kubejs:ebf/iron_smelting')
})
```

> **防吞料保证**：配方跑满 100% 时若输出仓已满，机器会安全停留在完成点等待清理，绝不丢失产物。

---

## 2. 生命周期与数值修正钩子

在 `MachineryEvents.multiblock` 构建器中直接挂接：

```js
MachineryEvents.multiblock(event => {
  event.create('kubejs:electric_blast_furnace')
    // ... 蓝图与仓室 ...
    .baseParallel(1)
    .workingTickInterval(10) // 运行中 onWorkingTick 触发间隔（默认每 10 tick 一次）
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
        ctx.cancel(`温度不足: 需要 ${minTemp}K`)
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

## 3. `MachineContextJS` 上下文速查

| 属性 / 方法 | 类型 | 说明 |
| --- | --- | --- |
| `ctx.level` / `ctx.pos` / `ctx.facing` | `Level` / `BlockPos` / `Direction` | 控制器所在维度、坐标与水平朝向 |
| `ctx.machineId` | `ResourceLocation` | 当前机器定义 ID |
| `ctx.formed` / `ctx.working` / `ctx.suspended` | `boolean` | 成型、运行、跨区块挂起状态标志 |
| `ctx.progress` / `ctx.duration` / `ctx.parallel` | `number` | 当前配方进度、总耗时与实际并行数 |
| `ctx.repeatCount` | `number` | `.repeatableLayer(...)` 实际匹配叠层数（固定机器恒为 `1`） |
| `ctx.recipe` / `ctx.recipeId` | `MultiblockRecipe?` / `ResourceLocation?` | 当前正在校验或执行的配方与 ID |
| `ctx.recipeData` / `ctx.getRecipeData(key)` | `Map<String, Object>` | 读取配方 `.data({...})` 附加的自定义元数据 |
| `ctx.machineData` | `Map<String, Object>` | 持久化机器自定义数据表（自动随控制器 NBT 存档） |
| `ctx.totalEnergy` / `ctx.maxEnergy` | `number` | 所有绑定能量输入仓的总电量与总容量 |
| `ctx.countMatched(symbol, blockOrTag)` | `number` | 统计某符号实际匹配到的指定方块或 `#标签` 数量（自动解包代理占位方块） |
| `ctx.getControllerSlot(index)` | `ItemStack` | 读取控制器自带槽位中的物品 |
| `ctx.setControllerSlot(index, stack)` | `void` | 修改/替换控制器槽位物品（适合祭坛中心原位转化） |
| `ctx.spawnItem(stack, relX, relY, relZ)` | `void` | 以控制器相对坐标（自动旋转）生成产物掉落物 |
| `ctx.getPorts(role)` | `BlockPos[]` | 获取指定角色已绑定的仓室坐标列表 |
| `ctx.spawnParticle(id, relX, relY, relZ, count, ...)` | `void` | 以控制器相对坐标（自动旋转）播放粒子 |
| `ctx.playSound(soundId, volume, pitch)` | `void` | 在控制器位置播放音效 |
| `ctx.cancel(reason?)` | `void` | 在 `beforeRecipe` 中拦截配方并在 UI 中显示拒绝原因 |
| `ctx.markDirty()` | `void` | 手动标记控制器 NBT 已变更 |
