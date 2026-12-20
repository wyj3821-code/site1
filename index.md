# Stage 16｜模块 1：此刻首页开源选型与技术审计报告

| 项目 | 值 |
|---|---|
| 审计日期 | 2026-12-20 |
| 审计对象 | 「此刻」Android App 首页模块的开源候选：Android Architecture Samples、ComposeCookBook、CaveUI |
| 审计性质 | 只读审计：仅调研、克隆、源码分析、隔离构建验证与报告整理 |
| 对 Stage 15 工程的影响 | **无**。未修改 `cike-android-stage15-source.zip` 及其解压工程，未开始 Stage 16 正式开发，未把任何候选代码合入「此刻」工程 |
| 审计工作目录 | `/home/user/Doubao/chats/38461112316265986/stage16-audit/`（候选源码在 `repos/`，构建日志在同级 `*-build.log`） |
| 构建验证环境 | 2 vCPU / 4 GB RAM Linux；Temurin JDK 17.0.21.1；Android SDK Platform 35 + Build-Tools 35.0.0；Gradle 8.11.1（本机缓存分发版）；未使用 Android Studio GUI |

> 说明：本报告的"构建通过"指在命令行使用 Gradle + JDK17 + Android SDK 35 实测 `assembleDebug` 成功，不等同于在 Android Studio 图形界面逐项点击验证；Android Studio 兼容性依据官方工程配置与 Gradle/AGP 版本要求判断。所有构建均在候选项目的克隆副本中进行，Stage 15 原工程保持只读。

---

## 结论速览

| 等级 | 项目 | 一句话结论 |
|---|---|---|
| **采用（仅架构参考）** | **Android Architecture Samples** | Google 官方 Apache-2.0 工程，架构模式清晰（ViewModel + StateFlow + Repository + 密封类 UiState + 单元测试），本机实测可构建；但它只是一个 TODO 示例，**没有首页需要的任何 UI 组件**，只能复用分层/状态/测试模式，业务与界面全部自写 |
| **备用（组件灵感库，按需改写）** | **ComposeCookBook** | MIT、社区活跃（2026-11-22 仍有提交、2.0.0 已发布）、组件展示最丰富（图表/标签/卡片/动画等），但 31 个模块、Gradle 需 6 GB 堆、素材授权大量不明、中英文硬编码与 Material 2/3 混用；只能挑选单个组件**重写式借鉴**，不能整体引入 |
| **淘汰（不作代码来源）** | **CaveUI** | 2026-06-28 创建、6 次提交、1 star、单人维护；`library` 实际只有 `CaveButton` + 主题 6 个 Kotlin 文件，网页端 800+ 条 Compose 片段是未经编译验证的字符串（含未定义符号、无 import、大量不成函数片段），预览是 React/SVG 仿画；只能当视觉灵感，**不得直接复制代码** |

**核心判断**：三个候选都**不能直接交付"此刻首页"**。首页 14 项功能（人生时间轴、今日任务/目标、专注概览、记账摘要、使用统计、人生记录、人生节点、每日回顾、成长统计、鲸鱼娘 AI 入口、卡片显隐排序、全局背景主题、深色模式、流畅动画）需要以 Kotlin + Jetpack Compose + Material 3 自行设计实现；本次选型的价值在于：**架构采用 Architecture Samples 的模式；个别图表/标签/FAB 动效可从 ComposeCookBook 受控借鉴并重写；CaveUI 淘汰。**

---

## 一、审计方法与原始数据

### 1.1 候选仓库快照（克隆时 HEAD，2026-12-20）

| 项目 | 仓库 | 默认分支 HEAD | 最新提交日期 | Stars / Forks（GitHub 页面） | 许可 | 提交数 |
|---|---|---|---|---|---|---|
| Android Architecture Samples | `github.com/android/architecture-samples` | `ee66e1526b84c026615df032c705842b7d2a521f` | 2025-07-17 | 45.9k / 11.8k | Apache-2.0 | 830 |
| ComposeCookBook | `github.com/Gurupreet/ComposeCookBook` | `fcef418281dedae859180cdaf57ad012db2365ba` | 2026-11-22 | 6.9k / 851 | MIT | 450 |
| CaveUI | `github.com/Jumnert/CaveUI` | `2e724254e9446acc086720d7d74af6a17b67d7f7` | 2026-06-29 | 1 / 1 | MIT | 6 |

### 1.2 本机实测构建结果

| 项目 | 命令（均在克隆目录内，使用本机 JDK17/SDK35） | 结果 | 产物 | 耗时 |
|---|---|---|---|---|
| CaveUI | `gradle :sample:assembleDebug`（Gradle 8.11.1） | **BUILD SUCCESSFUL** | `sample/build/outputs/apk/debug/sample-debug.apk`，16,333,372 字节，SHA-256 `cd2b076d…5ed39`，包名 `io.caveui.sample`，versionName 0.1.0，targetSdk 35 | 2m50s |
| Android Architecture Samples | `gradle :app:assembleDebug`（Gradle 8.11.1） | **BUILD SUCCESSFUL** | `app/build/outputs/apk/debug/app-debug.apk`，24,681,556 字节，SHA-256 `55b644a5…1aec5`，包名 `com.example.android.architecture.blueprints.main`，versionName 1.0，targetSdk 35 | 10m40s |
| ComposeCookBook | `gradle :app:assembleDebug -Dorg.gradle.jvmargs="-Xmx1900m …"`（本机只有 4 GB 内存，必须覆盖其 `gradle.properties` 的 `-Xmx6g`；使用本机缓存的 Gradle 8.11.1 分发版） | **BUILD SUCCESSFUL**（29m32s，590 个 task） | `app/build/outputs/apk/debug/app-debug.apk`，44,301,607 字节，SHA-256 `c0a9dea7…2fb607`，包名 `com.guru.composecookbook`，versionName 2.0.0，targetSdk 35 | 29m32s |

> 构建日志：`stage16-audit/caveui-build.log`、`stage16-audit/arch-build.log`、`stage16-audit/cookbook-build.log`。

### 1.3 限制

- 本机无 Android Studio GUI、无模拟器/真机，因此只验证了"Gradle 命令行可构建"，未做候选 App 的安装运行、真机性能与交互验收。
- GitHub REST API 在审计时触发匿名限流，仓库 Stars/Forks/提交数取自 GitHub 仓库页面公开显示值；提交日期、文件内容、许可证文本、依赖版本、构建结果均来自本地克隆与实测。
- 中国大陆网络结论基于本审计机（北京云主机、可直连）实测 + 各仓库依赖坐标与镜像可用性分析；未模拟家庭宽带/运营商 DNS 污染场景，报告中区分"实测可达"与"需镜像兜底"。

---

## A. 每个候选项目的详细审查报告

## A1. Android Architecture Samples

### A1.1 仓库真实性、维护状态和最新提交情况

- **真实性**：完全真实且权威。归属 GitHub 官方 `android` 组织（Google Android 团队），README 自述是展示不同架构方式的 TODO 示例集，`CODEOWNERS`、`CONTRIBUTING.md`、`renovate.json`、`.github/workflows/build_test.yaml` 齐全。
- **维护状态**：归属官方、未归档、仍接受 PR（页面显示 155 个 open issues、77 个 open PR）。但从提交历史看，2024 年后频率明显降低：本地深度克隆统计 2024 年 17 次、2025 年 5 次提交，最新提交为 2025-07-17 `Add CODEOWNERS`；此后约 17 个月无新提交（截至 2026-12-20）。它已从"高频维护的活跃工程"转为"低频维护的稳定参考样例"。
- **最新提交**：`ee66e1526b84c026615df032c705842b7d2a521f`（2025-07-17，Yacine Rezgui，`Add CODEOWNERS`）。
- **代码规模**：`app/src/main` 33 个 `.kt`、debug 1 个、单元测试 6 个、androidTest 7 个，另有 `shared-test` 模块 7 个 `.kt`；单模块 `:app` + `:shared-test`，约 2,263 行主源码（含测试工具类）。

### A1.2 LICENSE、NOTICE、第三方依赖和图片字体素材授权

- **代码许可**：根目录 `LICENSE` 为 **Apache License 2.0**；主要源文件头部均带 Google 的 Apache-2.0 版权头（唯一例外 `TodoTheme.kt` 无文件头，但受根 LICENSE 覆盖）。
- **NOTICE**：README 的 License 段落写明 "See the NOTICE file distributed with this work…"，但**仓库中实际没有 `NOTICE` 文件**（本地全仓查找无同名文件）。这不影响 Apache-2.0 授权本身，但复用方需要在分发包中保留 Apache-2.0 许可证文本、版权声明，并在修改文件时标注变更；若上游将来补充 NOTICE，再随附。
- **图片/图标素材**：
  - 矢量图标（`ic_add.xml`、`ic_statistics*.xml` 等）为 Material Design 图标风格，跟随 Apache-2.0。
  - 位图：`logo_no_fill.png`、`trash_icon.png`、各密度 `ic_launcher*.png`、`screenshots/screenshots.png`，仓库内无单独来源说明，属于示例工程自有/Google 素材，**不要复用**，首页图标应使用自有资源或 Material Symbols 官方库。
- **字体**：`res/font/opensans_regular.ttf`、`opensans_semibold.ttf`（Open Sans，Google 字体，通常为 Apache-2.0 / OFL 双许可，但仓库内**未附字体许可证文本**）。若复用代码，建议直接改用系统默认字体或自带合规字体，不复制这两个 TTF。
- **第三方依赖许可**：全部为 Apache-2.0/BSD 类主流库：AndroidX（Apache-2.0）、Kotlin/kotlinx（Apache-2.0）、Hilt/Dagger（Apache-2.0）、Room（Apache-2.0）、Timber（Apache-2.0）、Truth/JUnit（Apache-2.0/EPL 1.0，测试期）。未发现 GPL/AGPL 或需要商业授权的依赖。
- **来源合规检查**：仓库里没有 BEI 文件、字体内嵌或音乐等素材，素材风险低；真正要遵守的是 Apache-2.0 的"保留声明 + 标注修改"。

### A1.3 Kotlin、Jetpack Compose、Gradle 版本及兼容性

| 项 | 版本 |
|---|---|
| Gradle Wrapper | 8.11.1（`distributionUrl=https://services.gradle.org/distributions/gradle-8.11.1-bin.zip`） |
| Android Gradle Plugin | 8.7.3 |
| Kotlin / Compose 编译器插件 | 2.1.10 / `org.jetbrains.kotlin.plugin.compose` 2.1.10 |
| KSP | 2.1.10-1.0.30 |
| Compose BOM | 2024.12.01（Compose UI/Foundation/Material3 统一由 BOM 管理） |
| compileSdk / targetSdk / minSdk | 35 / 35 / 21 |
| JDK / jvmTarget | 17 / 17 |
| 主要运行依赖 | Hilt 2.53.1、Room 2.6.1、Navigation Compose 2.8.5、Lifecycle 2.8.7、Activity Compose 1.9.3、WorkManager 2.10.0、DataStore 1.1.1、Coil 2.7.0、kotlinx-datetime 0.6.2、Timber 5.0.1、Accompanist 0.36.0 |
| 与 Stage 15 工具链对比 | Stage 15 为 AGP 8.7.3 / Kotlin 2.0.21 / Gradle 8.9 / compileSdk 35 / minSdk 29。候选的 AGP 一致，但 **Kotlin 需从 2.0.21 升到 2.1.10 并启用 `kotlin.plugin.compose`**；Gradle 8.11.1 与 AGP 8.7.3 兼容；KSP/Hilt 版本需随之升级 |

- 兼容性结论：工程本身是单一 `:app`，升级路径明确；但引入 Hilt（kapt/KSP 注解处理）会显著增加 Stage 15 现有简单 WebView 壳工程的构建复杂度，Stage 16 若使用 Compose 应评估是否真的需要 Hilt，或先用无 DI 的 `ViewModelProvider.Factory`/手动注入降低风险。

### A1.4 是否能够在 Android Studio 正常构建

