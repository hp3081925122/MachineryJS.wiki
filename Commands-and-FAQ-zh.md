**语言：** [English](Commands-and-FAQ) | **简体中文**

# 指令与常见问题

## 1. 内置调试与测试指令

| 指令 | 权限 | 说明 |
| --- | --- | --- |
| `/machineryjs list` | 所有玩家 | 列出所有已加载的多方块机器定义及对应控制器方块 ID。 |
| `/machineryjs check` | 所有玩家 | 立即校验准星指向的控制器，输出当前状态（`FORMED` / `UNFORMED` / `SUSPENDED`）、`repeatCount`、`proxiedBlocks`、已绑定仓室列表或精确缺块/错块坐标。 |
| `/machineryjs build` | OP（权限 2） | 按蓝图在准星指向的控制器处一键搭建最小有效测试结构，便于快速调试。 |

---

## 2. ProbeJS / VS Code 智能提示

模组内与 [GitHub 仓库](https://github.com/hp3081925122/MachineryJS/blob/1.21.1-neoforge/src/main/resources/docs/machineryjs.d.ts) 均附带完整的 `docs/machineryjs.d.ts` 类型声明文件，完整覆盖 `MachineryEvents`、机器构建器、UI 构建器、整体 Geo 模型构建器、`MachineContextJS` 上下文与加工配方构建器。

---

## 3. 常见问题排查

### 结构看起来摆对了，为什么还是显示未成型（`UNFORMED`）？
- 将准星对准控制器执行 `/machineryjs check`，会直接列出具体出错的世界坐标 `(x, y, z)`、期望方块和实际方块。
- 若脚本中写了 `.where(' ', 'air')`，请确认机器内部没有火把、杂草或光源方块占用空气格。
- 检查 `.portLimit(...)` 仓室数量上下限与 `.portTier(...)` 等级要求是否满足。

### 配置了 `.formedGeoModel(...)`，为什么成型后还是原来的方块？
- 请确认整合包中已安装 **GeckoLib**。未安装 GeckoLib 时 MachineryJS 会主动保留原方块可见，避免机器变成完全隐形。
- 核对资源包路径：模型必须放在 `assets/<命名空间>/geo/*.geo.json`，贴图在 `assets/<命名空间>/textures/*.png`，动画在 `assets/<命名空间>/animations/*.animation.json`。

### `.formedGeoModel(...)` 能和 `.repeatableLayer(...)` 混用吗？
- 虽然不会报错，但单份 `.geo.json` 模型高度是固定的，无法随 1~4 层动态拉长。建议固定尺寸多方块使用 `.formedGeoModel(...)`，可变叠层高塔保留方块结构表现。

### 跨区块多方块在玩家走远后会被误拆或丢进度吗？
- 不会。邻区块卸载或停止 tick 时控制器自动切入 `SUSPENDED` 挂起态，完整保留当前配方进度、不触发 `onBreak`、不强加载区块；回到区块后无缝恢复运行。
