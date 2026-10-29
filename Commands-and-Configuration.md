# 指令、对峙与配置

## 管理员指令

`/domain` 指令需要权限等级 2，即通常的管理员权限或单人启用作弊。

| 指令 | 用途 |
| --- | --- |
| `/domain clash` | 在两侧生成无量空处与御厨子的对峙演示 |
| `/domain spawn void` | 生成无量空处演示 |
| `/domain spawn shrine` | 生成御厨子演示 |
| `/domain clear` | 解除自己生成的演示领域 |
| `/domain energy <targets> <value>` | 设置选定实体咒力，范围 0–1000000 |
| `/domain terrain true` | 开启真实地形破坏 |
| `/domain terrain false` | 关闭地形破坏 |

示例：

```mcfunction
/domain energy @e[type=minecraft:zombie,distance=..20] 100
/domain clash
/domain clear
```

U 控制本人直接施展的领域，`/domain clear` 针对自己生成的演示领域。两者不是同一个清理入口。最多同时存在 8 个领域，退场中的也计入。

## 对峙规则

双方完全成型后的重叠区域互相抵消必中，非重叠区域正常生效。对峙演示可以看到一半宇宙、一半血红天空和交界亮缝；两段台词可能同时播放。

无量空处外壳初始完整度为 100%。御厨子中心在结界外部、攻击范围触及球壳时，每 0.5 秒按施术者咒力削减外壳，默认咒力下约 4 秒击碎。

完整外壳庇护内部目标；外壳退场后失去庇护，封闭边界在退场完成后释放。这是当前同等精度的实现，不是完整的术式优劣裁判系统。

## 配置文件

首次运行生成 `config/unlimitedvoid-common.toml`。

| 配置项 | 默认值 | 范围 / 作用 |
| --- | --- | --- |
| `shrineRadius` | 200 | 16–200，御厨子半径，单位格 |
| `casterEnergy` | 100.0 | 1–1000000，默认施术者咒力 |
| `livingEntityEnergy` | 100.0 | 0–1000000，默认生物咒力 |
| `shrineTerrainDamage` | false | 是否真实破坏方块 |
| `blocksDestroyedPerTick` | 96 | 1–512，每个御厨子每 tick 的破坏上限 |
| `domainSoundVolume` | 0.8 | 0–1，模组自定义声音总增益 |
| `domainAmbience` | true | 是否启用领域内低声环境循环 |

通过指令写入的实体咒力会覆盖默认值。模组声音也受原版声音分类滑块影响。

## 地形预算与保护

**开启地形破坏会永久修改世界。** 在重要存档中调整前，应先备份或使用测试世界。

每个御厨子每 tick 最多检查 4096 个候选，默认最多破坏 96 块。只访问已加载区域，不生成新区块、不破坏不可破坏方块、不移除液体、不生成掉落物，并通过 Forge 破坏事件。

完整无量空处内部暂停地形斩击，外部仍按预算处理；外壳退场后失去庇护。领地保护模组是否完整兼容仍需具体测试。

## 灶·开1.2.0配置

`config/unlimitedvoid-common.toml`新增：

```toml
fugaCombatEnabled = true
fugaDamageRadius = 200.0
fugaBaseDamage = 240.0
fugaDustDamage = 480.0
```

关闭fugaCombatEnabled可保留演出而关闭新的火矢伤害。原有shrineTerrainDamage仍独立且默认false。

未修改的旧默认16/32/80组合自动迁移为200/240/480；其他自定义组合保留。

## 苍、赫、虚式·茈

Z施放苍（按住蓄力）、X施放赫、C施放茈，K重置这些术式冷却。独立配置`limitlessTerrainDamage = false`控制茈的方块破坏；`/domain terrain`仍只控制御厨子。详见[术式指南](Limitless)。

## NPC濒死变身（1.10.6）

`config/unlimitedvoid-common.toml`：

```toml
npcNearDeathTransformationChance = 0.5
```

高专五条→觉醒五条、惠皮宿傩→原身宿傩在首次濒死时按该概率判定，每名角色一生一次。失败结果也保存；改概率、再次受伤或读档不会重抽已经失败的判定。0关闭这两种濒死变身，1让尚未判定的NPC必定成功。物品主动变身不受此参数影响。详细机制见[角色](NPCs)。