- **实测**：本机命令行 `:app:assembleDebug` 成功（43 个 task，10m40s，产物 24.68 MB）。README 要求 Android Studio（当前版本直接打开根目录即可，JDK 17）。
- **构建注意点**：
  - 首次构建会下载 Gradle 8.11.1、AGP 8.7.3、Kotlin 2.1.10、Hilt/Room/KSP 及 AndroidX 依赖，本机冷启动耗时较长（本机约 10 分钟，含依赖下载与 KSP/Hilt 编译）；
  - 单元测试 6 个文件、androidTest 7 个文件、`shared-test` 共享测试；`testDebugUnitTest` 可纯 JVM 运行，androidTest 需模拟器/真机。
  - 警告：`accompanist-swiperefresh` 已被官方标记废弃（有迁移提示），`TopAppBars.kt` 中 `Icons.Filled.ArrowBack` 已废弃，属"可编译但非最新 API"的维护提示，不影响本次只读审计。
- **结论**：可以在 Android Studio（Ladybug 及以上，JDK 17）打开并构建；未发现需要私有 keystore、API Key 或网络服务的阻塞项。

### A1.5 中国大陆网络环境下源码和依赖获取是否存在障碍

- **源码克隆**：`git clone https://github.com/android/architecture-samples.git` 在审计机实测可用；仓库仅 7.3 MB（浅克隆 120 提交），体积小。
- **依赖来源**：`settings.gradle.kts` 只用 `google()`、`mavenCentral()`、`gradlePluginPortal()`，**不使用 JitPack**，是三个候选里最干净的。
- **Gradle 分发**：wrapper 指向 `services.gradle.org`（实测 307 重定向可达），国内可替换为腾讯云镜像 `https://mirrors.cloud.tencent.com/gradle/gradle-8.11.1-bin.zip`（实测 200，耗时 0.08s 级）。
- **Maven 仓库**：审计机直连 `dl.google.com`、`repo.maven.apache.org` 均 200，但中国大陆家庭宽带对 Google Maven 时常不稳定；建议在 `settings.gradle.kts` 或 `init.gradle` 配置阿里云/腾讯云镜像（`maven.aliyun.com/repository/google`、`/public`、`/gradle-plugin` 实测 200），保留官方地址作兜底。
- **结论**：障碍低；只需常规镜像配置 + 提前下载 Gradle 分发。

### A1.6 组件是否可以独立提取，是否存在不必要的外部依赖

- **可提取的"模式/代码"**（均带 Apache-2.0 头，复制后保留声明并改包名即可）：
  - `util/Async.kt`（28 行）：`Loading / Error / Success` 密封类，适合改写为首页的 `SectionState`；
  - `data/TaskRepository.kt`（51 行）+ `data/DefaultTaskRepository.kt`（187 行）+ `di/DataModules.kt`（69 行）+ `di/CoroutinesModule.kt`（60 行）：接口 + 实现 + 调度器注入 + 单例作用域；
  - `tasks/TasksViewModel.kt`（195 行）：`UiState data class` + `combine(...).stateIn(viewModelScope, WhileUiSubscribed, initial)` + `SavedStateHandle` + `catch` 转错误消息；
  - `statistics/StatisticsViewModel.kt`（88 行）+ `statistics/StatisticsUtils.kt`（38 行）：纯函数统计 + Flow 映射（**注意其 Error 分支目前把错误吞成空状态，不能照搬**）；
  - `util/CoroutinesUtils.kt`（32 行）：`WhileUiSubscribed`；
  - 测试：`StatisticsUtilsTest.kt`、`StatisticsViewModelTest.kt`、`DefaultTaskRepositoryTest.kt` 等 6 个 JVM 单测 + 7 个 instrumented 测试，提供了"ViewModel/UiState/Repository 怎么测"的模板。
- **强耦合/不建议整体搬的部分**：`TodoActivity`、`TodoNavGraph`、`TodoDrawer`、`TasksScreen`、`StatisticsScreen`、`AddEditTaskScreen` 等全部是 TODO 业务界面，且依赖 Hilt、Room、Navigation、Accompanist SwipeRefresh；`TodoApplication` 强绑定 Hilt。要提取必须接受一整套 Hilt + Room + Navigation 依赖，或手工改写为纯 ViewModel。
- **不必要的依赖**：作为"首页模块"，它没有带任何 UI 组件库；反过来，Hilt/Room/WorkManager/DataStore/Coil/Retrofit/kotlinx-datetime 这些依赖对首页并非全部必要（WorkManager、DataStore、Coil 在该工程内基本是示例/准备性质）。**原因**：它是架构样例，不是组件库。
- **可独立提取性结论**：文件级可复制、依赖边界清楚，但**只适合作"架构骨架参考"；实际复制时建议只取 3–4 个模式文件并按当前工程风格重写，不引入 Hilt**。

### A1.7 简体中文适配能力

- 文本资源化做得好：`strings.xml` 有约 60 条字符串，源码中 `stringResource(...)` 使用 41 处，未发现 `Text("…")` 硬编码（0 处）。
- 但只有默认英文 `values/strings.xml`，**没有 `values-zh-rCN`**；`supportsRtl="true"` 已声明。
- 结论：结构上最容易本地化——新增 `values-zh-rCN/strings.xml` + 统一中文文案即可；但需要自己做，候选不提供中文。日期格式样例中无时区逻辑，需首页自行实现系统时区日期。

### A1.8 Android 10 及以上兼容性

- `minSdk=21`、`targetSdk=35`，覆盖 Android 10（API 29）及以上全部版本。
- 使用 Compose Material3、`WindowInsets`、`enableEdgeToEdge` 等现代 API；targetSdk 35 在 Android 15 强制 edge-to-edge，样例已有基本处理。
- 未实际在 Android 10 设备运行；仅版本门槛满足。

### A1.9 明显安全、性能和维护风险

| 维度 | 观察 | 风险等级 | 说明 |
|---|---|---|---|
| 安全 | `AndroidManifest.xml` 无 `INTERNET` 权限、`allowBackup="false"`、只有 launcher Activity 导出；无明文密钥；release 开启 `isMinifyEnabled=true` + `isShrinkResources=true` | 低 | 适合作为安全基线参考 |
| 隐私 | Room 本地库 `Tasks.db`，网络源是内存中的假数据（`TaskNetworkDataSource` 延迟 2 秒返回内置两条任务），不联网 | 低 | 但这也说明**其"离线仓库"只是演示，不是真实网络同步实现** |
| 性能 | 单模块简单界面，无复杂图形；构建期 Hilt/KSP 较慢，运行期未见压力点；未在真机/低端机测 | — | 不能外推到首页复杂滚动场景 |
| 维护 | 最近提交 2025-07-17，2025 年后仅 5 次提交；有废弃 API（Accompanist SwipeRefresh、ArrowBack）；`StatisticsViewModel` 的 Error 分支有 `// TODO: Show error message?` 直接把错误当空数据，**违背"错误不能伪装成空数据"的首页约束** | 中 | 参考其模式时需自行修正错误建模 |
| 测试 | 单测 + androidTest + shared-test 较完整，是三个候选中测试文化最好的 | 低（正面） | 单测需 JVM，androidTest 需设备 |

### A1.10 对首页 14 项功能的支撑度

| 首页功能 | 该仓库能否直接支撑 |
|---|---|
| 1–10 业务卡片内容（时间轴、任务、专注、记账、使用统计、记录、节点、回顾、成长、AI 入口） | **否**。全部为 TODO 示例界面，业务模型无关 |
| 11 卡片显示/隐藏/排序 | 否（可借鉴 `SavedStateHandle` 保存筛选状态，但无排序/拖拽组件） |
| 12 全 App 背景/主题 | 否（`TodoTheme.kt` 仅 `lightColorScheme`，无深色模式、无背景） |
| 13 深色模式 | 否，需重写 |
| 14 流畅动画 | 否，仅有基础 Material3 动画/手风琴等少量示例 |

**A1 结论**：仓库真实、许可干净、构建通过、模式值得学；但它是"架构教科书"，不是"首页组件库"。**采用 = 采用其架构模式，不采用其 UI 与业务代码。**

---

## A2. ComposeCookBook

### A2.1 仓库真实性、维护状态和最新提交情况

- **真实性**：真实的老牌社区项目（作者 Gurupreet Singh，2020 年起的 Jetpack Compose 示例集）；GitHub 6.9k stars、851 forks、113 watching；有 `LICENSE`、`CONTRIBUTING.md`、`CODE_OF_CONDUCT.md`、`SECURITY.md`、CI 工作流（`android.yml`、`codeql.yml`、`dependency-review.yml`、`wrapper-validation.yml` 等）、Dependabot/Renovate 更新依赖。
- **维护状态**：**三个候选中近期最活跃**。最新提交 2026-11-22（`Merge pull request #251 … community-standards`），2026-09-15 发布 `2.0.0` tag 并做了依赖大升级（AGP 8.7.3、Kotlin 2.1.20、Compose BOM 2024.12.01），2026 年 9–11 月仍有 edge-to-edge 功能 PR、社区健康文件、依赖自动升级合并；页面显示 15 open issues、23 open PRs。
- **规模**：`settings.gradle.kts` 包含 **31 个 Gradle 模块**（app、theme、data、7 个 components、6 个 templates、2 个 animations、13 个 demos 子模块——11 个演示 App，其中 cryptoapp、moviesapp 各带 `:app` 与 `:data`），357 个 `.kt` 文件，94 MB 浅克隆体积（含大量图片/字体/Lottie 素材）。

### A2.2 LICENSE、NOTICE、第三方依赖和图片字体素材授权

- **代码许可**：根 `LICENSE` 为 **MIT**（Copyright (c) 2020 Gurupreet Singh）。MIT 允许商用、修改、分发，但要求保留版权声明与许可声明。
- **例外/混合许可**：
  - `components/fab/.../AnimatingFabContent.kt` 与 `components/verticalgrid/.../StaggeredVerticalGrid.kt` 等文件头部是 **Apache License 2.0**（源自 Google 官方 Compose 示例）。这些文件不能只按根目录 MIT 处理，必须保留 Apache-2.0 声明；
  - `components/colorpicker/.../ColorPicker.kt` 注释写 "Inspired from https://github.com/msasikanth/compose_colorpicker"，但无 licence header、仓库也无 NOTICE；上游为第三方仓库，复用前须单独核实其许可证并署名。
- **NOTICE**：**无 NOTICE 文件**，也无第三方素材清单。
- **素材授权风险（重点）**：
  - `data/src/main/res/drawable-nodpi/` 下 48 张图片（歌手/名人照片如 adele、billie、eminem、taylor、weeknd 等，食物照片 food1–16、p1–p11 等）**没有来源、作者、许可证或授权说明**——名人肖像与摄影作品版权双重风险，**禁止复制进「此刻」**；
  - `animations/lottie/src/main/assets/` 6 个 Lottie JSON（`cryptoload.json`、`food.json`、`loader.json`、`profile.json`、`success.json`、`working.json`，合计约 1.58 MB）无出处/无 LottieFiles 授权记录，风险高；
  - `app/src/main/assets/t1.mp4`、`t2.mp4`、`t3.mp4` 来源不明；
  - `demos/meditation/src/main/res/font/` 6 个 TTF 为 Source Sans Pro（通常 OFL 1.1），但仓库未附 OFL 文本，需自行补齐或改用系统字体；
  - `theme/src/main/res/drawable/` 含 Twitter/Instagram/YouTube/LinkedIn/Visa/Bitcoin 等品牌图标（Font Awesome Brands 来源可能性大），涉及商标使用规范，不宜直接用于商业 App；
  - `demos/moviesapp` 使用 TMDB API（需申请 Key 并遵守 TMDB 条款）；README 截图含 Giphy 外链图片（未入库）。
- **第三方依赖许可**：主体为 Apache-2.0/MIT/BSD 类（AndroidX、Compose、Kotlin、Coil、Lottie、Retrofit、OkHttp、Robolectric、Roborazzi、JUnit 等）；**JitPack 依赖 `FontAwesomeCompose`（com.github.Gurupreet）与 `flinger`（com.github.iamjosephmj）**需额外核对上游许可与供应链；`play-services-ads`、`play-services-maps`、`media3` 属 Google Play 服务/媒体库，许可为 Android SDK 条款一类，且在大陆无 GMS 设备上不可用。
- **结论**：**代码（MIT/Apache 文件）可用，素材几乎全部高风险不可用**；如借鉴组件，必须"只带逻辑、不带资源"重写。

### A2.3 Kotlin、Jetpack Compose、Gradle 版本及兼容性

