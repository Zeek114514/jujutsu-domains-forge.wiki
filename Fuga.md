# 灶·开 · Fūga

当前源码版本 **1.1.0-preview.6**，Minecraft Java 1.20.1 / Forge 47.x / JDK 17。正式版 v1.0.0 不含此功能；从当前源码构建或从 [Actions 构建产物](https://github.com/Zeek114514/jujutsu-domains-forge/actions/workflows/build.yml) 获取预览 JAR。

## 按键与演出

| 按键 | 功能 |
| --- | --- |
| H | 施放火矢，蓄势时可以转头瞄准 |
| O | 重置独立的 10 秒冷却，不打断或重复当前施放 |

按键可在设置中修改，HUD 会显示实际绑定键、施放与冷却状态。U/J/K 继续控制原有领域。

约 1.5 秒达到最大蓄力，在「Fuga」台词期间保持，约 2.7 秒射出。火弓全高约 5.7 格，双环聚火圈扩至半径约 18 格，上升旋涡约 12 格高。

火矢射程最多 64 格，命中后爆燃约 6.6 秒：火海直径约 400 格、火柱约 240 格高、三重冲击波最远约 300 格。实际可见范围受视距和地形遮挡影响。

![灶·开蓄力实机](https://raw.githubusercontent.com/Zeek114514/jujutsu-domains-forge/main/docs/images/fuga-charge-preview.png)

## 三段声音

- 蓄力开始播放选中的 Fuga 台词片段。
- 发射时播放约 0.60 秒的破空声，定位在发射点。
- 达到实际命中点时停止射出声，播放约 6.41 秒的爆燃余响，定位在命中点。

射出与爆燃声的衰减距离分别为 96/384 格，遵循游戏音效及模组音量设置。取消施放或切换世界会清理相关声道。音频沿用用户选择的 Soundboards.gg / Isuk 源录音，不声明为原创或 CC0；[处理与来源](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/requested_voice/fuga_manifest.json)单独记录。

## 范围与验证

当前是纯特效预览，不造成伤害，不点燃或破坏方块，未接入御厨子粉尘引爆、领域强化或第一人称双手动画。

64 项无窗口检查和独立 Forge 47.4.20 世界的流程测试通过；实际音频声道在近落点相隔 2 tick、较远落点相隔 5 tick，均只触发一次。取消蓄力和停止爆燃长尾也已验证。尚未完成人工试听校准、多人及光影兼容验收。

[完整指南](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/FUGA_PREVIEW.md) · [验证记录](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/FUGA_VALIDATION.md) · [开发进度](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/PROGRESS.md)
