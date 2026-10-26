# 开发与构建

## 构建环境

- 64 位 **JDK 17**。
- Forge 开发依赖 **1.20.1-47.4.10**。
- ForgeGradle **6.0.54**。
- 仓库自带 Gradle Wrapper；首次构建需联网下载依赖。

```bash
git clone https://github.com/Zeek114514/jujutsu-domains-forge.git
cd jujutsu-domains-forge
```

Windows PowerShell：

```powershell
.\gradlew.bat --no-daemon build
```

Linux / macOS：

```sh
./gradlew --no-daemon build
```

输出为 `build/libs/unlimited-void-1.20.1-1.1.0-preview.6.jar`。开发客户端可运行 `./gradlew runClient`；普通构建不会自动启动游戏。

## 代码地图

Java 源码位于 `src/main/java/dev/unlimitedvoid`。

| 类 / 目录 | 职责 |
| --- | --- |
| `UnlimitedVoid`、`DomainKind`、`DomainTimeline` | 模组入口、领域类型与时间线 |
| `DomainConfig` | 常用配置及取值范围 |
| `server/DomainService`、`ClosedBarrier` | 服务端领域状态与封闭结界 |
| `server/DomainCommands` | 管理员指令 |
| `server/ShrinePlacement`、`ShrineRules` | 御厨子落地与判定 |
| `entity/ShrineEntity`、`ShrineGeometry` | 临时神龛实体和几何 |
| `network/DomainNetwork` | 客户端请求与服务端状态同步 |
| `client` | 结界、天空、镜面、神龛渲染与音频 |
| `mixin` | 碰撞与原场景渲染相关接入 |
| `FugaTimeline`、`server/FugaService` | 火矢时序、冷却与已加载路径命中判定 |
| `client/FugaClient`、`FugaRenderer`、`ClientFugaAudio` | HUD、聚火/爆燃渲染、台词及两类空间音效 |

服务端负责玩法判定，客户端表现不能替代服务端结果。渲染修改也不意味着需要生成新的领域维度。

## 自动检查

`build` 的检查链包含 `validateFuga` 与 `validateGround`，执行 49 项灶·开时序/范围检查和 15 项无窗口寻地几何检查。它使用构造的碰撞盒，没有创建 Minecraft 客户端、服务器或实际世界。

GitHub Actions 使用 Java 17 构建，并提供 JAR 构建产物。CI 通过代表编译、打包及相应检查成功，不等于光影、多人或视觉验收通过。

## 资源与贡献

运行音频已在仓库中，普通构建不需要再次加工。可选音频处理脚本在 `tools`，使用 Python 3 与 FFmpeg；相关权利范围见 [作者与素材](Credits-and-Licenses)。

提交改动时保留来源与许可，不提交运行目录、存档、日志和本机配置。请把编译、无窗口检查和实机测试分别说明。

[浏览源码](https://github.com/Zeek114514/jujutsu-domains-forge/tree/main/src/main/java/dev/unlimitedvoid) · [贡献说明](https://github.com/Zeek114514/jujutsu-domains-forge/blob/main/CONTRIBUTING.md)