| 项 | 版本 |
|---|---|
| Gradle Wrapper | 8.9（`services.gradle.org`） |
| Android Gradle Plugin | 8.7.3 |
| Kotlin / Compose 编译器插件 | 2.1.20 / `org.jetbrains.kotlin.plugin.compose` 2.1.20 |
| KSP | 2.1.20-1.0.31 |
| Compose BOM | 2024.12.01 |
| compileSdk / targetSdk / minSdk | 35 / 35 / **25** |
| JDK / jvmTarget | 17 编译工程；app 模块 `compileOptions`/`kotlinOptions` 仍写 1.8（可编译，但与其余模块风格不统一） |
| 主要依赖 | Room 2.7.1、Navigation Compose 2.8.9、Lifecycle 2.8.7、Coil 3.1.0、Media3 1.5.1、Lottie 6.3.0、Retrofit 2.11.0、Gson 2.14.0、Flinger 1.0.5（JitPack）、FontAwesomeCompose 1.1.0（JitPack）、Play Services Ads 22.5.0 / Maps 18.2.0、Robolectric 4.14.1、Roborazzi 1.46.1、JUnit 5.10.1 |
| Gradle 配置 | `gradle.properties` 强制 `org.gradle.jvmargs=-Xmx6g -XX:MaxMetaspaceSize=1g`（注释说明 4g 在 16 GB CI 机器上仍 OOM）、`org.gradle.parallel=true`、`kotlin.daemon.jvmargs=-Xmx2g`、`org.gradle.workers.max=2` |

- 与 Stage 15 对比：AGP 8.7.3 相同；Kotlin 需升级到 2.1.20 并启用 Compose 插件；Gradle 8.9 与 Stage 15 一致（可直接沿用腾讯镜像）；compileSdk 35 一致；**minSdk 25 满足 Android 10+**。
- 兼容性风险：工程面向 "Android Studio Ladybug or newer + JDK17"；31 个模块 + buildSrc 约定插件，导懒加载配置时间与内存占用高；若只取某个 components 模块，仍会继承 `common-compose-module-configs-script-plugin`（在 buildSrc）及其依赖的 BOM/theme 依赖链。

### A2.4 是否能够在 Android Studio 正常构建

- **官方 CI**：`.github/workflows/android.yml` 明确在 ubuntu-latest + JDK17 上运行 `./gradlew assembleDebug testDebugUnitTest verifyRoborazziDebug --stacktrace` 并上传 debug APK，另有独立 lint job；说明官方渠道构建是受维护的。
- **本机实测**：在 2 vCPU / 4 GB 内存审计机上，使用本机缓存 Gradle 8.11.1（官方 wrapper 为 8.9，AGP 8.7.3 兼容）并命令行覆盖 `org.gradle.jvmargs` 为 `-Xmx1900m -XX:MaxMetaspaceSize=768m`、`kotlin.daemon.jvmargs=-Xmx1024m`，执行 `:app:assembleDebug`，结果 **BUILD SUCCESSFUL in 29m 32s**（590 个 actionable task：463 executed、127 from cache），产物 `app/build/outputs/apk/debug/app-debug.apk` 44,301,607 字节、SHA-256 `c0a9dea707efdec93512cfe1850179cfc446ccda99152ac37278f9dea28fb607`、包名 `com.guru.composecookbook`、versionName `2.0.0`。构建过程中因 4 GB 内存不足需手动结束后台空闲 Kotlin 守护进程释放内存才完成，**印证其 6 GB 堆配置并非虚设**；在 8 GB 以下开发机/CI 上构建存在 OOM 风险。未执行 `testDebugUnitTest`/`verifyRoborazziDebug`/lint。
- **README 提示**：moviesapp 需要 `tmdbApiKey`（`local.properties` 或环境变量 `TMDB_API_KEY`），不填也能编译、只是电影列表为空；说明工程无强制外部密钥阻塞。
- **注意**：`app/build.gradle.kts` 中 `lint { abortOnError = false }`，且 release 未开启混淆/资源压缩；debug 可过不代表 release 规范达标。

### A2.5 中国大陆网络环境下源码和依赖获取是否存在障碍

- **源码克隆**：GitHub 仓库可达；浅克隆（`--depth 120`）94 MB，完整历史更大；克隆耗时与磁盘占用高于另两个候选。
- **Gradle 分发**：wrapper 指向 `services.gradle.org` 的 8.9；国内建议改腾讯云镜像（实测 `mirrors.cloud.tencent.com/gradle/gradle-8.9-bin.zip` 200，0.08s 级）。
- **Maven 依赖**：`mavenCentral()` + `google()` + **`jitpack.io`**。
  - `google()`：需访问 `dl.google.com/dl/android/maven2`；大陆部分网络不稳，建议阿里云 `maven.aliyun.com/repository/google` 镜像；
  - `mavenCentral()`：可用阿里云 `/public` 或腾讯云镜像；
  - **JitPack**：`FontAwesomeCompose`、`flinger` 两个依赖必须从 `jitpack.io` 实时按需构建/下载，大陆访问常慢或失败，且 JitPack 是第三方构建缓存服务，**不能简单用 google/mavenCentral 镜像替代**；彻底做法是去掉这两个依赖（theme 模块里 FontAwesome/lottie/flinger 多为演示用，首页不需要）或把对应源码/产物内置到项目仓库。
- **buildSrc/约定插件**：依赖从 `gradle/libs.versions.toml` 解析，仍走上述仓库；首次 Gradle 配置需解析 31 个模块，网络慢时更容易超时。
- **结论**：**中等障碍**。需要同时配置 Gradle 分发镜像 + Google/Maven 镜像 + 处理 JitPack（建议剔除依赖），比 Architecture Samples 复杂。

### A2.6 组件是否可以独立提取，是否存在不必要的外部依赖

- **模块级可提取性**：`components/charts`、`components/tags`、`components/carousel`、`components/verticalgrid`、`components/fab`、`components/colorpicker`、`components/comingsoon` 都是独立 Android Library 模块，表面可单独复制；但：
  - `components/charts` 依赖 `:theme` 和 `core.android.ui`（拉入 `google-material`（Material 2）、`palette-ktx`、`paging`、`lifecycle` 全家桶），且代码 `import com.guru.composecookbook.theme.*` 的 `green200/purple/tiktokBlue/tiktokRed/blue700/orange200/gradientBluePurple/instagramGradient` 等硬编码颜色；
  - `components/carousel` 依赖 `:theme` **与 `:data`**（`DemoDataProvider.itemList` 演示数据），且 `CarouselDot.kt` 仍用 `androidx.compose.material.Icon/Text`（Material 2）；
  - `components/tags` 依赖 `:theme` 的 `typography`，仍用 `androidx.compose.material.Text`；
  - `theme` 模块的 `build.gradle.kts` 依赖 `compose.thirdparty`（包含 Lottie、Flogger/Flinger、FontAwesomeCompose）与 `core.android.ui`（Material 2、Palette、Paging），**不是干净的纯主题模块**；复制它会把 JitPack 依赖一并带进来。
  - `components/verticalgrid` 的 `StaggeredVerticalGrid`（73 行，Apache-2.0，源自 Google 示例）已被官方 `LazyVerticalStaggeredGrid` 取代，无需提取。
  - `components/fab` 的 `AnimatingFabContent.kt`（142 行，Apache-2.0）可单独提取，但同样基于 Material 2/3 混合 API，且其动效简单，重写成本低于整理依赖。
- **不必要的依赖（对首页而言）**：Play Services Ads/Maps、Media3/ExoPlayer、Retrofit/OkHttp/Gson（仅 demo 用）、Coil（首页可用本地图片，暂不需要）、Lottie、FontAwesomeCompose、Flinger、Paging、Room（首页不应新建业务数据库）、Roborazzi/Robolectric（测试期可不要）。app 模块的 `implementation(libs.bundles.google.android)` 把 Ads/Maps 直接打进了主 App 依赖，属于明显不必要的重量级/不可在国内 GMS 环境使用的依赖。
- **哪些部分真正可复用（均需重写/去依赖）**：
  - 图表绘制思路：`components/charts/.../Charts.kt` 306 行，`LineChart` / `BarCharts` / `PieCharts` 三个 Canvas 组件的骨架（数据映射、动画曲线）；
  - 标签：`components/tags/.../InterestTag.kt` 72 行（颜色接口 + 点击 + 圆角背景）；
  - 列表/卡片 UI 风格参考：`app/src/main/java/com/guru/composecookbook/ui/home/lists/`（VerticalListItem 55 行、VerticalListItemSmall 77 行、HorizontalListItem 66 行、GridListItem 69 行）与 `.../advancelists/Shimmer.kt` 177 行；
  - 主题结构参考：`theme/.../Color.kt`（34 行）、`Theme.kt`（145 行）、`Type.kt`（62 行）、`Shape.kt`（12 行）、`modifiers/ModifierExtentions.kt`（140 行）。
- **结论**：**没有可"零改写直接用"的独立组件**；每个候选组件都需要去掉 `:theme`/`:data` 依赖、替换 M2 API、替换硬编码颜色和字符串。

### A2.7 简体中文适配能力

- `values-zh*` 目录：**0 个**；只有默认英文 `strings.xml`（17 个模块有各自 strings.xml）与 `values-night`（深色资源，2 个模块）。
- 源码中 `Text("…")` 硬编码约 **150 处**，而 `stringResource(` 只有 **61 处**；组件包中大量字符串写死（如 `"Compose charts"`、`"Color picker with draggable"` 等）。
- 结论：**简体中文适配能力差**。若借鉴某组件，必须把所有可见文案改成 `stringResource` + `values/strings.xml` + `values-zh-rCN/strings.xml` 统一管理；不能直接把英文示例文字带进「此刻」。

### A2.8 Android 10 及以上兼容性

- `minSdk=25`、`compileSdk/targetSdk=35`，满足 Android 10+（API 29）门槛，且 minSdk 25 留出向下兼容余量。
- 2026-11 的 edge-to-edge PR 已适配 targetSdk 35 的 Android 15 行为；`app` 使用 `enableEdgeToEdge` 辅助（`EdgeToEdge.kt`）。
- 未在 Android 10 真机/模拟器验证；部分演示使用 Media3、Biometric、Play Services 等对设备有额外要求，但不属于首页组件。

### A2.9 明显安全、性能和维护风险

| 维度 | 观察 | 风险等级 | 说明 |
|---|---|---|---|
| 安全/隐私 | 主 app 引入 Play Services Ads / Maps；无敏感权限声明（看 app manifest）；依赖里含 JitPack 未固定哈希产物 | 中 | 不应用 ads/maps；JitPack 依赖供应链需警惕；示例中可能有明文 TMDB key 配置方式（local.properties，gitignore） |
| 合规 | lint `abortOnError = false`；release `isMinifyEnabled=false`；素材无授权信息 | **高（素材）**/中（构建） | 不能照搬其构建与素材策略 |
| 性能 | 31 模块、`-Xmx6g`、`workers.max=2`；首页借鉴的图表 Canvas 每帧重绘但逻辑简单；`PieCharts` 使用 `remember { Animatable(0f) }` 与 `LaunchedEffect(Unit)` 一次性动画，存在空数据/全等值边界问题（见 C 节） | 中 | 6 GB 内存要求对普通开发机（8 GB）不友好；本机 4 GB 构建耗时长/易抖动 |
| 维护 | 2026 年仍活跃，2.0.0 已发布，有 CI/CodeQL/Dependabot；但组件代码风格不统一（M2+M3 混用、demo 与组件同仓、buildSrc 约定插件隐式依赖） | 低–中 | 活跃度高，但代码质量参差，需逐文件 REVIEW |
| 依赖健康 | Kotlin 2.1.20、AGP 8.7.3、BOM 2024.12.01 属 2025 年主流组合，2026-12 视角看已不是最新（Compose BOM 已有更新版本），但可稳定编译；JitPack 依赖是主要维护隐患 | 中 | 后续升级需自行跟 Compose BOM/Kotlin |

### A2.10 对首页 14 项功能的支撑度

