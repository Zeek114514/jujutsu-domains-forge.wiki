# 安装与快速开始

## 版本要求

| 项目 | 要求 |
| --- | --- |
| 游戏 | Minecraft **Java 1.20.1** |
| 加载器 | **Forge 47.4.10–47.x**，不支持将该 JAR 直接用于 Fabric |
| Java | **64 位 Java 17** |
| 正式发布版 | **v1.0.0** |
| 当前源码预览版 | **1.1.0-preview.6**（含灶·开） |
| 模组标识 | `unlimitedvoid` |

构建依赖固定为 Forge 47.4.10，开发迭代曾在 47.4.20 客户端运行；这不代表所有满足版本范围的整合包都已验收。

## 下载与安装

1. 打开 [v1.0.0 发布页](https://github.com/Zeek114514/jujutsu-domains-forge/releases/tag/v1.0.0)。
2. 下载 `unlimited-void-1.20.1-1.0.0.jar`，放入当前游戏实例的 `mods` 文件夹。
3. 若升级旧版本，移走旧的同名模组 JAR，避免重复加载。
4. 使用对应 Forge 实例重启游戏。
5. 多人游戏中，服务端及每位客户端都安装相同版本。

源码 ZIP 用于开发，不要把源码包直接放进 `mods`。不需要为了普通安装重新处理音频。

## 灶·开预览版

使用当前源码构建，或在 [Actions](https://github.com/Zeek114514/jujutsu-domains-forge/actions/workflows/build.yml) 成功运行中下载 `jujutsu-domains-forge` 构建产物，取得 `unlimited-void-1.20.1-1.1.0-preview.6.jar`。替换旧版同名模组后重启；客户端和服务端需要同版。H 施放，O 重置独立冷却，详见 [灶·开](Fuga)。

## 正式版可选校验

正式 JAR 的 SHA256：

```text
3857968fceaf911c6c16fdbec7017f4cbd4bc0b0ff1988d89f2d2990064c0a08
```

Windows PowerShell：

```powershell
Get-FileHash .\unlimited-void-1.20.1-1.0.0.jar -Algorithm SHA256
```

发布页另附 SHA256 清单和可构建源码 ZIP。

## 第一次体验

进入一个有足够空间的测试世界，按 J 选择领域，按 U 展开。御厨子约高 11 格，建议先在开阔场地观察升起过程。按 U 主动解除，按 K 可重置熔断。

首次运行会生成 `config/unlimitedvoid-common.toml`。地形破坏默认关闭；主动开启后会真实、永久地修改世界，详见 [指令与配置](Commands-and-Configuration)。

如果按键没有反应，先检查按键冲突、版本、多人双方安装情况和日志，见 [常见问题](Troubleshooting-and-Validation)。
