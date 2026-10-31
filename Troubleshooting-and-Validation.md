## 1.11.0当前验证

2257项规则检查通过。独立无光影客户端：60次近战断言、29项宿傩回归通过，覆盖真实接触帧、连招、短硬直、技能衔接、自动互相攻击、无限突破、领域内移动、破壳与下神龛继续战斗。照片角色与概率拴绳互动另有实机记录。未重测远程多人、实际音频播放和长期群战性能。

[近战记录与视频](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/NPC_MELEE_WEIGHT_VALIDATION.md)

## 1.10.7验证

新增和平照片角色：1671项规则检查通过，独立原版渲染客户端11项检查通过，涵盖真实生成蛋、创造栏、血量、持久性、NBT、客户端同步和高清贴图。未重测远程多人或该角色的光影组合。[记录与截图](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/SUN_DOG_VALIDATION.md)。

## 1.10.6验证

正常构建1671项规则检查通过；真实光影客户端逐招检查四次命中时刻、渲染肘膝/转腰、实际腾空/落地，19项通过。本轮未重测远程多人、完整退出重开存档、长期或极大体型性能。见[当前记录](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/MAHORAGA_ATTACK_ANIMATION_VALIDATION.md)。下文各版本记录反映其当时范围。

## 1.10.0当前验证

魔虚罗模型与战斗在真实光影管线通过，创造栏/角色通过，构建667项规则检查通过。多人、完整存档重开和大规模性能未重新验收。详情见[验证记录](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/MAHORAGA_VALIDATION.md)和[宿傩平衡](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/NPC_BALANCE_VALIDATION.md)。

# 常见问题与验证

## 火海很大，为什么远处目标没有受伤？

1.2.0普通火矢伤害默认半径200格，中心240点、边缘60点；最远300格冲击波仍是演出。只有已加载目标参与结算。要触发领域范围强化，需要自己的御厨子成型、粉尘达到100%，并且火矢在该领域内命中。每次施放每目标只结算一次；队友、宠物、抗火、普通墙体遮挡和完整外部结界都可能保护目标。

## 双方连不上或按键不一致

客户端和服务端都使用1.5.0。本版协议13不同于旧预览版。按键在原有分类中可以修改；H施放、O只重置冷却，不打断当前施放。

## 神龛、镜面和复杂地形

神龛从脚下最近碰撞面升起，但整个建筑体积避障尚有限制，低矮洞穴可能穿模。镜面只改变地表颜色，不抹平实际碰撞；反射附近实体，不反射完整地形。灶·开火海按预算持续取样，在洞穴中避免落到头顶地面。未加载地形暂用命中点水平面，不强制生成区块。

## 光影和性能

实测Oculus1.8.0 + Embeddium0.3.31 + Complementary Reimagined5.2.2，并确认真正启用Iris管线。其他组合不作保证。视距、雾与地形会遮挡远景；降低粒子设置可减少演出密度。

1.1.0通过147项无窗口检查、真实双客户端本机TCP同步、晚到/重复包、音效去重、普通与粉尘伤害、八组演出、96实体预算和镜面状态恢复检查。960×540、视距8、RTX3060 Laptop的固定采样窗口约8.6–8.7ms/帧，不是全流程最低帧率或所有硬件保证。

[完整1.1.0验证记录](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/FUGA_COMBAT_VALIDATION.md)。公网延迟压力、全部整合包和所有光影没有被一概列为已验收；音频声道检查不等于人工耳听校准。

历史记录：[v1.0.0发布验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/VALIDATION.md)、[旧预览验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/FUGA_VALIDATION.md)。

[1.2.0范围伤害、配置迁移与结印验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/DOMAIN_SEALS_VALIDATION.md)。

[1.2.1原版方块手臂结印验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/VANILLA_SEALS_VALIDATION.md)。

[1.3.0苍、赫、茈验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/LIMITLESS_VALIDATION.md)：双客户端、伤害与运动、地形开关、取消清理和指定真实光影管线。

1.4.0的苍、赫与茈在世界光影最终合成后绘制，修复Oculus下球体被覆盖的问题，并保存世界深度做遮挡。逐球折射与GPU性能受分辨率和屏幕覆盖面积影响。见[1.4.0球体验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/LIMITLESS_ORBS_VALIDATION.md)。

## 1.4.1御厨子斩击与光影限制

解和捌加入白色尖刃、红黑裂口、短暂闪现与目标附近交叉斩痕。普通画面符合确认预览。Oculus1.8.0 / Embeddium0.3.31 / Complementary Reimagined5.2.2下斩痕和神龛可见，但血红天空与镜面地面覆盖未正常显示，不能算完整领域背景兼容通过。161项规则检查与实际采集范围见[1.4.1验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/SHRINE_SLASH_VALIDATION.md)。

## 空中苍赫无法融合

仅同一施术者的两种相反术式在空中实际碰撞才会融合。瞄准暂留的能量球；单独赫约32格停留，但在弹道前方存在可命中的苍时会继续飞行。墙壁、未加载区域、超过约8秒停留时间都会影响组合。无下限通道协议2需要客户端与服务端同版。自爆茈默认有5%施术者反噬，可将`purpleDetonationBacklash`设为0关闭。详见[1.5.0验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/PURPLE_DETONATION_VALIDATION.md)。

## 1.5.1灶·开粒子

默认启用，无需JVM参数。若仍显示旧网格效果，检查mods中是否只保留一个当前JAR并重启游戏。粒子设置和视距影响密度及可见范围。250项规则、21项普通客户端战斗检查、指定光影下纹理/管线/取消清理通过；没有把本轮单客户端验证视为多人并发或全硬件性能保证。见[粒子验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/FUGA_PARTICLES_VALIDATION.md)。