| 首页功能 | 支撑情况 |
|---|---|
| 1 人生时间轴 | 无现成时间轴组件；`VerticalListItem`/`GridListItem`/Shimmer 可作列表样式参考 |
| 2 今日任务与目标摘要 | 无任务摘要卡片；仅通用卡片/列表样式 |
| 3 专注概览 | 无专注/计时组件（`demos` 中 Timer 示例非专注业务） |
| 4 记账摘要 | 无记账卡片；`templates/paymentcard` 是银行卡输入 demo，不适用 |
| 5 手机使用统计 | 无 UsageStats 组件；图表可借鉴（`LineChart/BarCharts/PieCharts`） |
| 6 人生记录入口/最近记录 | 无；列表卡片可参考 |
| 7 人生节点 | 无；`tags/InterestTag` 可改成节点/分类标签 |
| 8 每日回顾 | 无 |
| 9 成长统计摘要 | **部分**：`components/charts` 的折线/柱状/饼图骨架可重写使用 |
| 10 鲸鱼娘 AI 入口 | 无；`components/fab/AnimatingFabContent` 可参考做入口浮动按钮动画 |
| 11 卡片显隐/排序 | 无 |
| 12 全 App 背景/主题 | 仅 `theme` 模块的配色/排版结构参考，且依赖臃肿、硬编码品牌色；深色主题有部分 `values-night`，但组件本身多用硬编码颜色 |
| 13 深色模式 | 部分 demo 支持，但组件层不保证（硬编码 Color 很多） |
| 14 流畅但不过度动画 | 有大量动画样例（Lottie/Canvas/Animation 模块），可作灵感，但需自写并控制性能 |

**A2 结论**：**活跃、可构建、MIT 友好，但它是"Compose UI 样例大杂烩"，不是首页解决方案**；只适合作为**备用组件灵感库**，对图表/标签/FAB 等小件做"看懂思路后重写"。

---

## A3. CaveUI

### A3.1 仓库真实性、维护状态和最新提交情况

- **真实性**：仓库真实存在（`github.com/Jumnert/CaveUI`），有 MIT LICENSE、README、CONTRIBUTING、部署工作流；但**规模与宣传严重不符**：
  - 2026-06-28 首次提交，至 2026-06-29 共 **6 次提交**，之后至今（2026-12-20）**约 6 个月无任何提交**；
  - GitHub 页面：**1 star、1 fork、0 watching**；仅 1 名作者 `jumnert`（`chountheachumnith@gmail.com`）贡献 6/6 提交；MIT LICENSE 写 "Copyright (c) 2026 caveui contributors"；
  - README 宣称 "679+ components across 21 categories / 32 blocks / community-driven / Built by the community"，但仓库内：
    - `library/` 实际只有 **6 个 Kotlin 文件**：`components/button/CaveButton.kt` + `theme/{Color,Shape,Spacing,Theme,Type}.kt`；
    - `sample/` 只有 `MainActivity.kt` 展示 `CaveButton` 的 3 种变体；
    - 作者自己的 `HANDOFF.md` 明确写："`library/` (Kotlin/Gradle lib, **only `CaveButton.kt` exists**)";
    - 所谓 679+（实际静态解析约 821 条）组件是 `web/src/lib/registry/*.tsx` 中的 **Kotlin 代码字符串**，配套预览是 **React + Tailwind/SVG 仿画**（文件注释自述 "Previews are SVG/Tailwind approximations; `code` is the real Compose source."），并不是真机 Compose 渲染；
    - `blocks` 实际 31 个（README 写 32）。
- **提交内容特征**：6 次提交时间集中在两天内，单次提交曾一次性新增 300 个文件 / 139,502 行（`0a17466 Add ANTISLOP.md + scope/anti-slop rules; consolidate design docs`）；仓库含 `.kiro/`、`.agents/skills/`（含 `image-to-code`、`design-taste-frontend`、`gpt-taste` 等 AI 技能文件）、`skills-lock.json`、`.github/hooks/impeccable.json`（对 edit 工具执行 Node 脚本的 hook）——**高度符合 AI 批量生成型仓库特征**。
- **维护状态**：**几乎无维护**（6 个月前一次爆发式提交后停止）；无 Android CI（仅 `deploy-web.yml` 部署 Next.js 文档站），无 issue/PR 记录。
- **最新提交**：`2e724254e9446acc086720d7d74af6a17b67d7f7`（2026-06-29，`feat(web): expand component categories + new on-device blocks`）。

### A3.2 LICENSE、NOTICE、第三方依赖和图片字体素材授权

- **代码许可**：根 `LICENSE` 为 MIT（"Copyright (c) 2026 caveui contributors"）。MIT 本身宽松，但该仓库代码来源混杂：
  - `library/` 的 `CaveButton.kt`、主题 token 文件为自写；
  - `web/src/components/ui/` 大量组件从 shadcn/ui、MagicUI、Watermelon UI、Skiper UI/Devouring Details、Aceternity 等派生（如 `line-nav.tsx` 注释 "inspired by Devouring Details and Skiper UI"；目录名 `watermelon-ui`；`components.json` 指向 shadcn schema 与 `ui.aceternity.com` registry），但源文件内**没有保留原项目的版权/许可头**；MIT 类项目要求保留版权声明，若要将 web 端组件用于再分发，存在署名合规瑕疵（Android 端不引入 web 代码则影响小，但说明仓库来源管理不规范）。
  - 62 条 `icons.tsx` 片段 + 759 条 `code:` 字符串片段为 AI/手工生成式示例，MIT 可覆盖，但没有任何编译测试。
- **NOTICE**：无。
- **素材**：
  - `web/public/brand/*.svg`：Android、Kotlin、Gradle、JetBrains、Firebase、Google Cloud 等品牌标志（商标使用需遵守品牌规范，不可随意再分发）；
  - `web/public/lanadel.png`（1 张人像 PNG，无授权说明，风险同 ComposeCookBook 名人图片）；
  - README 外链图片（capsule-render、readme-typing-svg、shields.io）为在线生成服务，不随仓库分发；
  - `sample/` 仅 `themes.xml`，无图片字体素材。
- **依赖**：
  - Android 侧极轻：仅 AndroidX core-ktx、lifecycle-runtime-ktx、activity-compose、Compose BOM 2024.12.01 + ui/ui-graphics/tooling-preview/material3/material-icons-extended；**无 JitPack、无 Play Services、无媒体/网络库**——这是它唯一明显优点；
  - web 侧（仅文档站）：Next.js 16.2.9 + React 19.2.4 + Tailwind 4 + shadcn 4.12 + radix-ui + motion + gsap + next-themes 等，且 `shadcn` CLI 被列为 dependencies（异常做法），依赖面大；Node 需满足 Next 16 要求（≥20.9），与 Android 构建无关，不建议构建其 web。
- **结论**：代码 MIT 可用；但**素材/来源合规度低**；Android 依赖轻是优点，但库内容近乎空壳。

### A3.3 Kotlin、Jetpack Compose、Gradle 版本及兼容性

| 项 | 版本 |
|---|---|
| Gradle Wrapper | 8.11.1（`services.gradle.org`） |
| Android Gradle Plugin | 8.7.3 |
| Kotlin / Compose 编译器插件 | 2.1.0 / `org.jetbrains.kotlin.plugin.compose` 2.1.0 |
| Compose BOM | 2024.12.01 |
| compileSdk / targetSdk / minSdk | 35 / 35 / 24 |
| JDK / jvmTarget | 17 / 17 |
| 依赖 | core-ktx 1.15.0、lifecycle-runtime-ktx 2.8.7、activity-compose 1.9.3、material3、material-icons-extended（全部来自 BOM） |
| 与 Stage 15 对比 | AGP 8.7.3 相同；Kotlin 2.0.21 → 2.1.0 小升级并启用 Compose 插件；Gradle 8.9 → 8.11.1；compileSdk 35 一致；minSdk 24 满足 Android 10+ |

- 版本组合本身是 2025 年初主流组合，可正常编译；但 `material-icons-extended` 体积很大（增大 APK/构建时间），首页如不需要可换 `material-icons-core` 或自有矢量图标。

### A3.4 是否能够在 Android Studio 正常构建

- **本机实测**：`:sample:assembleDebug` **BUILD SUCCESSFUL**，2m50s，产物 `sample-debug.apk` 16.33 MB（大部分体积来自 Material Icons Extended 与 Compose 运行时）；`library` 模块 6 个文件 + `sample` 1 个文件全部编译通过。
- **Android Studio**：工程结构标准（Gradle 8.11.1 + AGP 8.7.3 + JDK17），Android Studio Ladybug+ 可直接打开构建；无外部密钥/服务要求。
- **重要事实**：构建通过只证明 `CaveButton` 与主题能编译，**不证明那 800+ 条 registry 片段能编译**——它们不是 Gradle 源码集的一部分，仓库无任何测试或 CI 编译它们。

### A3.5 中国大陆网络环境下源码和依赖获取是否存在障碍

- **源码克隆**：9.8 MB，GitHub 可直接拉取；体积最小。
- **Gradle 分发**：wrapper 8.11.1 官方地址，可换腾讯镜像。
- **依赖**：仅 google() + mavenCentral()，无 JitPack、无 Play Services；镜像配置最简单，与 Architecture Samples 相同（依赖更少，拉取更快）。
- **web 文档站**：如要本地构建 `web/`，npm 依赖多且 Next.js 16/React 19 新版本；国内需 npmmirror 镜像；但**首页 Android 模块不需要构建 web**，可直接忽略 `web/`。
- **结论**：**Android 侧大陆构建障碍最低**；但这是因为它几乎没有库内容。

### A3.6 组件是否可以独立提取，是否存在不必要的外部依赖

- **`library` 内真正存在的代码**：
  - `theme/Color.kt`、`Shape.kt`、`Spacing.kt`、`Theme.kt`、`Type.kt`：设计 token + `CaveTheme`（基于 Material 3 的 `MaterialTheme` + `CompositionLocalProvider(LocalCaveSpacing)`，支持 `isSystemInDarkTheme()`，无动态色）；这部分约 200 行，结构清晰，**可借鉴主题组织方式**（MIT，保留版权声明），但颜色/字体需替换为「此刻」品牌。
  - `components/button/CaveButton.kt`：封装 M3 `Button`/`OutlinedButton`/`TextButton` + `CircularProgressIndicator` + `leadingIcon`，约 200 行；首页是否需要一个自定义 Button 封装存疑，直接用 M3 组件即可。
- **registry 片段可提取性**：
  - 759 条 `code:` 中：489 条包含 `fun `、471 条以 `@Composable` 开头；270 条是不带函数包裹的片段（如 `CaveCard { Text(...) }`、`OutlinedTextField(value = value, ...)`、`Row { ... primary ... }`）；
  - 片段**不含 import**，且存在未定义符号：例如 `cards.tsx` 首个示例使用 `CaveCard`（`library` 中根本没有这个类；全部 registry 中 22 条片段提到 `Cave*` 包装器），`inputs.tsx` 片段引用未声明的 `value`，`loaders.tsx` 片段引用未声明的 `primary` 颜色；
  - 结论：**不能当作可直接复制的源码使用**；需要补 import、补状态、补定义并用编译器逐条验证，成本不低于自己写。
- **不必要依赖**：`library` 自身依赖合理；但 `material-icons-extended` 偏重；web 端与 Android 首页无关，`sample` 的 16 MB APK 也说明依赖体积控制一般。
- **独立提取结论**：唯一值得独立提取的是 `CaveTheme` 的"主题 + 自定义 spacing CompositionLocal"结构（重写）；registry 片段**不建议提取**。

### A3.7 简体中文适配能力

- `library/src/main`：无 `res/values/strings.xml`，无任何字符串资源；
- `sample/src/main/res`：只有 `themes.xml`，`MainActivity.kt` 中 `"caveui"`、`"Button — variants"`、`"Primary"` 等全部硬编码英文；
- web 端为英文站点，无 i18n；
- 结论：**简体中文适配能力为零**，所有文案需重写为 `strings.xml` + `values-zh-rCN`。

### A3.8 Android 10 及以上兼容性

- `minSdk=24`、`compileSdk/targetSdk=35`，覆盖 Android 10+。
- 仅验证了编译，未在设备运行；`sample` 未声明任何权限，`library` 空 manifest，兼容性门槛没问题。

### A3.9 明显安全、性能和维护风险

