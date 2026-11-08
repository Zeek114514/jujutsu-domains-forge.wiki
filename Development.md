# 开发与构建

需要JDK17，使用仓库中的Gradle Wrapper。

```powershell
.\gradlew.bat --no-daemon build
```

产物为`build/libs/unlimited-void-1.20.1-1.12.1.jar`。当前构建运行14278项规则检查，不启动游戏。显式实机测试与这些规则检查分开记录。

显式实机测试使用`-PvisualTest=true jar`构建专用测试包，再运行`tools/run_fuga_qa.py`，见[QA工具说明](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/tools/visualTest/README.md)。它使用独立身份、新目录和全新存档；普通包不含测试入口。不能把测试包当正式模组发布。

主要实现包括FugaService服务端时序、FugaCombat伤害、DomainService粉尘状态、FugaClient同步、FugaHands双臂与FugaParticles有界粒子、FugaBowRenderer连续弓身（旧FugaRenderer保留为备用路径）。镜面绘制保存并恢复实际帧缓冲/视口，避免扰动光影通道。

[当前音频验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/LIMITLESS_AUDIO_VALIDATION.md) · [进度](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/PROGRESS.md) · [代码](https://github.com/Zeek114514/jujutsu-domains-forge)

领域结印套件：测试包构建后使用启动器的`--mode plain --suite seals`，或`--mode shader --suite seals`验证指定光影组合。

Z施放苍（可按住蓄力）、X施放赫、C施放虚式·茈，K同时重置新术式冷却。详见[无下限术式](Limitless)。

新术式验证使用测试启动器的`--suite limitless --mode network`或`--suite limitless --mode shader`。1.4.0球体由着色器实时生成；该旧生成器的合成音效不会替代1.3.1导入的角色音频。

[1.4.0球体、折射与遮挡验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/LIMITLESS_ORBS_VALIDATION.md)。

1.4.1斩痕采集使用`--suite slashes --mode plain`或`--mode shader`，属于画面采集；不是完整战斗回归。见[斩击验证与光影背景限制](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/SHRINE_SLASH_VALIDATION.md)。

空中自爆茈套件使用`--suite combo --mode plain|network|shader`；旧术式回归仍用`--suite limitless`。1.5.0网络主机24项/远端3项、指定光影25项、旧术式普通实机37项通过，见[实际验证和限制](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/PURPLE_DETONATION_VALIDATION.md)。

1.5.1：`--suite particles --mode plain|shader`采集粒子，检查纹理、存活上限与取消清理；shader断言真实Iris管线。普通客户端战斗套件21项通过，本轮没有重测多人并发/长期性能。见[粒子验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/FUGA_PARTICLES_VALIDATION.md)。

1.10.0新增`mahoraga`模型及`mahoragacombat`战斗套件；`npcdomains`检查领域，`sukunabalance`检查宿傩修复。见[当前验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/MAHORAGA_VALIDATION.md)。这些独立实机与规则检查不代表本版远程多人或大规模性能验收。

1.10.6新增`--suite mahoragaanim --mode plain|shader`，对真实目标逐招启动四种攻击并采集实机画面；检查真实伤害时刻、渲染肘膝/转腰、实际腾空和落地。[本轮验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/MAHORAGA_ATTACK_ANIMATION_VALIDATION.md)。

1.10.7新增 `--suite sundog --mode plain`，检查真实刷怪蛋生成、专属栏、名称、血量、NBT、客户端同步与1024高清资源；11项实机通过。正常构建仍为1671项规则检查。

1.12.0增加`validateNpcAttackMotion`（586项，正常构建总2257项）与独立`npcweight`套件；60次近战断言、29项宿傩回归通过。`sundogservant`验证新照片角色，`sundogprank`验证原版拴绳、跟随和概率踢击。实机与纯规则检查分开记录。

1.12最终复验包含44项咒具/三形态测试、主端39/远端4项双客户端检查及65秒群战。[发布验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/RELEASE_1_12_VALIDATION.md)。咒具资产生成器为tools/create_cursed_tool_assets.py（Pillow）；已提交生成结果，普通构建无需Python。

1.12.1只热修双刀第一人称绘制，复验44项咒具检查及静止/挥击/左手视角，没有把1.12.0群战或光影记录当作重新执行。
