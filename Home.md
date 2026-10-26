# 咒术领域 · Jujutsu Domains

> 以领域展开，改变战场。

**Zeek114514 的个人 Minecraft Java 模组作品。** 在 Forge 1.20.1 中实现《咒术回战》风格的无量空处、开放式伏魔御厨子、领域对峙和灶·开火矢演出。

当前正式版为 **v1.0.0**，基于开发版 0.15.0 整理发布。它包含领域演出、服务端判定、可站立的临时神龛、镜面地面、咏唱音频及配置选项，不是完整的原作术式或职业系统。

当前源码已更新为 **1.1.0-preview.6**：新增灶·开蓄力、火矢、大范围爆燃与分阶段音效。正式下载版仍为 **v1.0.0**，不包含灶·开；预览版请构建源码或获取 Actions 构建产物。

## 快速入口

| 你想做什么 | 阅读页面 |
| --- | --- |
| 下载并开始游玩 | [安装与快速开始](Installation) |
| 了解封闭结界与定身 | [无量空处](Unlimited-Void) |
| 了解神龛、斩击与镜面 | [伏魔御厨子](Malevolent-Shrine) |
| 体验火矢、火海与分阶段音效 | [灶·开预览](Fuga) |
| 演示对峙、修改咒力和配置 | [指令与配置](Commands-and-Configuration) |
| 从源码编译或理解代码 | [开发与构建](Development) |
| 排查问题、了解验证范围 | [常见问题与验证](Troubleshooting-and-Validation) |
| 核对代码与音频许可 | [作者与素材](Credits-and-Licenses) |

## 操作按键

| 按键 | 功能 |
| --- | --- |
| U | 展开当前领域；再次按下主动解除 |
| J | 切换无量空处 / 伏魔御厨子 |
| K | 重置术式熔断，方便体验和演示 |
| H | 灶·开：蓄力、吟唱后射出火矢（预览版） |
| O | 重置灶·开独立冷却（预览版） |

按键可在游戏设置中修改。两种领域共用 40 秒熔断，完全成型后的攻击期约 20 秒，解除有约 2 秒过渡。

## 灶·开新进展

约 1.5 秒满蓄力，Fuga 台词期间保持，约 2.7 秒射出；火海直径约 400 格，火柱约 240 格高，冲击波扩至约 300 格。台词、射出和实际命中分别触发音效。当前为纯特效预览，不造成伤害或地形破坏。

[开发进度](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/PROGRESS.md) · [预览版验证](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/docs/FUGA_VALIDATION.md)

![灶·开预览实机](https://raw.githubusercontent.com/Zeek114514/jujutsu-domains-forge/main/docs/images/fuga-charge-preview.png)

## 推荐运行环境

**Minecraft Java 1.20.1 · Forge 47.4.10 或更高的 47.x · Java 17**。多人客户端和服务端安装相同版本。不同光影、其他模组与所有 Forge 47.x 组合尚未全面验证。

[下载 v1.0.0](https://github.com/Zeek114514/jujutsu-domains-forge/releases/tag/v1.0.0) · [项目源码](https://github.com/Zeek114514/jujutsu-domains-forge) · [报告问题](https://github.com/Zeek114514/jujutsu-domains-forge/issues)

![开发过程中的无量空处](https://raw.githubusercontent.com/Zeek114514/jujutsu-domains-forge/main/docs/images/unlimited-void-development.png)

*开发过程实机截图，用于展示氛围；不是本次正式发布的全场景视觉验收。*

最后核对：2026-10-26。项目为非官方同人模组，与 Minecraft、Mojang、Microsoft 或《咒术回战》权利方不存在官方关联。