| 维度 | 观察 | 风险等级 | 说明 |
|---|---|---|---|
| 真实性/可信度 | 1 star/6 commit/单人两天提交；README 宣称 679+ 组件与"社区驱动"但 library 仅 1 个按钮；HANDOFF 自述只有 CaveButton 存在 | **高** | 宣传与事实不符；按"整个组件库"采用会直接踩空 |
| 代码质量 | 片段未编译、缺 import、含未定义 `CaveCard`/`value`/`primary`；预览为 React/SVG 仿画而非真机渲染；无测试、无 Android CI | **高** | 不能假设复制即编译 |
| 安全 | Android 模块无网络/无权限/无脚本；但仓库含 `.github/hooks/impeccable.json` + Node hook 脚本、`.kiro`、`.agents` AI 技能文件、`skills-lock.json` | 中（供应链/工具链） | 若在本地启用仓库 hooks/skills，可能执行 Node 脚本；仅作为 Android 源码参考时不要运行 `.github/skills` 或 `.kiro` 脚本；`gradle` 构建本身未发现可疑任务 |
| 性能 | 示例片段大量使用 `rememberInfiniteTransition`/Canvas 动画且无性能测试；`CaveTheme` 无动态色 | 中 | 首屏多卡片同时跑无限动画可能耗电/掉帧，必须自行控制动画生命周期 |
| 维护 | 单人、6 个月无更新、无 issue/PR 响应机制、无 CI | **高** | 不适合作为长期依赖或后续升级来源 |

### A3.10 对首页 14 项功能的支撑度

- 视觉灵感层面：`cards`（220 条，多为卡片外观装饰，如渐变/玻璃/描边）、`charts`（60 条）、`loaders`（72 条）、`toggles`（100 条）里可能有个别卡片/图表/加载态样式可参考；
- 工程可用层面：只有 `CaveButton` + `CaveTheme` 能编译；**所有 14 项功能都没有经过验证的实现**；不能作为选型依据。
- **A3 结论**：**淘汰**。若团队想找视觉灵感，可将其视为普通设计参考网站（同等效力），但不得把其片段当作已审查源码复制进「此刻」；更不应把它宣传为"679+ 组件库"引入。

---

## B. 可复用的具体代码目录和文件清单

> 说明：以下"可复用"均指**可参考后可合法改写**，并非可直接原样粘贴进「此刻」；所有路径相对各候选仓库根。复制时须遵守对应许可（Apache-2.0 保留头部/声明；MIT 保留版权与许可声明）。

### B1. Android Architecture Samples（架构模式，Apache-2.0）

| 文件 | 行数 | 复用点 | 注意 |
|---|---|---|---|
| `app/src/main/java/com/example/android/architecture/blueprints/todoapp/util/Async.kt` | 28 | `Loading / Error / Success` 密封类思路 → 扩展为首页 5 态 `SectionState` | 原样只有 3 态，缺 Empty/PermissionRequired |
| `app/src/main/java/com/example/android/architecture/blueprints/todoapp/tasks/TasksViewModel.kt` | 195 | `UiState data class` + `combine(...).stateIn(viewModelScope, WhileUiSubscribed, initial)` + `SavedStateHandle` + `catch` 转错误 | 去掉 Hilt 注解/改用自建 Factory；错误要保留 Error 而不是把数据清空 |
| `app/src/main/java/com/example/android/architecture/blueprints/todoapp/statistics/StatisticsViewModel.kt` | 88 | 统计 Flow 的 `map` 链式转换 | Error 分支吞错，首页要重写为错误态 |
| `app/src/main/java/com/example/android/architecture/blueprints/todoapp/statistics/StatisticsUtils.kt` | 38 | 纯函数统计 + 可单测 | 域模型换成首页摘要 |
| `app/src/main/java/com/example/android/architecture/blueprints/todoapp/data/TaskRepository.kt` | 51 | Repository 接口边界 | 只作接口设计参考 |
| `app/src/main/java/com/example/android/architecture/blueprints/todoapp/data/DefaultTaskRepository.kt` | 187 | 接口实现、调度器注入、单例作用域 | 其网络同步只是假数据延迟，不适用于首页多模块 |
| `app/src/main/java/com/example/android/architecture/blueprints/todoapp/di/DataModules.kt` | 69 | Hilt `@Binds/@Provides` 模块组织 | 若首页不引入 Hilt，此文件仅作阅读参考 |
| `app/src/main/java/com/example/android/architecture/blueprints/todoapp/di/CoroutinesModule.kt` | 60 | 调度器/应用协程作用域注入 | 可用简单顶层对象替代 |
| `app/src/main/java/com/example/android/architecture/blueprints/todoapp/util/CoroutinesUtils.kt` | 32 | `WhileUiSubscribed`（`SharingStarted`） | 概念可保留，实现可简写 `SharingStarted.WhileSubscribed(5_000)` |
| `app/src/main/java/com/example/android/architecture/blueprints/todoapp/util/ComposeUtils.kt` | 56 | Compose 辅助工具 | 视情况参考 |
| `app/src/test/java/com/example/android/architecture/blueprints/todoapp/statistics/StatisticsViewModelTest.kt`、`StatisticsUtilsTest.kt`、`tasks/TasksViewModelTest.kt`、`data/DefaultTaskRepositoryTest.kt` 等 6 个 | — | ViewModel/UiState/Repository 的 JUnit + 协程测试写法 | 测试依赖（Truth/Turbine/Mockito）需按 Stage 16 技术选型引入 |
| `app/src/main/AndroidManifest.xml` | 31 | 安全基线（无 INTERNET、allowBackup=false、最小导出） | 首页若需网络必须重新评估权限 |

**不建议复用**：`TodoActivity.kt`、`TodoNavGraph.kt`、`TodoNavigation.kt`、`TodoDrawer.kt`、`TopAppBars.kt`、`TasksScreen.kt`、`StatisticsScreen.kt`、`AddEditTaskScreen.kt`、`TaskDetailScreen.kt`、`TodoTheme.kt`（只有浅色）、`res/font/opensans*`、`res/drawable/*` 位图与图标、`screenshots/`。

### B2. ComposeCookBook（受控借鉴 UI 思路，MIT；部分文件 Apache-2.0）

| 目录/文件 | 规模 | 可借鉴内容 | 必须改写/剥离 |
|---|---|---|---|
| `components/charts/src/main/java/com/guru/composecookbook/charts/Charts.kt` | 306 行 | `LineChart` / `BarCharts` / `PieCharts` 的 Canvas 绘制与入场动画骨架（成长统计、使用统计可视化） | 去掉 `com.guru...theme.*` 硬编码色与 Material 2 `Card`/`material.MaterialTheme`；改用 `MaterialTheme.colorScheme`；修空列表/极值/零范围/全等值；加坐标/数值/无障碍语义；单数据点处理 |
| `components/tags/src/main/java/com/guru/composecookbook/tags/InterestTag.kt` | 72 行 | `TagColors` 接口 + 默认配色 + 点击标签的极简结构 | 把 `androidx.compose.material.Text` 换 M3 `Text`；去掉 `theme.typography` 依赖；文案外部传入 |
| `components/fab/src/main/java/com/guru/composecookbook/fab/AnimatingFabContent.kt` | 142 行（Apache-2.0） | AI 入口浮动按钮展开/收起的动效思路 | 保留 Apache 头；按 M3 重写并控制动画时长 |
| `app/src/main/java/com/guru/composecookbook/ui/home/lists/VerticalListItem.kt`（55 行）、`VerticalListItemSmall.kt`（77 行）、`HorizontalListItem.kt`（66 行）、`GridListItem.kt`（69 行） | 约 267 行 | 列表卡片排版/占位/信息层级参考 | 依赖 `:data` 的演示模型 `Item`，不能直接引入；重写为首页卡片组件 |
| `app/src/main/java/com/guru/composecookbook/ui/home/advancelists/Shimmer.kt`（177 行）、`LoadingShimmerList.kt`（127 行） | 约 304 行 | 加载态微光占位动效 | 重写为符合"加载中"状态的轻量骨架屏，注意低端机性能与系统"减少动画"设置 |
| `theme/src/main/java/com/guru/composecookbook/theme/Color.kt`（34 行）、`Shape.kt`（12 行）、`Type.kt`（62 行）、`Theme.kt`（145 行）、`modifiers/ModifierExtentions.kt`（140 行） | 约 393 行 | 设计 token 分类方式、M3 `ColorScheme` 切换结构（可参考其深浅色组织） | 不保留其具体配色品牌；`theme` 模块依赖必须剥离；`Material3Card.kt` 混用 M2 `MaterialTheme.shapes` 要改 M3 |
| `templates/profile/.../ProfileScreen.kt` 等 6 个模板 | 文件多，均为整屏 demo | 可看个人页/卡片排版思路，首页无直接对应 | 全部含硬编码英文/图片，仅人工阅读，不复制 |

**明确不复用**：`data/src/main/res/drawable-nodpi/*`（48 张图）、`animations/lottie/src/main/assets/*.json`、`app/src/main/assets/t1–t3.mp4`、`demos/meditation/src/main/res/font/*.ttf`、`theme/src/main/res/drawable/ic_*brands*.xml` 等品牌图标、`components/carousel`（自研旧 Pager + 依赖 `:data`/M2）、`components/verticalgrid`（已被官方 `LazyVerticalStaggeredGrid` 取代）、`components/colorpicker`（来源注释指向第三方，需单独核查）、`components/comingsoon`（Lottie 依赖）、`demos/*`（全部演示 App）、`app/src/main/res/mipmap*` 图标。

### B3. CaveUI（几乎无可直接复用代码，MIT）

| 目录/文件 | 规模 | 可用性 | 必须改写 |
|---|---|---|---|
| `library/src/main/java/io/caveui/theme/{Color,Shape,Spacing,Theme,Type}.kt` | 6 文件中 5 个 | **可借鉴主题结构**：`CaveTheme` 用 Material 3 + `CompositionLocalProvider(LocalCaveSpacing)`，支持 `isSystemInDarkTheme()`；MIT 可保留版权声明后改写 | 替换全部色值/字体/形状为「此刻」token；无动态色/无背景支持，需补 |
| `library/src/main/java/io/caveui/components/button/CaveButton.kt` | 1 个组件 | 仅当首页需要统一按钮封装时参考 | 首页用 M3 `Button/FilledTonalButton/OutlinedButton/TextButton` 即可，不强制封装 |
| `web/src/lib/registry/*.tsx`（21 个分类，约 821 条片段） | 约 36,874 行（含预览 TSX） | **不建议复用**：仅为展示用代码字符串，未编译、无 import、含未定义符号、部分为片段；若某条视觉确实需要，需按片段逐条重写并用编译器验证 | 全部需重写/验证；不得直接复制 |
| `web/src/components/ui/*`、`watermelon-ui/*` | web 组件 | 与 Android 无关，且来源署名不完整 | 不引入 |
| `sample/src/main/java/io/caveui/sample/MainActivity.kt` | 1 个示例页 | 仅演示 `CaveButton` | 不复制 |

---

## C. 需要重写或本地化的代码清单

