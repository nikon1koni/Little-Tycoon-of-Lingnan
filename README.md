# 岭南小富翁

> 南国商道，岭南风情，由你来开拓。

![Unity](https://img.shields.io/badge/Unity-2022.3.62f1-000000?logo=unity&logoColor=white)
![URP](https://img.shields.io/badge/Pipeline-URP%2014.0.12-4C6EF5)
![C Sharp](https://img.shields.io/badge/C%23-9.0-239120?logo=csharp&logoColor=white)
[![Release](https://img.shields.io/github/v/release/nikon1koni/Little-Tycoon-of-Lingnan?label=release&color=orange)](https://github.com/nikon1koni/Little-Tycoon-of-Lingnan/releases)
[![Downloads](https://img.shields.io/github/downloads/nikon1koni/Little-Tycoon-of-Lingnan/total?color=brightgreen)](https://github.com/nikon1koni/Little-Tycoon-of-Lingnan/releases)

> **▶ [点此下载 Windows 可执行版本](https://github.com/nikon1koni/Little-Tycoon-of-Lingnan/releases)**
> 解压到纯英文路径 → 双击可执行文件即玩，无需安装。

---

## ⚡ 快速信息

| | |
|---|---|
| **游戏类型** | 3D 回合制大富翁 / 模拟经营 |
| **开发引擎** | Unity 2022.3.62f1c1 + URP 14.0.12 |
| **对局形式** | 单机；无固定回合上限，压力值累积到阈值即进入破产判定 |
| **团队规模** | 6 人（程序 3 / 策划测试 1 / 美术 2） |
| **我的角色** | 组长 + 主程 |
| **代码规模** | 21 个 C# 脚本 · 约 5,650 行（含 460 行早期弃用方案） |
| **开发周期** | 2026.03 – 2026.06（课余时间） |
| **运行平台** | Windows x64 |

---

## 📖 游戏介绍

《岭南小富翁》是一款 3D 回合制大富翁类模拟经营游戏，主打策略经营、资产积累与岭南文化体验。玩家在岭南古城中掷骰行走、购置商铺、建造升级、应对随机事件，在资金链断裂前把资产滚起来。

- **核心主题**：融合岭南建筑文化，以商业经营为核心玩法
- **目标玩家**：喜欢策略规划、模拟经营、国风题材的休闲玩家

---

## 🎬 游戏演示

下面四段是实机录屏，按一局游戏的推进顺序排列。

**① 开局：掷出 1 点，走到地块上弹出购地面板**

<p align="center">
  <img src="images/01-start.gif" width="440" alt="开局掷骰与购地">
</p>

**② 掷骰行走：棋子逐格跳跃，镜头跟随**

<p align="center">
  <img src="images/02-move.gif" width="440" alt="掷骰行走">
</p>

**③ 事件卡：落脚事件格，三选一结算**

<p align="center">
  <img src="images/03-event.gif" width="440" alt="事件卡三选一">
</p>

**④ 掷出 6 点推进到新地块，继续买地滚动资产**

<p align="center">
  <img src="images/04-build.gif" width="440" alt="掷出6点并购地">
</p>

---

## ✨ 游戏特色

- **掷骰走棋 + 买地建造**：骰子决定步数，落点决定可购买的地块
- **三种收益节奏**：被动收入（按间隔结算）、关联收入（走到已有商铺触发）、一次性收益
- **Buff / Debuff**：收入倍率、骰子增益、移速加成、防御等效果，有持续时间、可叠加等级
- **压力值系统**：每累计 6 次掷骰推进一轮压力，压力满则触发破产判定，逼迫玩家不能无限拖延
- **ShaderGraph 自制雨景**：下雨粒子落到地面产生涟漪，涟漪参数由脚本实时写入材质

## 🏮 建筑与收益

工程内建筑走 `ScriptableObject`（`BuildingData`）配置，目前落地 3 档商铺资产：`SmallHouse` / `MediumHouse` / `LargeHouse`（见 `Assets/Building/BoardData/`）。

| 机制 | 实现 |
|---|---|
| 功能类型 | `BuildingFunctionType { Income, Buff, Mixed }` 三种 |
| 等级 | 每块地 1–4 级（`minTileScale=1`、`maxTileScale=4`），通过 `nextLevelBuilding` 指针串成升级链 |
| 收益公式 | `income = baseIncome × incomeGrowthRate^(level−1)`，指数增长 |
| Buff 值 | `value = baseBuffValue × buffGrowthRate^(level−1)`，持续 `buffDuration` 秒 |
| 配置字段 | `purchasePrice` / `upgradePrice` / `requiredScale` / `buildingPrefab` / `buildingIcon` 全部在 Inspector 里改，策划不碰代码 |

> 策划案共设计了 9 种岭南商铺（茶铺、酒楼、酒肆、古玩店、拍卖行、小摊、钱庄、当铺、交易处），工程内先落地了 3 档通用资产，其余按同样结构扩展。

## 🗺️ 地块系统

`BoardTile.TileType` 共 14 种落点类型，逐类在 `BoardTile.ApplyTileEffect()` 里结算：

| 类型 | 行为 |
|---|---|
| 起点 | 发放工资、恢复状态 |
| 空地块 | 可购买 → 选建筑 → 放置 |
| 事件地块 | 弹出事件面板，玩家做选择 |
| 奇遇地块 | 直接获得金币 / 增益 |
| 负面地块 | 扣钱或触发挑战 |
| 已有商铺 | 触发关联收益或缴纳租金 |
| 监狱 / 税务 / 卡牌等 | 各自独立结算分支 |

## 🛠️ 技术实现

> 下面每条都能在仓库里点到对应代码。

### 1. 回合流转：状态枚举 + 入口守卫

`GameManager` 是单例，用一个 9 值的 `GameState` 枚举描述当前处于哪个阶段（`PlayerTurn` / `Rolling` / `Moving` / `Processing` / `GameOver` 等）。

真正的推进靠**事件回调链**而不是每帧 switch：

```
OnRollDiceButtonClicked
  → OnDiceRolled(value)
  → StartMovePlayer()           // 交给 PlayerMovement
  → OnPlayerMoveComplete()
  → ProcessCurrentTile()        // 交给 BoardTile 结算
  → EndTurn() → StartPlayerTurn()
```

所有输入入口都收在 `StartPlayerTurn()` 这一个汇聚点，并配一个硬守卫：

```csharp
bool CanRollDice() => state == GameState.PlayerTurn && !isMoving && !isInJail;
```

这样"骰子还在滚 / 角色还在走的时候点买地"这类时序 bug 从入口就被挡掉了。

### 2. 骰子：判定是数学，表现是动画

`Dice3DController.RollDice3D()` 里先 `Random.Range(1, 7)` **定下结果**，再用查表拿到六个面对应的目标朝向，接着播一段"看起来很物理"的动画：

- 2 秒内绕随机轴自转，转速按 `rotationSpeed × e^(−2.5t²)` 指数衰减
- 最后 0.4 秒 `Quaternion.Slerp` 收敛到目标朝向

好处是**结果与动画完全解耦**：判定永远不会因为刚体卡住而卡住，也保证了确定性。六面朝向由编辑器工具 `DiceFaceCalibrator`（内嵌 `CustomEditor`）标定，美术调完模型直接重跑一次校准即可。

### 3. 收益结算链路

```
BoardTile.OnPlayerLanded
  → CheckLinkedBuildingIncome()        // 关联收入：走到已有商铺
  → player.ReceiveCash(amount)
  → NotifyCashChanged()
  → UIManager.UpdateCashDisplay()      // UI 只订阅，不参与计算
```

被动收入按 `IncomeInterval` 节流，避免每帧结算。

### 4. Buff 的统一 tick

所有 Buff 共用 `BuffEffect` 枚举（收入倍率、骰子增益、移速、防御等 6 种），唯一驱动点在 `BoardTile.Update()`：

```csharp
buffDuration -= Time.deltaTime;
if (buffDuration <= 0) ClearBuffs();   // 反向扣掉 Player 上的倍率，保证可逆
```

效果值随等级指数增长（见上表），所以同一套代码既能做"1 级 +10%"也能做"4 级 +46%"。

### 5. 自制 ShaderGraph 雨景

`RaindropCollision` 监听粒子的 `OnParticleCollision`，把落点与强度交给 `RippleManager`，后者每帧把 4 个参数写进材质：

```csharp
material.SetVector("_RipplePosition", pos);
material.SetFloat("_RippleRadius", r);
...
```

配套的 `RainRipples.shadergraph` 在 `Assets/Shader/` 里，是这套效果的核心。

### 6. 相机：跟随 + 自由漫游

`CameraController` 用阈值 `0.01` 判断玩家是否静止，停跟 1 秒后自动切到 WASD 自由漫游（球面偏移 `rotatedOffset`），玩家可以随时环视棋盘，走起来又自动回到跟随。

---

## 📁 项目结构

```
Little-Tycoon-of-Lingnan/
├── README.md
├── .gitignore
├── images/                       # 演示动图（README 引用）
├── docs/                         # 项目文档
│   ├── game-design.md            # 游戏设计文档
│   └── teamwork.md               # 团队分工
└── 岭南小富翁/                     # Unity 工程根目录
    ├── Assets/
    │   ├── Script/                 # 21 个 C# 脚本（见下表）
    │   ├── Scenes/                 # start（主菜单）/ New（对局）
    │   ├── Building/BoardData/     # 建筑 SO 资产（Small/Medium/LargeHouse）
    │   ├── Prefabs/                # 地块、建筑、角色、UI 预制体
    │   ├── Art/                    # 贴图与美术资源
    │   ├── Material/               # 材质
    │   ├── Shader/                 # ShaderGraph（含 RainRipples）
    │   ├── Settings/               # URP 管线资产（High/Medium/Low/Very High）
    │   ├── Light/                  # 光照设置 FirstLight.lighting
    │   ├── Editor/                 # 编辑器工具
    │   ├── Animation/              # Animator 资源
    │   └── TextMesh Pro/
    ├── Packages/                   # manifest.json（URP 14.0.12）
    └── ProjectSettings/            # 2022.3.62f1c1
```

### 核心脚本导航

| 文件 | 行数 | 职责 |
|---|---|---|
| `GameManager.cs` | 1181 | 单例主控：回合流转、压力值、破产判定、租金结算 |
| `UIManager.cs` | 1281 | 全部界面（建筑选择、事件、结算、Toast） |
| `BoardTile.cs` | 834 | 单块地块：14 类落点结算、租金、升级链、Buff、收入 |
| `PlayerMovement.cs` | 402 | 逐格移动，`sin(t·π)` 抛物线跳跃 |
| `Player.cs` | 251 | 玩家数据：现金、资产、Buff 倍率 |
| `Dice3DController.cs` | 202 | 3D 骰子：定点数 + 朝向动画（对局在用） |
| `BuildingData.cs` | 175 | 建筑 SO 定义：收益/Buff 公式、升级链 |
| `BuildingTileGenerator.cs` | 161 | 运行期生成建筑地块 |
| `CameraController.cs` | 158 | 跟随 + 静止 1 秒后转自由漫游 |
| `DiceFaceCalibrator.cs` | 128 | 骰子六面朝向校准工具（内嵌 CustomEditor） |
| `RippleManager.cs` | 102 | 把涟漪参数写进 ShaderGraph 材质 |
| `BuildingDataConfig.cs` | 93 | 建筑资产清单 |
| `BoardManager.cs` | 66 | 子物体收集、按 `tileID` 排序与取步 |
| `RaindropCollision.cs` | 62 | 粒子碰撞 → 触发涟漪 |
| `MainMenuManager.cs` | 50 | 主菜单 → 载入对局场景 |
| `GameTester.cs` | 43 | 调试跳格 |
| `EnhancedPlayerMovement.cs` | 211 | 早期移动方案（Curve + 挤压拉伸），已弃用 |
| `DiceController.cs` | 122 | 早期纯 UI 骰子，已弃用 |
| `CameraFollow.cs` | 76 | 早期跟随，已弃用 |
| `SmoothCameraFollow.cs` | 18 | 初版 `SmoothDamp` 跟随，已弃用 |
| `BoardGenerator.cs` | 33 | 早期网格生成，已弃用 |

## 📂 项目文档

| 文档 | 内容 |
| --- | --- |
| [📄 游戏设计文档](docs/game-design.md) | 核心框架、设计价值、棋盘与目标系统、核心循环、经济系统、美术音频方向，附「设计稿与最终实现的差异」 |
| [📄 团队分工](docs/teamwork.md) | 6 人分工、协作方式与排期约定 |

## 👥 开发团队与分工

6 人小组协作完成：

- **方炜杰**（组长 / 主程）
  项目统筹与排期、整体框架、系统功能模块开发、场景逻辑
- **潘晏廷**（策划 / 测试）：玩法与数值设计、事件与地块配置、功能回归
- **何俊豪、李晓波**（程序）：系统功能模块开发、场景逻辑
- **姚俨逵、陈骏**（美术）：岭南建筑模型、UI 界面、特效与海报

## 🚀 环境与运行

| 项 | 说明 |
|---|---|
| Unity 版本 | **2022.3.62f1c1** |
| 渲染管线 | URP **14.0.12** |
| 依赖 | URP、UGUI、TextMeshPro、Timeline |

### 从源码运行

1. Unity Hub 添加 `岭南小富翁/` 目录，版本选 2022.3.62f1c1
2. 打开 `Assets/Scenes/start.unity`
3. Play

## 🧰 技术栈

- **游戏引擎**：Unity 2022.3.62f1
- **编程语言**：C#
- **渲染**：URP 14.0.12 + ShaderGraph（自制雨滴涟漪）
- **UI**：UGUI + TextMeshPro
- **数据驱动**：ScriptableObject
- **版本管理**：Git / GitHub

---

<p align="center">
  <sub>Made by 方炜杰 · 广州软件学院 · 数字媒体技术 2027 届</sub>
</p>
