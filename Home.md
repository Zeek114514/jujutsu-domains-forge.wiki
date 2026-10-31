# 咒术领域 · Jujutsu Domains

**Zeek114514 的个人 Minecraft Java 模组作品。当前正式版 v1.11.0。**

包含无量空处、开放式伏魔御厨子、领域对峙、灶·开，以及苍、赫与虚式·茈。新术式提供吸引、斥力击飞和苍赫融合演出，继续使用原版方块手臂。1.4.0重做球体、流动能量、苍赫融合、茈的星点闪电与背景折射；保留此前出招语音。

[下载1.11.0](https://github.com/Zeek114514/jujutsu-domains-forge/releases/tag/v1.11.0) · [项目源码](https://github.com/Zeek114514/jujutsu-domains-forge) · [开发进度](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/PROGRESS.md) · [1.4.0特效验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/LIMITLESS_ORBS_VALIDATION.md)

1.10.0新增六种角色的变身/战斗AI、无下限防御、反转术式、NPC领域对抗与宿傩修复，以及拥有独立模型、影池召唤和逐步适应的魔虚罗。创造栏包含七种生成蛋与眼罩、手指，共九项。

![魔虚罗实机](https://raw.githubusercontent.com/Zeek114514/jujutsu-domains-forge/main/docs/images/mahoraga-horizontal-1.10.5.png)

[角色与变身](NPCs) · [魔虚罗与适应](Mahoraga)

1.10.6重做魔虚罗四种攻击动作、水平法轮及羽翼状眼侧造型；适应后持续成长不设体型上限。高专觉醒和惠皮原身变身改为默认50%的一生一次判定，失败保存且不重抽。

[四种攻击实机演示](https://github.com/Zeek114514/jujutsu-domains-forge/releases/download/v1.10.6/mahoraga-attacks-1.10.6.mp4) · [当前验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/MAHORAGA_ATTACK_ANIMATION_VALIDATION.md)

## 快速入口

| 内容 | 页面 |
| --- | --- |
| 安装、升级 | [安装与快速开始](Installation) |
| 封闭结界、定身 | [无量空处](Unlimited-Void) |
| 神龛、斩击、镜面 | [伏魔御厨子](Malevolent-Shrine) |
| 苍、赫、茈与冷却 | [无下限术式](Limitless) |
| 火矢、伤害、粉尘强化 | [灶·开](Fuga) |
| 演示、咒力、配置 | [指令与配置](Commands-and-Configuration) |
| 构建和测试 | [开发](Development) |
| 兼容性与验证范围 | [排错与验证](Troubleshooting-and-Validation) |
| 作者和素材许可 | [作者与素材](Credits-and-Licenses) |

U展开/解除领域，J切换，K重置领域熔断与新术式冷却；H施放灶·开，O重置它的独立冷却。Z施放苍、X施放赫、C施放茈；Z可按住蓄力。按键可修改。普通火矢默认200格伤害半径；自己的御厨子粉尘满后可消耗并强化为领域范围引爆。地形破坏仍默认关闭。

Minecraft Java1.20.1、Forge47.4.10+、Java17。升级时同时替换客户端与服务端；本版领域协议14、无下限协议8，客户端和服务端均需1.11.0。

![空中自爆茈冲击波](https://raw.githubusercontent.com/Zeek114514/jujutsu-domains-forge/main/docs/images/purple-detonation-wave-1.5.png)

1.4.0在普通画面和指定光影组合下检查球体、融合、折射和遮挡，并通过完整术式战斗与声音生命周期检查。双客户端验证沿用1.3.1记录，本轮未重跑联网。

[1.3.1音频来源与处理](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/requested_limitless/README.md) · [音频验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/LIMITLESS_AUDIO_VALIDATION.md)。

1.4.1合入确认的解与捌斩痕：白色尖刃、红黑裂口、掠动和交叉闪现。普通画面符合确认预览，指定光影可显示斩痕与神龛，但血红天空/镜面覆盖存在限制。见[本版斩击验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/SHRINE_SLASH_VALIDATION.md)。当时的灶·开粒子保留为独立试作，现已在1.5.1合入。

1.5.0新增空中自爆茈：向停留的苍射入赫，或向赫射入苍，融合后膨胀约2.2秒并释放半径64格的冲击波。中心基础伤害480点，施术者5%反噬；参数可配置，地形默认保留。无下限通道升级为协议2，客户端/服务端需要同版本。见[玩法](Limitless)与[1.5.0实机、光影和双客户端验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/PURPLE_DETONATION_VALIDATION.md)。

1.5.1将灶·开粒子特效默认启用：聚火火弓、火矢拖尾、上升火团、火星和烟尘。无需额外启动参数；每客户端最多4500个存活粒子、每tick新建300个，保留既有伤害、音效及自爆茈。见[灶·开](Fuga)与[本轮验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/FUGA_PARTICLES_VALIDATION.md)。

![1.5.1灶·开粒子爆燃实机截图](https://raw.githubusercontent.com/Zeek114514/jujutsu-domains-forge/main/docs/images/fuga-particles-burst-1.5.1.png)

1.10.7新增【无辜的孙狗】：100生命、高清照片脸部贴图、和平散步NPC，拥有模组专属栏中的独立刷怪蛋。当前共十项物品。[本轮验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/SUN_DOG_VALIDATION.md)。

![实机截图](https://raw.githubusercontent.com/Zeek114514/jujutsu-domains-forge/main/docs/images/sun-dog-1.10.7.png)

## 1.11.0 更新

五条与宿傩三段近战，动作接触帧与伤害同步，短硬直、防连续控制、轻重击退与收势后接术式；宿傩收势后继续追击。新增第二位照片NPC【孙狗的奴隶】和独立刷怪蛋，默认拴绳跟随，近距离每8秒以20%概率踢一脚、不扣血。当前专属创造栏十一项。

[实机近战预览](https://github.com/Zeek114514/jujutsu-domains-forge/releases/download/v1.11.0/npc-melee-1.11.0.mp4) · [验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/NPC_MELEE_WEIGHT_VALIDATION.md)

![照片NPC实机](https://raw.githubusercontent.com/Zeek114514/jujutsu-domains-forge/main/docs/images/sun-dog-servant-1.11.0.png)