| 来源 | 文件/范围 | 处理方式 | 原因 |
|---|---|---|---|
| Architecture Samples | `TodoTheme.kt` | **重写**为「此刻」Material 3 主题：浅色/深色/动态色可选/全 App 背景/字体与形状 token | 原文件只有 `lightColorScheme`，无深色模式；12/13 项功能要求 |
| Architecture Samples | `res/values/strings.xml` | **本地化**：建立统一中文 `values/strings.xml`（默认中文）+ 英文 `values-en` 可选；所有字符串走 `stringResource` | 候选只有英文默认值 |
| Architecture Samples | `res/font/opensans_*.ttf` | **不使用**，改用系统字体/自有合规字体 | 字体许可文件缺失；中文场景 Open Sans 也不合适 |
| Architecture Samples | `Task`/`TaskDao`/`ToDoDatabase`/`TaskRepository`/`DefaultTaskRepository`/`TasksScreen`/`TasksViewModel` 等 TODO 业务 | **重写**为首页 `HomeSectionProvider` 体系 | 首页只读各业务模块，不新建业务数据库；TASK 域与目前「此刻」数据模型不匹配 |
| Architecture Samples | `TodoActivity.kt`、`TodoNavGraph.kt`、`TodoNavigation.kt`、`TodoDrawer.kt`、`TopAppBars.kt` | **重写/整合**进「此刻」现有 `MainActivity` 与导航结构 | 原为单 Activity TODO 导航；Stage 15 宿主结构不同 |
| Architecture Samples | `StatisticsViewModel.kt` Error 分支、`StatisticsScreen` 空/错状态 | **重写**：区分 Loading/Empty/PermissionRequired/Error，错误不得显示为空数据 | 原代码 `// TODO: Show error message?` 且把 Error 当空；违反首页约束 |
| Architecture Samples | `di/DataModules.kt`、`di/CoroutinesModule.kt`、`util/CoroutinesUtils.kt` | **重写**为不依赖 Hilt 的轻量容器（除非 Stage 16 决定引入 Hilt） | 避免为一个首页模块引入 Hilt/KSP 构建链；保持与现有工程简单度匹配 |
| Architecture Samples | `app/build.gradle.kts` 依赖（Coil/WorkManager/DataStore/Retrofit 等） | **不照搬**，只引入首页实际需要的依赖 | 避免无谓体积与构建复杂度 |
| ComposeCookBook | `components/charts/Charts.kt` | **重写**：M3 颜色 + 空/单点/全零/全等值保护 + 可配置坐标/标签/无障碍语义 + 动画尊重系统设置；从 `theme`、`data` 解耦 | 原实现硬编码品牌色、依赖 M2 `Card/MaterialTheme`、`getBounds` 在 `max==min` 时除零；`PieCharts` 用 `piColors[index]` 有越界风险（index > piColors.size） |
| ComposeCookBook | `components/tags/InterestTag.kt` | **重写**为纯 M3 标签组件（不依赖 `theme.typography`、不用 M2 `Text`） | 依赖耦合 + 英文 demo 文本 |
| ComposeCookBook | `components/fab/AnimatingFabContent.kt` | **重写**为 AI 入口按钮（保留 Apache-2.0 声明如使用其结构） | M2/M3 混合、动效需按首页"不过度"要求裁剪 |
| ComposeCookBook | `components/carousel/*` | **淘汰/替换**：用 Compose Foundation `HorizontalPager` | 自研 Pager 旧 API，依赖 `:data` 与 M2 图标/文本 |
| ComposeCookBook | `components/verticalgrid/StaggeredVerticalGrid.kt` | **替换**为 `LazyVerticalStaggeredGrid` | 官方已内置，无需引入旧实现 |
| ComposeCookBook | `components/colorpicker/ColorPicker.kt` | **不使用**（除非自写主题色选择器） | 来源为第三方 "Inspired from…" 无许可头；且非首页必须 |
| ComposeCookBook | `components/comingsoon/*`、`animations/lottie/*` | **不使用** | Lottie 依赖与素材授权风险；首页"不过度动画"不需要 |
| ComposeCookBook | `theme/*`（Color/Theme/Type/Shape/Modifiers/Material3Card） | **重写**为「此刻」主题；不复制其配色/字体；修正 `Material3Card` 的 M2 `MaterialTheme.shapes` | 依赖臃肿（JitPack/FontAwesome/Flinger/Palette/Paging）；品牌色不同；M2/M3 混用 |
| ComposeCookBook | `app/.../ui/home/lists/*`、`Shimmer.kt`、`LoadingShimmerList.kt` | **参考后重写**为首页卡片与加载骨架 | 依赖 `:data` 的 `DemoDataProvider` / 演示模型与英文文案 |
| ComposeCookBook | 全仓硬编码字符串（150 处 `Text("…")`）、17 个 `strings.xml` | **全部本地化**：中文统一 `values/strings.xml` + `values-zh-rCN`，去掉演示文案 | 简体中文适配要求 |
| ComposeCookBook | `app/build.gradle.kts` 中 `play-services-ads`、`play-services-maps`、`media3`、Retrofit、Coil、Lottie、Flink 等 | **不引入** | 首页不需要；大陆无 GMS；体积/隐私/构建风险 |
| ComposeCookBook | `buildSrc` 约定插件 | **不照搬**；Stage 16 用自己的 Gradle 配置 | 31 模块 + 6GB 堆不现实 |
| CaveUI | `library` 的 `Color/Shape/Spacing/Theme/Type.kt` | **重写**为自有主题 token（可保留 MIT 版权声明如有实质复用） | 色值/字体须替换；无动态色/背景/深色验证 |
| CaveUI | `components/button/CaveButton.kt` | **评估后重写或直接使用 M3 Button** | 现有 M3 已覆盖；避免引入多余封装 |
| CaveUI | `web/src/lib/registry/*` 全部片段 | **全部重写/重新验证**，不直接复制 | 未编译、无 import、存在未定义符号与片段；预览非真实渲染 |
| CaveUI | `web/`、`.kiro/`、`.agents/`、`.github/skills/` | **不引入** | 与 Android 首页无关；含 Node hook/AI 技能脚本，供应链与维护负担 |

---

## D. 许可证及素材授权风险清单

| 项目 | 代码许可 | 义务 | 素材/字体/第三方风险项 | 风险等级 | 处置建议 |
|---|---|---|---|---|---|
| Android Architecture Samples | Apache-2.0（部分文件无头，根 LICENSE 覆盖） | 保留版权、LICENSE 文本；修改文件标注；若分发含 NOTICE 则随附（仓库实际无 NOTICE） | `opensans_*.ttf` 无字体许可文本；`logo_no_fill.png`/`trash_icon.png`/launcher 图标无单独说明；Material 图标 Apache-2.0 兼容 | 低 | 只借鉴少量 `.kt` 模式并保留 Apache 头；不复制图片/字体；新增 `THIRD_PARTY_NOTICES.md` 记录来源 |
| ComposeCookBook | MIT（根，Copyright 2020 Gurupreet Singh）+ 个别文件 Apache-2.0（`components/fab`、`components/verticalgrid` 头部） | MIT：保留版权+许可声明；Apache 文件：按 Apache-2.0 保留声明/标注修改；"inspired by" 的 `ColorPicker.kt` 需另查上游许可 | **高**：48 张名人/食物照片无授权；6 个 Lottie JSON 无来源/授权；3 个 mp4 来源不明；6 个 Source Sans Pro TTF 无 OFL 文本；品牌图标（Twitter/Instagram/YouTube/Visa 等）涉商标；TMDB demo 有 API 条款；FontAwesomeCompose/Flinger 来自 JitPack 供应链 | **素材高风险**；代码中风险 | 仅"看思路重写"；**禁止复制任何图片、字体、Lottie、视频、品牌图标**；如实质复制代码片段，在 `THIRD_PARTY_NOTICES.md` 记录 MIT 版权声明与文件路径；Apache 文件保留原头部 |
| CaveUI | MIT（"caveui contributors"）；web UI 派生自 shadcn/MagicUI/Watermelon/Skiper/Aceternity 但缺原版权头 | MIT：保留版权+许可声明；但派生来源的版权声明缺失，存在署名合规瑕疵 | `web/public/lanadel.png` 人像无授权；`web/public/brand/*.svg` 品牌标志商标风险；README 外链生成图不随仓库分发；无 NOTICE；AI 生成片段来源不可追溯 | 中（代码）/高（宣传可信度） | 整体淘汰；不复制任何代码/素材；如需主题结构参考，按 MIT 保留其版权声明并实质重写 |
| 通用 | — | 所有第三方库（AndroidX、Kotlin、Hilt、Room、Coil、Lottie、Robolectric 等）为 Apache-2.0/MIT/BSD 类 | 若 Stage 16 引入新库，需在发布前汇总依赖许可；禁止引入 GPL/AGPL；GMS/Play Services 在大陆不可用且涉 Google 条款 | 低–中 | 生成第三方许可清单（可后续用 `licensee`/Gradle 插件核对），随 App 关于页或通知文件提供 |

**特别提醒**：Stage 15 的鲸鱼娘素材是用户自有参考图裁剪；首页新素材（背景、图标、插画）必须来自自有设计/已购授权/明确开源许可，不得从候选仓库复制。

---

## E. 技术依赖与兼容性风险清单

### E1. 三候选与 Stage 15 版本对照

| 项 | Stage 15（现状） | Architecture Samples | ComposeCookBook | CaveUI | 风险/结论 |
|---|---|---|---|---|---|
| AGP | 8.7.3 | 8.7.3 | 8.7.3 | 8.7.3 | 一致，无升级风险 |
| Gradle | 8.9（腾讯镜像） | 8.11.1 | 8.9（wrapper） | 8.11.1 | 8.9/8.11.1 均兼容 AGP 8.7.3；沿用 8.9 即可 |
| Kotlin | 2.0.21 | 2.1.10 | 2.1.20 | 2.1.0 | **均需升级 Kotlin 并启用 `org.jetbrains.kotlin.plugin.compose`**；建议 Stage 16 统一选定 2.1.x 并同步 KSP/Hilt |
| Compose BOM | 未使用 Compose | 2024.12.01 | 2024.12.01 | 2024.12.01 | 三者一致，可作为 Stage 16 起点；2026 年底看非最新但稳定 |
| compileSdk/targetSdk | 35 / 35 | 35 / 35 | 35 / 35 | 35 / 35 | 一致 |
| minSdk | 29（smoke 构建 28） | 21 | 25 | 24 | 三者均覆盖 Android 10（29）及以上；Stage 16 保持 minSdk 29 即可 |
| JDK | 17 | 17 | 17 | 17 | 一致 |
| DI | 无 | Hilt 2.53.1（KSP） | 无 | 无 | 若采用 Architecture Samples 模式，**不建议照搬 Hilt 构建链**，改手写轻量工厂更稳 |
| 网络/下载 | — | google/mavenCentral | + JitPack + Play Services | google/mavenCentral | ComposeCookBook 依赖最重、风险最高 |

### E2. 具体兼容性/构建风险

1. **Kotlin 2.1.x + Compose 编译器插件**：Stage 15 当前是 Kotlin 2.0.21 且未启用 Compose；Stage 16 引入 Compose 必须使用 Kotlin 2.0+ 的 `org.jetbrains.kotlin.plugin.compose` 插件并匹配相同 Kotlin 版本（不可再用旧 `kotlinCompilerExtensionVersion`）。候选版本（2.1.10/2.1.20）可作为参考，但全工程 Kotlin 版本需一次性升级并重跑 Stage 15 现有单测/Lint，存在回归风险。
2. **Hilt/KSP**：Architecture Samples 的 Hilt 2.53.1 + KSP 2.1.10-1.0.30 会引入注解处理、KSP 版本与 Kotlin 强绑定（KSP 必须匹配 Kotlin 版本），编译内存/时间显著增加；首页只是读数据，完全可用手动 `ViewModelProvider.Factory` 或组合根替代。
3. **Compose BOM 2024.12.01 的 API 代际**：对应 Compose 1.7.x / Material3 1.3.x；`enableEdgeToEdge`、`WindowInsets` 可用；部分新组件（如 `LazyVerticalStaggeredGrid` 已是稳定 API）可替代旧实现；但 **Material 2 与 Material 3 混用**（ComposeCookBook）会造成主题色不同步、Text/Card 双份依赖，必须统一 M3。
4. **targetSdk 35 / Android 15 edge-to-edge 强制**：三者都已面向 targetSdk 35；Stage 16 必须处理 `WindowInsets` 安全区（状态栏、手势导航条、IME），首页卡片不要被系统栏遮挡；同时需在 Android 10–15 各版本回归。
5. **低版本 Android 兼容**：Compose BOM 2024.12.01 支持 minSdk 21，候选 minSdk 21/24/25 均覆盖 Android 10；不需要 desugaring 也可用 java.time（API 26+，Android 10 满足；若仍保留 minSdk 29 无问题）。
6. **依赖安全/体积**：
   - `material-icons-extended`（CaveUI/Architecture Samples 均使用）体积大、会增加方法数与构建时间，首页应精简；
   - ComposeCookBook 的 `play-services-ads/maps`、`media3`、JitPack `FontAwesomeCompose`/`flinger` 均不应进入「此刻」；
   - JitPack 依赖不可镜像且可能被上游重新构建，供应链风险高。
7. **构建内存**：ComposeCookBook `gradle.properties` 要求 `-Xmx6g` + Kotlin daemon 2g + 31 模块；8 GB 内存开发机/CI 易 OOM；本审计机 4 GB 必须降内存且构建极慢。Stage 16 应保持单 App 模块（或少量模块）+ 低内存配置，避免照搬多模块。
8. **测试依赖**：ComposeCookBook 引入 Robolectric/Roborazzi/JUnit5（截图测试在 JVM 跑）；Architecture Samples 引入 Truth/Turbine/Mockito + 设备端 Compose UI 测试；Stage 16 应根据验收口径选择轻量单测，不盲目全搬。
9. **API 废弃**：Architecture Samples 的 Accompanist SwipeRefresh 与 `Icons.Filled.ArrowBack` 已废弃；ComposeCookBook 的自研 Pager、旧 `material` 组件、`subtitle2` 旧 typography 命名等均属历史遗留，复用时必须以 M3/最新 API 重写。

### E3. 候选自身安全/性能/维护风险摘要

- **Architecture Samples**：安全基线好（无网络权限、禁备份、release 混淆）；但错误处理有 TODO 吞错、维护低频、样例网络层是假实现；性能无适用结论。
- **ComposeCookBook**：素材许可高风险、lint 关闭阻断、release 不混淆、含广告/地图 GMS 依赖、JitPack 依赖、6GB 内存、M2/M3 混用、硬编码色/文案；优点是维护活跃、CI 完整、组件样例丰富。
- **CaveUI**：宣传与实现严重不符、片段不可编译、无测试/CI、单人两天提交后停更、含 AI 技能/hook 文件；优点是 Android 依赖轻、主题结构清晰。

---

## F. 中国大陆环境下的构建可行性

### F1. 实测网络可达性（审计机：北京云主机，2026-12-20）

| 端点 | 直连实测 | 说明 |
|---|---|---|
| `github.com`（三仓库 `git ls-remote` / clone） | 可用 | architecture-samples 7.3 MB、ComposeCookBook 94 MB（浅克隆 120 历史）、CaveUI 9.8 MB |
| `services.gradle.org`（Gradle 8.9/8.11.1 分发） | 307 重定向可达 | 可改腾讯云镜像 |
| `mirrors.cloud.tencent.com/gradle/gradle-8.9-bin.zip` | 200（0.08s） | 推荐替代 Gradle 官方分发（Stage 15 已在用该镜像） |
| `dl.google.com/dl/android/maven2/…`（Compose BOM） | 200（0.17s） | 大陆部分宽带可能不稳，用阿里云镜像 |
| `repo.maven.apache.org/maven2/…` | 200（0.52s） | 可用阿里云/腾讯云镜像 |
| `jitpack.io/…/FontAwesomeCompose/1.1.0/…` | 200（0.66s） | 仅 ComposeCookBook 需要；大陆访问不稳定，建议剔除依赖 |
| `maven.aliyun.com/repository/google/…` | 200（0.08s） | 可作为 google 镜像 |

### F2. 逐项目结论

| 项目 | 源码获取 | Gradle 分发 | Maven 依赖 | 构建可行性结论 | 建议 |
|---|---|---|---|---|---|
| Architecture Samples | 小（7.3 MB），可用 | 官方 8.11.1；可换腾讯镜像 | 仅 google/mavenCentral | **高**：实测成功 | 沿用 Stage 15 的腾讯 Gradle 镜像 + 阿里云 Maven 镜像即可 |
| ComposeCookBook | 94 MB 浅克隆，可用；完整历史更大 | 8.9；可换腾讯镜像 | google + mavenCentral + **JitPack** + Play Services | **中**：需要多镜像；JitPack 易失败；6 GB 内存要求；本机结果见 A2.4 | 不建议整体构建；若只借鉴某组件，剥离后放入自己工程，不引入 JitPack/GMS |
| CaveUI | 9.8 MB，可用 | 8.11.1；可换腾讯镜像 | 仅 google/mavenCentral | **高**（Android 侧）；web 侧不需要 | 若仅参考主题，直接读 `library/` 源码即可，不需要构建 |

### F3. 给 Stage 16 的镜像配置建议（不在本次改动任何工程，仅建议）

- **Gradle 分发**：`gradle-wrapper.properties` 继续用腾讯云镜像（需按实际版本替换版本号；不要修改 Stage 15 源码，Stage 16 新工程或构建参数里设置）。
- **Maven 仓库**：在 `settings.gradle.kts` 的 `pluginManagement.repositories` 与 `dependencyResolutionManagement.repositories` 中，把阿里云镜像放在官方之前：
  - `maven("https://maven.aliyun.com/repository/google")`
  - `maven("https://maven.aliyun.com/repository/public")`
  - `maven("https://maven.aliyun.com/repository/gradle-plugin")`
  - 保留 `google()`、`mavenCentral()` 作为兜底
- **Android SDK**：Platform 35、Build-Tools 35.0.0；国内可用阿里云/腾讯云 Android SDK 镜像或 Android Studio 内置 SDK Manager 下载。
- **无 JitPack**：Stage 16 不引入 `FontAwesomeCompose`/`flinger`；图标用 Material Symbols 或自有矢量。
- **缓存预置**：在可联网机器上预热 Gradle `~/.gradle/caches` 后离线 `--offline` 构建，适合大陆网络不稳环境；本审计机构建即验证了 JDK17+SDK35+Compose BOM 2024.12.01 依赖可完整拉取并离线复用。

---

## G. 首页数据接口设计建议

> 本设计仅为技术建议，**不修改 Stage 15 工程**，不创建任何文件到 `cike-stage15`。设计目标是满足任务书架构约束：Kotlin + Compose、统一首页 ViewModel 与数据聚合层、只读各业务模块、不重复建库、统一中文字符串、系统日期时区、人民币默认多币种扩展、离线可用、单模块失败不崩首页、不伪造数据、Loading/Empty/Permission/Error 四态分离。

### G0. 先决事实：Stage 15 数据实际存储位置（影响接口落地）

对 Stage 15 源码只读检查显示：

| 数据 | 当前存储 | 首页读取可行性 |
|---|---|---|
| 账本、分类、任务、专注、记录、回顾等业务数据 | **WebView `localStorage`**（`cike_web_v1/v2/v3`、`cike_focus_state` 等，`assets/web/index.html` 内 JS 管理） | Kotlin/Compose 无法直接读取；需要业务模块提供只读快照/迁移到原生可读模型 |
| 使用情况统计 | 原生 SQLite（`UsageStatsRepository.kt` 的 `SQLiteOpenHelper`，`DB_NAME`） | 可直接只读查询；需检查权限状态（Usage Access） |
| 悬浮窗 AI 历史/设置、AI Key 状态 | 原生 `SharedPreferences`（`AiOverlayStore.kt`、`SecureSecretStore.kt`、`AiOverlayService` prefs） | 可只读读取状态；**不得读取/暴露明文 Key**，只读 `hasAiKey` 布尔 |
| 提醒 | 原生 `SharedPreferences`（`ReminderScheduler.kt`） | 可读 |

**结论**：接口设计必须为每类数据定义 `HomeSectionProvider`，由业务模块负责实现；Stage 16 实施前需决定"WebView localStorage 业务数据如何暴露给原生首页"（只读 JS 桥导出快照 / 模块逐步迁移到原生只读模型），这属于 Stage 16 正式开发前的架构决策，本次只做设计建议。**严禁首页重复建业务数据库**，也**严禁用假数据填首页**。

### G1. 模块与包结构建议

```text
:app                          // 宿主 + 导航 + 主题 + 首页入口
:core:designsystem            // 颜色/字体/形状/背景/深浅色（Material 3）
:core:common                  // 结果/状态类型、时间、金额、字符串资源基础
:core:home                    // HomeViewModel、聚合器、卡片配置、HomeScreen 与卡片宿主
:core:home-api                // 各业务模块实现的最小只读 Provider 接口与摘要模型
:feature:ledger / tasks / focus / usage / records / nodes / review / growth / ai  // 业务模块（各自实现 Provider）
```

若 Stage 16 时间/人力有限，可先把 `:core:common`、`:core:designsystem`、`:core:home` 放在现有 `:app` 内的独立包（`com.cike.app.home.*`），但 **Provider 接口与实现边界要保持**，确保以后可拆模块。

### G2. 核心类型

```kotlin
// core:common — 四态 + 权限不足 + 错误分离；不用 Null/空列表混为"没有数据"
sealed interface SectionState<out T> {
    data object Loading : SectionState<Nothing>
    data class Empty(val reason: EmptyReason = EmptyReason.NoRecords) : SectionState<Nothing>
    data class PermissionRequired(val capability: HomeCapability) : SectionState<Nothing>
    data class Error(val message: String, val cause: Throwable? = null, val retryable: Boolean = true) : SectionState<Nothing>
    data class Content<T>(val data: T, val updatedAt: Instant) : SectionState<T>
}

enum class EmptyReason { NoRecords, AllHidden, NotConfigured }

enum class HomeCapability { UsageStatsAccess, NotificationPermission, OverlayPermission, AiKeyMissing }

// 金额：最小货币单位 Long（分），禁止 Double；默认 CNY，保留多币种扩展
@JvmInline value class MinorUnits(val value: Long)
data class Money(val amount: MinorUnits, val currency: String = "CNY")
data class MoneySummary(
    val todayExpense: Money,      // 默认 CNY，来自账本模块
    val todayIncome: Money,
    val monthExpense: Money,
    val multiCurrency: List<Money> = emptyList(), // 多币种扩展位
)

// 时间：只使用系统时区；由模块在系统时区下计算"今日"边界
data class HomeTimeContext(val zoneId: ZoneId, val today: LocalDate, val now: Instant)
```

### G3. 各卡片摘要模型与 Provider 接口（只读）

```kotlin
interface HomeSectionProvider<T : Any> {
    val key: HomeCardKey
    /** 冷流：订阅即 Loading（由聚合层补），只读业务模块已有存储；不得写库、不得建新库 */
    fun observe(context: HomeTimeContext): Flow<SectionState<T>>
    /** 可选：用户下拉刷新时触发模块刷新（离线失败不得清空已有 Content） */
    suspend fun refresh() {}
}

enum class HomeCardKey {
    LIFE_TIMELINE, TODAY_TASKS, FOCUS_OVERVIEW, LEDGER_SUMMARY, USAGE_STATS,
    LIFE_RECORDS, LIFE_NODES, DAILY_REVIEW, GROWTH_STATS, AI_ASSISTANT_ENTRY
}

// 以下是每个业务模块需要提供的只读摘要（字段为建议，最终以 Stage 15 现有业务模型为准）
data class LifeTimelineSummary(val todayCount: Int, val latest: List<TimelineEvent>) // 人生时间轴
data class TodayTasksSummary(val total: Int, val completed: Int, val overdue: Int)    // 今日任务与目标摘要
data class FocusOverviewSummary(val todayMinutes: Int, val sessions: Int, val streakDays: Int) // 专注概览
data class LedgerSummary(val summary: MoneySummary, val recent: List<LedgerItem>)   // 记账摘要
data class UsageStatsSummary(val todayScreenMinutes: Int, val topApps: List<AppUsageItem>, val permissionGranted: Boolean) // 手机使用统计
data class LifeRecordsSummary(val recent: List<LifeRecordItem>)                      // 人生记录入口及最近记录
data class LifeNodesSummary(val upcoming: List<LifeNodeItem>, val daysToNext: Int?)   // 人生节点
data class DailyReviewSummary(val reviewedToday: Boolean, val latest: DailyReviewItem?) // 每日回顾
data class GrowthStatsSummary(val series: List<GrowthPoint>, val range: GrowthRange)  // 成长统计摘要
data class AiAssistantEntryState(val hasApiKey: Boolean, val overlayRunning: Boolean) // 鲸鱼娘 AI 入口（只读状态）
```

实现约束：

- 每个 `feature:*` 的 Provider 只读**既有** Repository/DAO/SharedPreferences 或只读 JS 快照桥；不新建业务表、不缓存副本数据到新库；
- `UsageStatsProvider` 首先检查 `AppOpsManager` 的使用情况访问授权，无权限直接发射 `PermissionRequired(HomeCapability.UsageStatsAccess)`；有权限才查原生 SQLite；
- `AiAssistantEntryProvider` 只读 `SecureSecretStore.hasAiKey()` 与 `AiOverlayService` 运行状态，不读取 Key 明文；
- 字符串全部走 `res/values/strings.xml`（默认简体中文）+ `values-en/strings.xml`（可选英文）；模块名/空态/错误提示均用 `stringResource`，不硬编码；
- 日期边界：`HomeTimeContext` 由聚合层用 `Clock` 和 `ZoneId.systemDefault()` 生成；跨午夜时通过生命周期恢复/午夜 Tick 更新 `today` 并重建 Provider 流。

### G4. 聚合层与 HomeViewModel

```kotlin
data class HomeCardConfig(
    val key: HomeCardKey,
    val visible: Boolean,
    val order: Int,
)

data class HomeCardUiState(
    val key: HomeCardKey,
    val state: SectionState<Any>, // 类型安全可用 sealed HomeCardState 替代
)

data class HomeUiState(
    val time: HomeTimeContext,
    val cards: List<HomeCardUiState>, // 已按 order 排序且仅含可见卡片
    val isRefreshing: Boolean = false,
)

class HomeAggregator(
    private val providers: Map<HomeCardKey, HomeSectionProvider<*>>,
    private val cardConfigRepository: HomeCardConfigRepository, // DataStore<Preferences>，只存 UI 偏好
    private val clock: Clock,
    private val zoneIdProvider: () -> ZoneId,
) {
    fun observe(): Flow<HomeUiState> =
        combine(cardConfigRepository.configFlow(), timeTicker()) { config, time -> config to time }
            .flatMapLatest { (config, time) ->
                val visible = config.filter { it.visible }.sortedBy { it.order }
                val flows = visible.map { cfg ->
                    val provider = providers.getValue(cfg.key)
                    provider.observe(time)
                        .onStart<SectionState<Any>> { emit(SectionState.Loading) }
                        .catch { e ->
                            if (e is CancellationException) throw e
                            emit(SectionState.Error(userMessage(e), e, retryable = isRetryable(e)))
                        }
                        .map<SectionState<Any>, HomeCardUiState> { HomeCardUiState(cfg.key, it) }
                }
                combine(flows) { cards -> HomeUiState(time, cards.toList()) }
            }
            .catch { e -> emit(HomeUiState(emptyTime(), emptyList())) } // 防御：聚合层绝不能抛到 UI
}
```

- `HomeViewModel` 通过 `viewModelScope` 持有 `stateIn(..., SharingStarted.WhileSubscribed(5_000), HomeUiState.initial())`；`refresh()` 用 `supervisorScope` 并行调用各 Provider 的 `refresh()`，单个失败只更新该卡片为 Error，不影响其他卡片；
- **隔离规则**：`combine` 内每个 Provider 自己 `catch`，单个流异常不会取消兄弟流；Provider 内部若用 `callbackFlow`/数据库查询需捕获非取消异常并转 `Error`；严禁 `catch` 吞掉 `CancellationException`；
- **性能**：每个 Provider `flowOn(Dispatchers.IO)`（数据库/IO），聚合/格式化在 `Dispatchers.Default`；隐藏卡片在 `flatMapLatest` 中**不订阅**，不浪费资源；滚动使用 `LazyColumn` + `key(card.key)`，避免每帧重组所有卡片；
- **不伪造**：任何 Provider 在无记录时必须发 `Empty`，在权限不足时发 `PermissionRequired`，在异常时发 `Error`；`Content` 中的数字只能来自实际存储；
- **卡片显隐/排序**：`HomeCardConfigRepository` 使用 `DataStore<Preferences>` 存 `List<String>` 顺序 + `Set<String>` 隐藏；首页"编辑卡片"界面只修改该偏好，不触碰业务数据；默认顺序：`LIFE_TIMELINE, TODAY_TASKS, FOCUS_OVERVIEW, LEDGER_SUMMARY, USAGE_STATS, LIFE_RECORDS, LIFE_NODES, DAILY_REVIEW, GROWTH_STATS, AI_ASSISTANT_ENTRY`；
- **AI 入口**：单独保留悬浮入口/卡片，只读 `hasApiKey`/运行状态；点击跳转现有 AI 流程，不把 Key 传入首页状态。

### G5. 主题、背景、深色模式与动画

- `CikeHomeTheme(darkTheme = isSystemInDarkTheme(), dynamicColor = true[Android12+], background: AppBackground)`：Material 3 `ColorScheme` + 自定义 typography/shape + 自定义 `LocalAppBackground`（全 App 背景可用渐变/图片/纯色 token）；所有卡片用 `MaterialTheme.colorScheme.surfaceContainer*` / `surfaceVariant`，**禁止硬编码色值**（ComposeCookBook 的教训）；
- 深色模式：`values-night` 只放平台主题/启动窗口；Compose 层由 `isSystemInDarkTheme()` 驱动，所有自定义颜色必须成对提供浅/深值；状态栏/导航栏用 `enableEdgeToEdge` + `WindowInsets.safeDrawing`；
- 动画："流畅但不过度"：列表项入场用 `animateItem()`/轻量 `fadeIn`，数值变化用 `animateFloatAsState` 短时（≤250ms），**禁止**每个卡片同时跑无限循环动画；尊重系统动画缩放（Compose 动画会遵循系统 animator duration scale；自写 `Animatable` 时用 `LocalMotionDurationScale` 或短路为 0）；
- 整 App 背景：由根 `ComposeView`/Activity 设置，首页与其它页面共享，避免首页单独铺背景造成切换闪烁。

### G6. 离线、权限、错误处理矩阵（验收需逐项覆盖）

| 卡片 | Loading | Empty | PermissionRequired | Error | 离线行为 |
|---|---|---|---|---|---|
| 人生时间轴 | 骨架 | 无记录 | — | 读取失败提示+重试 | 读本地存储正常 |
| 今日任务/目标 | 骨架 | 今日无任务 | — | 同上 | 本地 |
| 专注概览 | 骨架 | 今日未专注 | — | 同上 | 本地 |
| 记账摘要 | 骨架 | 本月/今日无收支 | — | 同上 | 本地；金额为 ¥0.00 属空态而非假数据 |
| 手机使用统计 | 骨架 | 今日无使用记录 | **无 Usage Access 权限** → 引导授权 | 读取失败 | 本地 SQLite 可读（有权限时） |
| 人生记录/节点/回顾/成长 | 骨架 | 各自空态 | — | 各自失败 | 本地 |
| 鲸鱼娘 AI 入口 | 状态加载中 | 未配置 Key → 引导配置（非 Error） | 无悬浮窗权限时显示状态提示 | 状态读取失败 | 本地；不请求网络 |
| 卡片显隐/排序 | — | — | — | 配置读取失败时回退默认顺序并提示 | 本地 DataStore |

### G7. 测试与验收建议

- **纯 JVM 单测**：`HomeAggregatorTest`（Fake Provider 注入 Loading/Empty/Permission/Error/Content，验证顺序/隐藏/单模块失败不影响其它卡片）；`MoneyFormatterTest`（CNY 默认、多币种扩展、金额分转元不丢精度）；`HomeTimeContextTest`（系统时区跨午夜、闰年/夏令时切换当日边界）；
- **Compose UI 测试**：用 Robolectric/Roborazzi 或设备测试验证 4 态渲染、卡片拖拽排序、深色/浅色、字号放大、中文长文本截断；
- **真机验收**：Android 10 与 Xiaomi 13（Android 14）至少各一台，验证返回手势、旋转/分屏、低端机滚动帧率、10 分钟长稳；UsageStats 权限拒绝/撤销后卡片必须进入 `PermissionRequired` 而不是空数据。

---

## H. 最终采用、备用、淘汰三个等级的选型结论

| 等级 | 项目 | 定位与使用方式 | 具体采用内容 | 明确不采用内容 | 触发条件/备注 |
|---|---|---|---|---|---|
| **采用** | **Android Architecture Samples** | **架构模式参考**（不是 UI 组件库） | ① 分层：UI → ViewModel(UiState) → Repository 接口 → 数据源；② 单向数据流：`StateFlow` + `combine` + `stateIn(WhileUiSubscribed)`；③ 密封类结果 → 扩展为首页 5 态；④ `SavedStateHandle` 保存筛选偏好；⑤ 统计纯函数 + JVM 单测模板；⑥ 安全基线（无多余权限、禁备份） | 不采用其 TODO 业务、不采用 Hilt 全家桶（改轻量 DI/手动注入）、不采用其 UI/主题/字体/图片、不照搬其吞错逻辑 | 仅复制/改写少量文件时保留 Apache-2.0 版权声明与许可证文本；新增 `THIRD_PARTY_NOTICES.md` |
| **备用** | **ComposeCookBook** | **组件灵感与局部重写素材** | ① `Charts.kt` 的折线/柱状/饼图绘制思路（用于成长统计、使用统计）；② `InterestTag` 标签结构（人生节点/分类）；③ `AnimatingFabContent` 动效思路（鲸鱼娘 AI 入口）；④ `VerticalListItem`/`Shimmer` 的卡片与占位样式；⑤ 主题 token 组织方式参考 | 不整体引入工程/31 模块/buildSrc；不引入 JitPack（FontAwesomeCompose/Flinger）、Play Services Ads/Maps、Media3、Lottie；**不复制任何图片、Lottie JSON、mp4、字体、品牌图标**；不照搬硬编码英文与 M2 代码；不复制 `ColorPicker.kt` 除非先核实上游许可 | 若实质复制某段 MIT 代码，保留 Gurupreet Singh 的 MIT 版权声明；Apache 头文件（fab/verticalgrid）保留 Apache 声明；所有组件均在 Stage 16 用 M3 重写并补测试 |
| **淘汰** | **CaveUI** | **不作为代码来源**（可保留为视觉灵感浏览） | 仅可人工参考 `CaveTheme` 的"主题 + 自定义 Spacing CompositionLocal"结构（如借鉴则按 MIT 保留版权声明并重写） | 不把 `registry/*.tsx` 的 800+ 片段当源码复制；不引入 `web/`、`.kiro/`、`.agents/`、`.github/skills`；不复制 `lanadel.png`、品牌 SVG；不采信其 679+ 组件宣传 | 原因：库实际仅 `CaveButton`；片段未编译且含未定义符号；单人维护/6 个月停更/无 Android CI；以"预览"冒充 Compose 渲染 |

### 最终一句话结论

**Stage 16 首页的架构采用 Android Architecture Samples 的分层与状态模式；界面与组件以 Jetpack Compose + Material 3 自研，成长统计图表等小件可参考 ComposeCookBook 的 Canvas 思路做重写并仅保留许可声明；CaveUI 淘汰，不直接复制任何代码或素材。**

### 后续动作建议（等待用户确认后再进行，本次审计到此停止）

1. 确认是否采用"无 Hilt 的轻量 ViewModel Factory + Provider 接口"方案（推荐；若要求严格照 Architecture Samples 可引入 Hilt）。
2. 确认首页卡片默认顺序、各业务模块 Provider 的数据来源（尤其 WebView `localStorage` 的只读暴露/迁移方案）。
3. 确认第三方声明文件与素材替换策略（不复制任何候选素材，图标用 Material Symbols/自有设计）。
4. 确认后再开启 Stage 16 正式开发任务书；本次不修改 Stage 15 工程，也不落地任何代码。

---

## 附录：审计产物与复现命令

### 审计产物

| 路径 | 说明 |
|---|---|
| `stage16-audit/repos/architecture-samples/` | 克隆快照（HEAD `ee66e15`，含本机构建 `app/build/` 产物） |
| `stage16-audit/repos/ComposeCookBook/` | 克隆快照（HEAD `fcef418`） |
| `stage16-audit/repos/CaveUI/` | 克隆快照（HEAD `2e72425`，含本机 `sample/build/` 产物） |
| `stage16-audit/caveui-build.log`、`arch-build.log`、`cookbook-build.log` | 构建日志 |
| `Stage16-模块1-首页开源选型与技术审计报告.md` | 本报告 |

### 复现命令（在克隆目录内）

```bash
# 公共环境（本审计机）
export JAVA_HOME=/home/user/tools/jdk17
export ANDROID_HOME=/home/user/tools/android-sdk
export ANDROID_SDK_ROOT=$ANDROID_HOME
export GRADLE_USER_HOME=/home/user/tools/gradle-home

# CaveUI
cd stage16-audit/repos/CaveUI && ./gradlew :sample:assembleDebug

# Android Architecture Samples
cd stage16-audit/repos/architecture-samples && ./gradlew :app:assembleDebug

# ComposeCookBook（本机 4GB 内存需覆盖 -Xmx6g；否则按原配置）
cd stage16-audit/repos/ComposeCookBook && ./gradlew :app:assembleDebug \
  -Dorg.gradle.jvmargs="-Xmx1900m -XX:MaxMetaspaceSize=768m -Dfile.encoding=UTF-8" \
  -Dkotlin.daemon.jvmargs="-Xmx1024m"
```

### 参考链接

- Android Architecture Samples：<https://github.com/android/architecture-samples>
- ComposeCookBook：<https://github.com/Gurupreet/ComposeCookBook>
- CaveUI：<https://github.com/Jumnert/CaveUI>
- Apache License 2.0：<https://www.apache.org/licenses/LICENSE-2.0>
- MIT License：<https://opensource.org/license/mit>
