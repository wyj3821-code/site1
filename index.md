# Stage 16 前置任务｜Stage 15「此刻」全量数据结构只读审计（整合版）
> 整合内容：原 5 份交付物（全量数据存储结构审计报告、多媒体附件存储审计报告、数据迁移风险清单、数据迁移方案建议、数据结构审计总表 CSV）合并为单一文件。
> 审计对象：`com.cike.app`（versionCode 17，versionName `1.3.0-stage15`，来自 `cike-android-stage15-source.zip`）｜审计日期：2026-12-20
> 审计性质：**只读静态源码审计**。未修改、未删除、未运行 Stage 15 工程，未编写迁移程序，未创建 Stage 16 工程；未连接真机，运行时实测项统一标注「待验证 / 待确认」。

## 文档目录

- 第一部分：Stage15-全量数据存储结构审计报告
- 第二部分：Stage15-多媒体附件存储审计报告
- 第三部分：Stage15-数据迁移风险清单
- 第四部分：Stage16-数据迁移方案建议
- 第五部分：Stage16-数据结构审计总表（CSV 原表 + 模块速览）

---

# 第一部分｜Stage15-全量数据存储结构审计报告

> 原独立文件：`Stage15-全量数据存储结构审计报告.md`（内容原样整合，仅调整标题层级归属）

> 审计对象：`cike-android-stage15-source.zip` 解压工程（`com.cike.app`，versionCode 17，versionName `1.3.0-stage15`）
> 审计日期：2026-12-20
> 审计性质：**只读静态源码审计**。未修改、未删除、未运行 Stage 15 工程，未创建 Stage 16 工程，未编写迁移程序，未连真机读取实际数据。
> 证据口径：本报告所有结论均标注源码位置（`index.html` 行号以解压后的 `android/app/src/main/assets/web/index.html` 为准；Kotlin 类位于 `android/app/src/main/kotlin/com/cike/app/`）。**未在真机核验的数据现状统一标「待验证 / 待确认」**，不将源码推断写成已观测事实。

---

## 0. 执行摘要

### 0.1 一句话结论

Stage 15 是**单 Activity + WebView 壳应用**：业务主数据几乎全部集中在 WebView `localStorage` 的单键 `cike_web_v3`（一个大型 JSON，**内部没有 schema 版本号**）；照片/背景图存于 WebView IndexedDB `cike_media`；手机使用统计存于原生 SQLite `cike_usage.db`；提醒计划、Root 快照、全局悬浮窗状态、加密 API Key 存于 7 个 `SharedPreferences` 文件；恢复前保护备份存于应用私有 `files/protection_backups/*.zip`。**没有 Room、没有 DataStore、没有独立 JSON 数据文件、没有外部存储写入。**

内置「备份」ZIP（格式 `cike-backup` v5）只覆盖 Web 层 `state` + 少量 extras + IndexedDB 全部 `files` 对象，**不包含任何原生 SQLite / SharedPreferences / Keystore / 保护备份目录数据**，且媒体总量超过 **120 MB** 会直接中止、不生成备份。

### 0.2 核心计数（源码可确认）

| 指标 | 数量 | 说明 |
|---|---:|---|
| 持久化存储引擎 / 容器 | 6 类核心 | ① WebView localStorage（LevelDB）② WebView IndexedDB ③ 原生 SQLite ④ SharedPreferences（7 个文件）⑤ Android Keystore（1 个密钥别名）⑥ 应用私有文件目录（保护备份 ZIP） |
| 非应用自有导出渠道 | 1 类 | SAF「另存为」导出备份 ZIP / CSV / 单张照片到用户选择位置（非应用私有存储，现状待验证） |
| 仅运行时瞬态（不落盘） | 1 类 | `aiMessages` 内存消息、undo 快照、待保存照片 ID、账本草稿对象、鲸鱼娘 AI 动作状态、粘贴板式错误提示等 |
| 数据库 | 2 个（另 1 个键值库） | SQLite `cike_usage.db`（1 库 1 表）；IndexedDB `cike_media`（1 库 2 个 object store）；WebView localStorage（9 个 `cike*` 键） |
| 业务数据集合 | 13 个数组 + 1 个 settings 对象 | 顶层 8 个数组（records/goals/actions/focusSessions/lifeNodes/aiMemory/aiHistory/aiCost）+ ledger 5 个数组（accounts/categories/transactions/budgets/recurring） |
| settings 字段 | 默认 34 个 + 清洗层额外识别 2 个 = 36 个 | `aiKey` 在 Android 链路不落 localStorage（历史遗留与降级场景除外） |
| SharedPreferences 文件 / 键 | 7 个文件 / 25 个键 | 见 §8 |
| 内置备份格式 | `cike-backup` v5（兼容 v4 JSON） | ZIP store 模式，含 CRC32 + 附件校验和 + 清单 |
| 本地 state schema 版本号 | **无** | 仅备份有 `manifest.version=5`；数据库有 `DB version=1`、IndexedDB `version=2` |
| 软删除实体 | 仅 `records.deletedAt` 1 种 | 其余为硬删或 `status`/`archived` 状态字段 |
| 用户可迁移附件类型 | 仅图片（记录照片、背景图、缩略图） | **未发现视频/录音/语音/PDF/Word/TXT 等附件支持** |

### 0.3 最高优先级审计发现（摘要）

1. **内置备份不覆盖原生数据**：`cike_usage.db`（手机使用统计）、`cike_usage_prefs`、`cike_root_read`、`cike_native_reminders`、`cike_ai_overlay`（含悬浮窗独立消息与待结算 token 成本）、`cike_ai_overlay_window`、`cike_ai_overlay_runtime`、`cike_secure` 均不在 v5 ZIP 中（`buildBackup` 1945–2000、`extrasSnapshot` 1925–1936）。
2. **API Key 不可导出、不可跨机解密**：`cike_secure` 仅存 Keystore AES-GCM 密文（`SecureSecretStore.kt`），Keystore 别名 `cike.ai.key.v1` 的密钥不可导出；备份也显式 `delete safe.settings.aiKey`（`buildBackup` 1946–1948）。迁移到 Stage 16 必须由用户重新输入 Key。
3. **系统备份/换机迁移不可依赖**：Manifest `allowBackup="false"`，`dataExtractionRules` 仅 exclude root，`fullBackupContent="false"`；卸载即清空应用私有数据（含 WebView LevelDB/IndexedDB）。
4. **媒体上限 120 MB 会让内置备份直接失败**：`buildBackup` 发现累计附件 >120 MB 直接抛错、不生成文件（1955–1981）；全部附件一次性读入内存 + 转 base64 经桥传输（`saveBlobToDevice` 1851–1886），低内存机存在 OOM 风险。
5. **「清空所有本地数据」不清原生层全部数据**：`hardResetAppData`（2416–2478）清 `cike*` localStorage、IndexedDB、API Key、保护备份、提醒闹钟，但**不清** `cike_usage.db`、`cike_usage_prefs`、`cike_root_read`、`cike_ai_overlay_window`、`cike_ai_overlay_runtime`，且 `clearAiOverlayData` 保留 `cike_ai_overlay.config`（含 `context` 120000 字符）。清空后仍可能残留个人数据与旧配置（`hardResetAppData` 2438–2449、`AiOverlayStore.clearHistoryAndUsage` 65–72）。
6. **无统一 schema 版本与多副本**：state 无版本号；旧键 `cike_web_v1/v2` 迁入后不删除；AI 最近对话同时存在于 `state.aiHistory`（仅留最近 100 条）、`cike_ai_overlay.config.recentHistory`（≤30 条）、`cike_ai_overlay.messages`（≤30 条），存在截断与重复；手机使用历史最多滚动保留 90 天。
7. **敏感明文**：本地 localStorage / SharedPreferences 中除 API Key 外全部为明文，包括 AI 对话与记忆、账本、记录、使用统计包名、全局悬浮窗 `context`（可能含用户授权范围内的时间/任务/记录/账本摘要）、位置坐标 `bubble_x/bubble_y` 等；旧版遗留明文 `aiKey` 在迁移失败时会残留在 localStorage（`migrateLegacyAiKey` 4766–4780）。

---

## 1. 审计对象与版本信息

| 项 | 值 | 证据 |
|---|---|---|
| 应用名 | 此刻 | `AndroidManifest.xml` / `strings.xml` |
| applicationId / namespace | `com.cike.app` | `android/app/build.gradle.kts` |
| versionCode / versionName | 17 / `1.3.0-stage15` | `build.gradle.kts` |
| minSdk / targetSdk | 29 / 35（smoke 28） | `build.gradle.kts` |
| 构建工具 | AGP 8.7.3 / Kotlin 2.0.21 / Gradle 8.9 | 工程 Gradle 配置 |
| release 混淆 | `isMinifyEnabled = false` | `build.gradle.kts` |
| 系统备份 | `allowBackup="false"`、`dataExtractionRules` 仅 exclude root、`fullBackupContent="false"` | `AndroidManifest.xml`、`res/xml/data_extraction_rules.xml` |
| 权限 | `INTERNET`、`POST_NOTIFICATIONS`、`RECEIVE_BOOT_COMPLETED`、`SYSTEM_ALERT_WINDOW`、`FOREGROUND_SERVICE`、`FOREGROUND_SERVICE_SPECIAL_USE`、`PACKAGE_USAGE_STATS` | `AndroidManifest.xml`；**无 CAMERA、无 RECORD_AUDIO、无存储读写权限** |
| 前端载体 | 单文件 `assets/web/index.html`（约 560 KB，内联全部 HTML/CSS/JS） | 文件属性 |
| 原生类 | `MainActivity`、`HostBridge`、`HostProtocol`、`AiOverlayService`、`AiOverlayStore`、`WhaleCharacterView`、`UsageStatsRepository`、`RootReadGateway`、`RootOutputParser`、`ReminderScheduler`、`ReminderReceiver`、`BootReceiver`、`NotificationHelper`、`PermissionCoordinator`、`BackupVault`、`SecureSecretStore` | `kotlin/com/cike/app/` |

> 审计限制：ZIP 解压工程只含源码、资源与 Gradle 配置，不含已打包 APK、不含真机数据。所有 `/data/data/com.cike.app/...` 运行时具体子目录名/文件大小/记录条数均属**待真机只读核验**。

---

## 2. 存储架构总览

### 2.1 分层结构

```
┌────────────────────────── App 进程（com.cike.app，私有沙箱）──────────────────────────┐
│                                                                                         │
│  WebView（appassets.androidplatform.net 本地资产）                                       │
│  ├─ localStorage（LevelDB）: cike_web_v3（主状态 JSON）+ 8 个状态/草稿/旧版键           │
│  └─ IndexedDB: cike_media v2                                                           │
│        ├─ objectStore[files]          : 原图 Blob（photo_*/bg_*）+ 缩略图 Blob（thumb_*）│
│        └─ objectStore[restoreJournal] : key='current'，导入前全量快照                    │
│                                                                                         │
│  原生 SharedPreferences（/data/data/com.cike.app/shared_prefs/*.xml，7 个文件）           │
│  ├─ cike_ai_overlay        : 悬浮窗 config / messages / pending_usage                   │
│  ├─ cike_ai_overlay_window : dock / collapsed / bubble_x / bubble_y / pet_dock          │
│  ├─ cike_ai_overlay_runtime: desired / last_error                                       │
│  ├─ cike_secure            : API Key 的 iv / ciphertext / version                      │
│  ├─ cike_usage_prefs       : last_refresh / last_range                                  │
│  ├─ cike_root_read         : enabled / state / last_checked / last_collected / snapshot │
│  └─ cike_native_reminders  : plan_json / plan_ids / focus_at / review_enabled / review_time│
│                                                                                         │
│  原生 SQLite: /data/data/com.cike.app/databases/cike_usage.db → 表 usage_daily（1 张）   │
│  应用私有文件: /data/data/com.cike.app/files/protection_backups/cike-protect-*.zip（≤20）│
│  Keystore: 别名 cike.ai.key.v1（AES/GCM，不可导出；密钥材料位于系统 Keystore）            │
│                                                                                         │
│  SAF 导出（用户选择位置，应用不持有）: cike-backup-*.zip / cike-bills-*.csv / photo_*.*   │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 存储容器清单（数量口径）

| # | 存储方式 | 容器 | 持久 | 由谁读写 | 内置备份是否覆盖 | 「清空数据」是否清除 | 运行时具体位置 / 备注 |
|---|---|---|---|---|---|---|---|
| 1 | WebView localStorage | LevelDB | 是 | Web 层 | 是（仅已知键快照 + 主 state） | 是（`cike*` 前缀全删） | `/data/data/com.cike.app/app_webview/Default/Local Storage/leveldb/`（**待真机确认实际目录名**） |
| 2 | WebView IndexedDB | `cike_media` v2 | 是 | Web 层 | 仅 `files` store（不含 `restoreJournal`） | 是（整库删除） | `/data/data/com.cike.app/app_webview/Default/IndexedDB/<origin>.indexeddb.leveldb/`（**待真机确认**） |
| 3 | 原生 SQLite | `cike_usage.db` | 是 | 原生 `UsageStatsRepository` | **否** | **否** | `/data/data/com.cike.app/databases/cike_usage.db`（可能带 `-journal`） |
| 4 | SharedPreferences | 7 个 XML 文件、25 个键 | 是 | 原生 / 悬浮窗服务 / 桥 | **否** | **仅 1 个文件**（`cike_secure` 的 Key） | `/data/data/com.cike.app/shared_prefs/<name>.xml` |
| 5 | Android Keystore | 别名 `cike.ai.key.v1` | 是 | 原生 `SecureSecretStore` | 否 | 删除别名/Key | 系统 Keystore，密钥材料不可导出 |
| 6 | 应用私有文件 | `files/protection_backups/*.zip` | 是 | 原生 `BackupVault` | 否 | 是（`clearProtectionBackups`） | `/data/data/com.cike.app/files/protection_backups/`，≤20 个，原子写+fsync |
| 7 | SAF 外部文档（导出用） | 用户选择的任意 DocumentProvider | 是（应用外） | 原生 `exportDocument` | — | 否 | 路径由用户选择（下载目录/网盘等），**待确认实际散落位置** |
| 8 | 运行时内存 | JS 变量 / 服务字段 | 否 | 进程 | 否 | — | `aiMessages`、undo、`_pendingRecordPhotoId`、`ledgerDraft`、`overlayAccountDraft` 内存态、鲸鱼娘表情、`pendingAiRequestId` 等 |

> 本报告「实际多少种存储方式」口径：**6 类持久化应用数据容器**（WebView localStorage、IndexedDB、SQLite、SharedPreferences、Keystore、应用私有文件）+ **1 类外部导出落盘**（SAF）+ **1 类纯内存瞬态**。不存在 Room、DataStore、JSON 文件、外部存储（`getExternalFilesDir` 等）或第二个 SQLite 数据库。

### 2.3 原生存储实现证据

- SharedPreferences 名称均在 Kotlin 中硬编码：`AiOverlayStore`（`cike_ai_overlay`）、`AiOverlayService`（`cike_ai_overlay_window` / `cike_ai_overlay_runtime`）、`SecureSecretStore`（`cike_secure`）、`UsageStatsRepository`（`cike_usage.db`、`cike_usage_prefs`）、`RootReadGateway`（`cike_root_read`）、`ReminderScheduler`（`cike_native_reminders`）。
- 未发现 `getExternalFilesDir()` / `Environment.getExternalStorageDirectory()` / `MediaStore` 写入 / `getCacheDir()` 业务文件 / `DataStore` / `Room` / `SQLiteOpenHelper` 其他子类。

---

## 3. 数据库、表、重要数据对象总清单

### 3.1 真正的数据库与表 / 对象存储

| 数据库/引擎 | 版本 | 表 / store / 键空间 | 主键 / Key | 行/对象内容 | 软删除 | 行上限 | 是否进 v5 备份 |
|---|---|---|---|---|---|---|---|
| SQLite `cike_usage.db` | 1（无 onUpgrade 迁移逻辑） | 表 `usage_daily` | 复合主键 `(package_name, day)` | 应用包名、本地日、前台毫秒、进入次数、最后使用时间、更新时间 | 无（按天物理删除，滚动保留 90 天） | 包数 × ≤90 天（理论无硬上限） | **否** |
| IndexedDB `cike_media` | 2（升级只建 `restoreJournal`） | objectStore `files` | out-of-line key 字符串（`photo_*` / `bg_*` / `thumb_*`） | 原图 Blob（原字节、原 MIME）、缩略图 Blob（JPEG） | 无 | 总媒体 ≤120 MB 才能走内置备份；IDB 本身仅受配额限制 | **是（全部键，含缩略图与孤立文件）** |
| IndexedDB `cike_media` | 2 | objectStore `restoreJournal` | key 固定 `'current'` | `{ localSnapshot, mediaSnapshot, phase, ... }` 导入恢复日志 | 提交/回滚后删除 | 1 条 | **否** |
| WebView localStorage（LevelDB） | 无 | 9 个 `cike*` 键 | 键名 | 见 §5 | — | 受 WebView 存储配额限制 | 主 state + 部分 extras；v1/v2 不在 manifest 但处于 `localStorage` 快照内？**否**（仅 `state.json`+`extras.json`） |

### 3.2 重要数据对象与上限

| 集合/对象 | 所在位置 | 条数上限（导入校验/运行截断） | 说明 |
|---|---|---:|---|
| `state.settings` | `cike_web_v3.settings` | 34 默认 + 2 清洗识别字段 | 全局配置对象（§4.1） |
| `state.records` | `cike_web_v3.records` | 50,000（导入）；单条 text ≤20,000（`MAX_TEXT`）；tags ≤50（导入） | 人生记录 + 每日回顾共用；唯一有软删除的实体 |
| `state.goals` | `cike_web_v3.goals` | 5,000；每目标 stages ≤200、checkins ≤5,000、history ≤100（运行时 50）、st.linkedActions ≤200 | 长期/短期目标 + 习惯 |
| `state.actions` | `cike_web_v3.actions` | 10,000 | 清单任务 |
| `state.focusSessions` | `cike_web_v3.focusSessions` | 50,000 | 已完成专注记录 |
| `state.lifeNodes` | `cike_web_v3.lifeNodes` | 10,000 | 人生节点 |
| `state.aiMemory` | `cike_web_v3.aiMemory` | 2,000 | AI 长期记忆 |
| `state.aiHistory` | `cike_web_v3.aiHistory` | 运行时 100（`aiPush` slice(0,100)）；导入上限 500 | AI 对话历史（最近 N 条） |
| `state.aiCost` | `cike_web_v3.aiCost` | 100,000（注释称不截断，实际导入校验上限 100,000） | AI 成本记录（无 `id` 字段） |
| `state.ledger.accounts` | `cike_web_v3.ledger.accounts` | 500 | 账户 |
| `state.ledger.categories` | `cike_web_v3.ledger.categories` | 500 | 收支分类 |
| `state.ledger.transactions` | `cike_web_v3.ledger.transactions` | 100,000 | 账单流水 |
| `state.ledger.budgets` | `cike_web_v3.ledger.budgets` | 1,000；`categoryId` 唯一（null 表示总预算，导入查重） | 月度预算 |
| `state.ledger.recurring` | `cike_web_v3.ledger.recurring` | 1,000 | 周期记账模板 |
| `settings.favoriteQuotes` | `settings` 内数组 | 200；单条 ≤500 | 每日一句收藏 |
| SharedPreferences 25 键 | 7 个 XML | 见 §8 | 含 AI 悬浮窗、提醒、Root、使用统计元数据、加密 Key |
| `usage_daily` | `cike_usage.db` | 每个包最多滚动 90 天 | 手机使用统计 |
| `files` 媒体对象 | IndexedDB | 无对象数硬上限；备份总量 ≤120 MB | 原图 + 缩略图 |
| `restoreJournal` | IndexedDB | 1 条 | 恢复过程事务日志 |
| `protection_backups/*.zip` | 私有目录 | 20 个（`BackupVault.MAX_BACKUPS`）；单个 base64 ≤180M 字符 | 历史保护备份（完整 v5 ZIP） |

### 3.3 ID 生成与通用规则

- **ID 规则**：`uid()` 基于 `Date.now().toString(36)` + 随机串；运行时未做碰撞重试；导入清洗用 `idAllocator()` 按实体类型命名空间去重（`acc/cat/goal/stage/act/rec/...`），若重复 ID 被引用（goal/action/stage、account/category/budget/transaction/recurring 等）则拒绝导入（`duplicateIdRefConflicts`），否则重分配并计数（`sanitizeImportedState` 1692–1705）。安全 ID 白名单正则 `^[A-Za-z0-9_\-:.]{1,120}$`（1369）。
- **时间格式混用**：
  - 毫秒时间戳（`Date.now()`）：`records.eventAt/createdAt/deletedAt`、`goals.createdAt/updatedAt/history.at`、`actions.createdAt`、`focusSessions.at`、`lifeNodes.createdAt`、`aiHistory.at`、`aiCost.at`、`aiMemory.createdAt`、`transactions.createdAt/updatedAt`、`cike_ai_overlay.messages.at`、`pending_usage.at`、usage `last_time_used/updated_at`、reminders `triggerAt` 等。
  - 本地日期字符串 `YYYY-MM-DD`（`todayStr()`/`fmtDate` 按设备本地时区）：`actions.date`、`actions.postponedTo`、`goals.dueDate`、`goals.checkins[].date`、`lifeNodes.date`、`transactions.date`、`usage_daily.day`、`lastReviewPromptDate`、`cike_last_splash` 的日期部分、`plan_json` 的日期等。
  - 本地时间字符串 `HH:mm`：`transactions.time`、`dailyReviewTime`、`review_time`。
  - 月份字符串 `YYYY-MM`：`recurring.lastExecutedMonth`、`cike_usage_prefs.last_range` 起止日期。
- **金额**：账本统一用「元」为单位的 JS `Number`（浮点）存储；写入前经 `cents()`→`yuan()` 四舍五入到分（如 `save-ledger` 7289–7291）；没有 `currency` 字段（全 CNY）；AI 成本另存 `costUsd`（USD）与 `cost`（按 `usdRate` 折算的 CNY），并保留 `usdRate/priceInput/priceOutput` 快照。
- **版本号**：全局 state 无版本号；IDB、SQLite 有数据库版本；备份有 `manifest.version`；各实体无 `version/rev` 字段。
- **软删除**：仅 `records.deletedAt`（非 0 表示在回收站；回收站可恢复或永久删除；普通列表/统计/每日回顾均过滤 `!deletedAt`）；`accounts.archived` 为归档而非删除；`goals.status` 含 `abandoned/archived`；其余为硬删除，操作后短暂提供内存 undo。

---

## 4. 主状态 `cike_web_v3` 数据结构

位置：WebView localStorage 键 `cike_web_v3`；读写封装 `loadState` / `saveState` / `commitState`（2922–3010 附近）；旧键 `cike_web_v1`、`cike_web_v2` 仅在 v3 不存在时被读取迁移，**读取后不删除**（`loadState` 2922–2945）。

顶层结构：

```json
{
  "settings": {},
  "records": [],
  "goals": [],
  "actions": [],
  "focusSessions": [],
  "lifeNodes": [],
  "aiMemory": [],
  "aiHistory": [],
  "aiCost": [],
  "ledger": {
    "accounts": [],
    "categories": [],
    "transactions": [],
    "budgets": [],
    "recurring": []
  }
}
```

### 4.1 `settings` 全字段表

| 字段 | 类型 | 默认值 / 取值 | 用途模块 | 敏感性 | 迁移备注 |
|---|---|---|---|---|---|
| `birthDate` | string `YYYY-MM-DD` | `'1995-01-01'` | 首页/统计（人生时间层） | 高（个人生日） | 按本地日期保留，不重算时区 |
| `lifeExpectancy` | int | `80`（1–150） | 首页/统计 | 中 | 直接迁移 |
| `theme` | enum | `system` / `light` / `dark`，默认 `system` | 全局/设置 | 低 | 直接迁移 |
| `bgId` | string / null | `null`；指向 IndexedDB `bg_*` ID | 全局背景 | 低 | 需同时迁移媒体并校验存在性 |
| `aiKey` | string | `''`；Android 正常应为空（Key 在 `cike_secure`） | AI 助手 | **极高** | **禁止写入迁移包**；Stage 16 存 Keystore；若发现非空明文仅报告不导出 |
| `aiBaseUrl` | string URL | `https://api.deepseek.com` | AI 助手 | 中（含服务商/代理线索） | 迁移设置，Key 重新输入 |
| `aiModel` | string | `deepseek-flash` | AI 助手 | 低 | 直接迁移 |
| `aiModelStrong` | string | `''` | AI 助手（强模型） | 低 | 直接迁移 |
| `favoriteQuotes` | string[] | `[]`（≤200 条，单条≤500） | 首页每日一句 | 低 | 直接迁移 |
| `splashFrequency` | enum | `daily` / `always` / `6h` / `off`，默认 `daily` | 开屏 | 低 | 直接迁移 |
| `showRemaining` | bool | `true` | 首页 | 低 | 直接迁移 |
| `dailyReviewTime` | string `HH:mm` | `'21:30'` | 每日回顾提醒 | 低 | 直接迁移；提醒需重建 |
| `dailyReviewEnabled` | bool | `false` | 每日回顾提醒 | 低 | 直接迁移；提醒需重建 |
| `lastReviewPromptDate` | string `YYYY-MM-DD` / `''` | `''` | 每日回顾防重复提醒 | 低 | 直接迁移（历史行为字段） |
| `autoPauseFocus` | bool | `true` | 专注 | 低 | 直接迁移 |
| `ambientType` | enum | `off` / `rain` / `tick`，默认 `off` | 专注白噪音 | 低 | 直接迁移 |
| `timeGranularity` | enum | `second` / `10s` / `minute`，默认 `second` | 首页时间显示 | 低 | 直接迁移 |
| `awayReminder` | bool | `true` | 首页/使用统计提示 | 低 | 直接迁移 |
| `showUsefulRatio` | bool | `true` | 统计/使用页 | 低 | 直接迁移 |
| `aiProxy` | string URL / `''` | `''`（仅 http/https） | AI 助手 | 中（代理地址） | 直接迁移；可清除 |
| `motionLevel` | enum | `full` / `soft` / `off`，默认 `full` | 动效 | 低 | 直接迁移 |
| `fxBackground` | bool | `true` | 动效 | 低 | 直接迁移 |
| `fxGlass` | bool | `true` | 动效 | 低 | 直接迁移 |
| `fxHaptic` | bool | `true` | 动效 | 低 | 直接迁移 |
| `fxDataAnim` | bool | `true` | 动效 | 低 | 直接迁移 |
| `fxOverlayAnim` | bool | `true` | 动效 | 低 | 直接迁移 |
| `fxFocusAmbient` | bool | `true` | 专注氛围 | 低 | 直接迁移 |
| `pet` | object（9 字段） | 见 §4.1.1 | 鲸鱼娘桌面伙伴 | 低 | 直接迁移 + 可选项重置布局 |
| `nativeReminders` | object（4 字段） | 见 §4.1.2 | 设置/提醒 | 低 | 直接迁移；到 Stage 16 重建提醒 |
| `aiReadScopes` | object<string,bool> | `{}`（清洗保留至多 60 项） | AI 权限 | 中 | 见下方「口径矛盾」说明；迁移时显式规则化 |
| `aiWriteScopes` | object<string,bool> | `{}`（空=写入全开） | AI 权限 | 中 | 直接迁移并转成 Stage 16 权限模型 |
| `aiRequireConfirm` | bool | `true` | AI 写操作确认 | 低 | 直接迁移 |
| `aiAllowHistory` | bool | `false` | AI 远程请求携带历史授权 | 中 | 直接迁移 |
| `usdToCny` | number | `7.2`（0.01–99） | AI 成本折算 | 低 | 直接迁移 |
| `aiRemoteNoticeAccepted` | bool（仅清洗层保留） | `true/false` | AI 远程说明已确认 | 中 | 不统一出现在默认对象；迁移可按需保留/重置为 false 让用户重新知情 |
| `aiPriceTable` | object（仅清洗层保留） | `{}` | AI 自定义模型单价表（无 UI 入口） | 低 | 原样保留未知字段 |

**口径矛盾（源码级）**：`DEFAULT_STATE` 注释写 `aiReadScopes: {} // 读取范围，空对象 = 全开`，但 `aiScopeOn` 实现为读取默认全关（`return !!(map && map[id] === true)`，行 5433–5434）；写入默认全开（`!map || map[id] !== false`）。实际行为以 `aiScopeOn` 函数为准：**读取默认全部关闭，用户逐项开启才保存 `true`**。迁移时需保留该语义或明确升级为 Stage 16 显式权限勾选。

#### 4.1.1 `settings.pet`（鲸鱼娘角色/桌面伙伴设置）

| 字段 | 类型 | 默认 | 取值约束 |
|---|---|---|---|
| `autoCollapse` | bool | `true` | — |
| `collapseSeconds` | int | `30` | 10–300（秒） |
| `hidePercent` | int | `70` | 40–85 |
| `defaultDock` | enum | `'right'` | `right` / `left` |
| `opacity` | int | `100` | 30–100 |
| `size` | int | `132` | 80–220 |
| `animStrength` | int | `100` | 40–150 |
| `animMode` | enum | `'soft'` | `full` / `soft` / `off` |

#### 4.1.2 `settings.nativeReminders`

`{ tasks:false, goals:false, life:false, focus:false }`（均 bool）。控制任务/目标/人生节点/专注是否发 Android 本地系统提醒（`ReminderScheduler`），与 `dailyReviewEnabled` + `dailyReviewTime` 共同决定计划。

### 4.2 `records`（人生记录 / 每日回顾，模块 7 + 9）

| 字段 | 类型 | 必填/默认 | 主键/关联 | 建/改时间 | 软删除 | 说明与风险 |
|---|---|---|---|---|---|---|
| `id` | string | 是 | 主键（全局按 `rec` 命名空间） | — | — | `uid()`；导入可重分配 |
| `text` | string | 是，≤20,000 | — | — | — | 纯文本；渲染层转义；每日回顾按固定前缀解析（见 §4.2.1） |
| `eventAt` | number（ms） | 是 | — | 事件发生时间 | — | 可编辑，可 ≠ createdAt；列表按此倒序、年份/「那年今日」按本地日 |
| `createdAt` | number（ms） | 是 | — | 创建时间 | — | **无 `updatedAt`**，编辑不改时间戳 |
| `tags` | string[] | `[]`，≤50 | — | — | — | 记录搜索/筛选，无单独标签表；无规范化大小写 |
| `fav` | bool | `false` | — | — | — | 收藏标记 |
| `photoId` | string / null | `null` | → IndexedDB `files[photoId]` + `files['thumb_'+photoId]` | — | — | 每条记录最多 1 张图片；允许共享（导入或异常）；媒体缺失会导致占位/裂图 |
| `kind` | enum | `'quick'` | — | — | — | `quick` \| `daily_review` |
| `deletedAt` | number（ms）/ 0 / null | 无 | — | 删除时间 | **是** | 非 0 在回收站；`renderRecordsOverlay` 过滤 `!r.deletedAt`；回收站保留引用所以附件不清理 |

写入流程（证据：`save-record`/`edit-record`/`del-record`/`restore-record`/`purge-record` 7700–7830；`saveMediaWithThumb` 3158–3170；`scheduleMediaCleanup` 2614–2626）：新建时先把照片写入 IDB 并放内存 `_pendingRecordPhotoId`，保存记录后写入 `photoId`；取消/替换会删临时图；删除记录先设 `deletedAt` 并保留附件，8 秒撤销期后仅对**永久删除**触发附件清理，且 `mediaInUse(id)` 会检查 `settings.bgId` 与所有 `records`（含回收站）防止误删共享附件；回收站「永久删除」不可恢复。

#### 4.2.1 每日回顾的存储格式（模块 9）

- 实体：`records` 中 `kind === 'daily_review'` 的一条记录，**没有独立表/独立键**。
- 唯一性：弱约束——`renderReviewOverlay` 和 `checkDailyReview` 只查找 `eventAt` 本地日 == 今天且 `!deletedAt` 的首条；同一天可以存在多条已删除回顾（回收站），不同天可有多条。无数据库级唯一键。
- 文本编码：`今天值得记住：<thing>\n感受：<feel>\n变化：<change>`；`extractReview()` 逐行前缀解析；`save-review` 时重新拼接。**风险**：若用户输入含换行，或历史文本被编辑/截断，解析会丢段/错位；原文仍是唯一事实源。`createdAt` 为保存时间，`eventAt` 保存当天。
- 提醒：`dailyReviewEnabled` + `dailyReviewTime` + `lastReviewPromptDate`（当天已提醒标记，防重复）；Android 侧 `cike_native_reminders.review_enabled/review_time` 由 `syncDailyReviewReminder` 同步；到点由 `ReminderReceiver` 通知，点击打开回顾。备份中包含 `state.records` 与 `settings`，不含原生提醒计划（可重建）。

### 4.3 `goals`（目标与习惯，模块 2 相关）

| 字段 | 类型 | 默认/取值 | 关联/说明 |
|---|---|---|---|
| `id` | string | 必填 | 主键（命名空间 `goal`） |
| `title` | string | ≤500 | — |
| `kind` | enum | `'long'` / `'habit'`（旧版 `'daily'` 迁为 `habit`） | 旧 `daily` 目标在 `migrateState` 转为 actions 或 habit，需核对运行历史 |
| `horizon` | enum | `'long'` / `'short'`（旧 `add-long` 无字段时默认 long） | 短期目标有 `dueDate` |
| `status` | enum | `active` / `paused` / `abandoned` / `archived`，默认 `active` | 非软删除；历史保留 |
| `commitment` | bool | `false` | 正式承诺标记 |
| `progress` | int 0–100 | `0` | 自动或手动 |
| `progressManual` | bool | `false` | true 时不随阶段/关联任务变化 |
| `note` | string | `''`，≤4000 | 备注 |
| `stages` | object[] | `[]`，≤200 | 每项 `{ id, title≤500, done:bool, linkedActions:string[]≤200 }`；**order 即数组顺序**；`linkedActions` 是动作 ID 数组（冗余关联，删除动作/阶段时不一定反向清理，存在悬空风险） |
| `dueDate` | string / `''` | `YYYY-MM-DD` | 仅短期目标 UI 设置 |
| `recurrence` | string / null | `daily` / `weekly` / `monthly` 或 null（习惯） | 习惯周期，无复杂 RRULE |
| `checkins` | object[] | `[{date:'YYYY-MM-DD'}]`，≤5000 | 习惯打卡；运行时按 `date` 去重（切换）但导入清洗只过滤合法日期不查重，可能重复日期 |
| `createdAt` / `updatedAt` | number（ms） | 必填 | 每次 `pushHistory`/打卡更新 `updatedAt`；部分操作（如加阶段）会更新 |
| `history` | object[] | `[{at:number, text≤500}]`，运行时 `slice(0,50)`，导入上限 100 | 目标变更时间线（非全量审计日志，早期被截断） |

### 4.4 `actions`（清单任务，模块 2）

| 字段 | 类型 | 默认/取值 | 关联/说明 |
|---|---|---|---|
| `id` | string | 必填 | 主键（命名空间 `act`） |
| `title` | string | ≤500 | — |
| `date` | string `YYYY-MM-DD` | 必填（非法时清洗为今天） | 计划日期（本地日）；`todayActions` 按此筛选 |
| `status` | enum | `pending` / `done` / `dropped`，默认 `pending` | dropped 为软放弃状态，不展示为活动任务但保留在数组 |
| `postponedTo` | string `YYYY-MM-DD` / null | `null` | `postponeAction` 同时改 `date` 和 `postponedTo`；未记录顺延次数 |
| `goalId` | string / null | `null` | → `goals.id`；目标删除时置 null，动作编辑时校验存在 |
| `stageId` | string / null | `null` | → 所属 goal 的 `stages[].id`；阶段删除时清 null，切换目标时清 null；运行时弱引用 |
| `commitment` | bool | `false` | 承诺标记（默认 false；表单是否可改以 UI 为准） |
| `createdAt` | number（ms） | 必填 | **无 updatedAt**；完成/顺延/改标题不改时间 |

### 4.5 `focusSessions`（专注记录，模块 3）

| 字段 | 类型 | 默认/取值 | 说明 |
|---|---|---|---|
| `id` | string | `uid()` | 主键 |
| `at` | number（ms） | 结束时刻 | 完成/提前结束专注时写入；无独立开始时间字段（只能由 `at - sec*1000` 推） |
| `mode` | enum | `quiet` / `music` / `free` | 模式；音乐/白噪音设置另存 settings |
| `sec` | number | 实际专注秒数 `used = durationSec - remainingSec`；仅当 `used >= 60` 才写入历史（`finishFocus` 4200–4208）；否则静默结束不落记录 | 专注秒数 |
| `distractions` | number | 分心次数（≥0） | 专注页 `add-distraction` 累加 |
| `feeling` | string | 结束感受（可空） | 专注结束弹层填写 |

运行时专注状态另存在 `cike_focus_state`（见 §5）；进行中的专注不写入 `focusSessions`，直到完成/结束时落盘。备份 extras 保存 `focus` 快照；恢复时若备份中处于 running 会询问用户是否继续计时。

### 4.6 `lifeNodes`（人生节点，模块 8）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `id` | string | 是 | 主键 |
| `title` | string | 是 | 节点标题（如大学毕业） |
| `date` | string `YYYY-MM-DD` | 是 | 节点日期；列表按字符串倒序 |
| `desc` | string | 否 | 描述（可空） |
| `createdAt` | number（ms） | 是 | 创建时间；无 updatedAt；编辑只改 title/date/desc |

硬删除（`del-node`，无回收站），删除前有 appConfirm；不级联其它数据。

### 4.7 `aiMemory` / `aiHistory` / `aiCost`（模块 10）

#### 4.7.1 `aiMemory`（AI 长期记忆）

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | string | 主键；删除为硬删（`del-ai-memory`） |
| `text` | string | 记忆内容（上限清洗 safeText 20,000；单条 UI 可能更短） |
| `createdAt` | number（ms） | 创建时间；无 updatedAt |

上限 2,000 条（`importLimitViolations` 校验；运行时保存时可能 slice，见 `state.aiMemory = state.aiMemory.slice(0, 2000)` 附近）。

#### 4.7.2 `aiHistory`（AI 对话历史）

| 字段 | 类型 | 说明 |
|---|---|---|
| `role` | `'user'` \| `'bot'`（悬浮窗内部用 `assistant`，桥接合并时转换） | 导入清洗只接受 user/bot（`sanitizeImportedState` 映射/过滤；见 1790 附近） |
| `content` | string | 单条文本（悬浮窗侧截断 12,000；从悬浮窗拉取合并时再截 `safeStr(..., 4000)`，见 `pullAiOverlayHistory` 4895 附近；构建上下文再截 800/条、总 4,000） |
| `at` | number（ms） | 时间；拉取合并去重键 `(Number(at), role, content)`（精确匹配）；拉取后按 `at` 降序排序并 `slice(0,100)`（`pullAiOverlayHistory` 4900–4915） |

- 完整聊天 UI 用内存 `aiMessages`；打开时从 `state.aiHistory` 最近 30 条重建；**不单独持久化 `aiMessages`**。
- 每次 `aiPush` 后 `unshift` 并 `slice(0, 100)`，即**只保留最近 100 条**；导入上限 500 但运行再次截断到 100。
- 悬浮窗（`AiOverlayService`）有自己的持久化消息队列 `cike_ai_overlay.messages`（≤30 条，包含 `error` 角色），在打开/恢复时拉取并合并到 state.aiHistory；`role==='error'` 不进 state 历史，且只保留最近 30 条。
- 全局悬浮窗 `config.recentHistory` 另存一份最近 30 条供后台服务构建上下文，`syncAiOverlayState` 每次同步覆盖，属于派生副本。

#### 4.7.3 `aiCost`（AI 成本记录）

| 字段 | 类型 | 说明 |
|---|---|---|
| `at` | number（ms） | 请求完成时间（无 id，重复/幂等需内容哈希） |
| `model` | string | 实际请求模型（可能是 `aiModel` 或 `aiModelStrong`） |
| `inputTokens` / `outputTokens` | number | 来自 API `usage`，缺失/非法时归 0 |
| `costUsd` | number / null | 按 `MODEL_PRICING` 或 `settings.aiPriceTable`（USD/百万 token）估算；未知则 null |
| `cost` | number / null | `costUsd * usdRate` 折 CNY，四舍五入 4 位小数（5823 附近） |
| `usdRate` | number | 请求时汇率快照 |
| `priceInput` / `priceOutput` | number / null | 请求时单价快照（USD/百万 token） |
| `estimated` | bool | `!unknown`（有单价且有 usage 字段时为 true） |
| `unknown` | bool | 模型无单价或 usage 字段缺失时为 true（不伪造精确值） |
| `source` | string（可选） | 悬浮窗请求写入 `'overlay'`；主页面请求可能无此字段 |
| 上限 | — | 导入校验 100,000 条；运行期注释「不再截断」，但导入上限仍存在 |

悬浮窗原生侧在 `cike_ai_overlay.pending_usage` 缓存尚未回传 Web 的 token 用量（≤50 条：`at, model, usageKnown, inputTokens, outputTokens`），Web 拉取（`pullUsage`）后清空并补记 `aiCost`；若进程被杀/未拉取/直接迁移，这部分成本未进入 `state.aiCost`。

### 4.8 `ledger`（模块 4）

#### 4.8.1 `ledger.accounts`

| 字段 | 类型 | 默认/取值 | 说明 |
|---|---|---|---|
| `id` | string | 必填 | 主键（`acc`） |
| `name` | string | ≤100 | 无唯一约束（允许重名） |
| `type` | enum | `cash` / `debit` / `credit` / `bank` / `alipay` / `wechat` / `invest` / `other`，默认 `other` | UI 新建默认 other |
| `initialBalance` | number（元） | 0，四舍五入到分 | 初始余额，浮点 |
| `archived` | bool | `false` | 归档后保留历史交易但不出现在下拉与总资产；可恢复 |

#### 4.8.2 `ledger.categories`

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | string | 主键（`cat`） |
| `name` | string ≤100 | UI 新增时同类型同名会复用已有分类（`add-category-inline`），但旧数据/导入可重名 |
| `type` | enum | `income` / `expense`（缺失/非法回落 `expense`） |
| `icon` | string（Emoji，≤8 字符） | 校验排除 `<>"'`\\=/`，非法回落 `📦` |

删除分类：交易 `categoryId` 置 null（显示未分类）、关联预算删除、可选 undo。不级联收藏等。

#### 4.8.3 `ledger.transactions`

| 字段 | 类型 | 必填/默认 | 关联/风险 |
|---|---|---|---|
| `id` | string | 是 | 主键（`tx`） |
| `type` | enum | `expense` / `income` / `transfer` | 转账无分类（`categoryId` 应为 null），需 `toAccountId` |
| `amount` | number（元，浮点） | >0，保存时 `yuan(cents(...))` | **精度风险**：非整数分存储；迁移必须转整数分 |
| `categoryId` | string / null | 收入/支出需有效分类；转账 null | 弱引用，删除分类会置 null |
| `accountId` | string | 必填且未归档（保存时校验） | 可指向之后被归档的账户（仍保留历史） |
| `toAccountId` | string / null | 转账时必填且 ≠ accountId | 非转账应为 null（旧数据/导入可能未清空） |
| `date` | string `YYYY-MM-DD` | 是 | 本地日期 |
| `time` | string `HH:mm` | 是 | 本地时间 |
| `note` | string | `''` | 备注 |
| `createdAt` / `updatedAt` | number（ms） | 是 | 编辑更新 updatedAt |

无软删除：删除即从数组移除（8 秒 undo 内存快照）；无重复检测；无多币种字段。

#### 4.8.4 `ledger.budgets`

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | string | 主键（`bud`） |
| `categoryId` | string / null | null = 总预算；每个 categoryId 语义上唯一；UI 重复设置会更新原记录；导入校验对重复 categoryId/多个 null 报错（seenBudget 以 `__total__` 归并，见 1699–1706） |
| `amount` | number（元） | >0，四舍五入到分 |

#### 4.8.5 `ledger.recurring`

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | string | 主键 |
| `title` | string ≤500 | 模板名称，执行时写入交易 `note` |
| `amount` | number（元） | >0，到分 |
| `dayOfMonth` | int 1–28 | 每月执行日（不处理 29–31 日） |
| `categoryId` | string | 必须是存在的支出分类（保存时校验，type=expense） |
| `accountId` | string | 必须存在且未归档 |
| `lastExecutedMonth` | string `YYYY-MM` / `''` | 幂等月标记；每月仅允许成功执行一次（`execute-recurring`，7460 附近） |

周期记账只在用户手动点击执行时生成交易（无后台自动执行证据），执行幂等由 `lastExecutedMonth` 与内存 `recurringBusy` 保证；崩溃窗口下可能已插入交易但未保存月标记/或相反，依赖 `commitState` 同步保存降低概率。

---

## 5. localStorage 其余键（`cike_web_v3` 之外）

| 键名 | 格式 | 用途 | 写入/清理 | 是否进 v5 备份 | 风险与备注 |
|---|---|---|---|---|---|
| `cike_web_v1`、`cike_web_v2` | 同构 JSON 旧版 state | 旧版本主数据（迁移回退源） | `loadState` 仅当 v3 缺失时读取并迁移；**迁移成功后不删除旧键**，继续留在 localStorage | 否（`state.json` 仅存当前 state，extras 也不含旧键） | 旧数据副本残留：占空间、隐私残留；清空数据时因 `startsWith('cike')` 会清除；备份/恢复快照 `snapshotLocal` 包含全部 `cike*` 但 v5 导出不含 |
| `cike_focus_state` | JSON：`{ running, paused, mode, durationSec, remainingSec, distractions, endsAt }` | 进行中/暂停的专注计时状态（跨刷新恢复） | `saveFocusState` 每次状态变化；`cike_focus_state` 也在 `extrasSnapshot().focus` 中备份 | 是（extras.focus） | 字段校验：mode 限 quiet/music/free，duration/remaining 限秒；`endsAt` 毫秒。跨设备恢复时间基准会漂移，导入 Stage 16 时应决定继续/结束 |
| `cike_record_draft` | string（纯文本） | 新建记录未提交草稿 | `saveDraft`（输入时）；`clearDraft` 保存/丢弃；打开记录面板自动读取恢复 | 是（extras.recordDraft） | 可能含敏感文本；含空字符串时 `includes.recordDraft=false` |
| `cike_error_log` | JSON 数组（日志条目） | 客户端错误记录（用于诊断，含错误描述/堆栈片段/接口/URL 片段） | `logError` 追加，可能含隐私片段（文本/请求错误信息）；有清空入口 | 是（extras.errorLog） | 敏感度中高；导出前应提示/脱敏；旧日志可能持续累积（有上限逻辑待确认） |
| `cike_last_splash` | 字符串（日期 `YYYY-MM-DD` 或时间戳字符串，按 `splashFrequency` 逻辑） | 上次开屏展示记录/节流 | 展示开屏时写入 | 是（extras.splash） | 低价值；可重置 |
| `cike_onboarded_v1` | 字符串（如 `'1'`） | 新手引导是否完成标记 | 完成引导写入 | 是（extras.onboarded） | 低价值；可重置 |
| `cike_overlay_account_draft_v1` | JSON：`{ actions:[...], reply:string, at:number }` | 悬浮窗 AI 记账待确认草稿（用于恢复确认卡片） | `overlayDraftSave`；`overlayDraftRestore` 只接受 `Date.now()-at < 10 分钟`，过期即删除 | 否（extras 未包含） | 临时状态；含金额/分类/账户草稿；迁移默认丢弃，不要带入 Stage 16 |

> 另有前缀 `cike_http_` 仅用作 `requestOverlayAiHttp` 的请求 ID 前缀，不落盘；`cike_media` 是 IndexedDB 名称而非 localStorage 键；`APP_STORAGE_KEYS`（1365–1369）未含 `cike_overlay_account_draft_v1`，但清空/快照使用 `k.startsWith('cike')` 兜底覆盖。

---

## 6. IndexedDB `cike_media`（媒体库）

| 项 | 内容 | 证据 |
|---|---|---|
| 数据库名 / 版本 | `cike_media` / 2 | 1364、2995–3025 |
| objectStore `files` | out-of-line key 字符串；value 为 Blob；键包含原图 `photo_<uid>`、`bg_<uid>`，以及缩略图 `thumb_photo_<uid>`、`thumb_bg_<uid>`；**没有独立的元数据字段**（MIME 在 Blob.type、大小为 Blob.size，原始文件名不保存） | `saveMediaWithThumb` 3158–3170、`openDB` |
| objectStore `restoreJournal` | key = `'current'`；保存恢复前的 `localSnapshot` 与 `mediaSnapshot`（全量 localStorage + 全量 `files` Blob），用于导入中断恢复/回滚 | `writeRestoreJournal` / `readRestoreJournal` / `deleteRestoreJournal` 3050–3075、2268–2280 |
| 缩略图 | `makeThumb(blob, maxSide=480, quality=0.82)`：`createImageBitmap` + canvas → `image/jpeg`；失败只记错误日志，原图仍保存（读取时回退原图） | 3144–3168、3505–3520 |
| 原图保存 | 直接把用户选择的 `File`（Blob）写入 IDB，**原字节、原始 MIME、EXIF/元数据保留**；无压缩、无重编码、无大小上限校验（仅 `file.size > 0`） | `saveMediaWithThumb`、`handleBgFile`/`handleRecordPhoto` 6955–7000 |
| 读取/展示 | `loadPhoto` 优先 `thumb_<id>`，缺失回退原图 `id`；`hydratePhotos` 懒加载；`applyBackground` 读 `bgId` 原图/缩略图 | 3505–3520、3175–3231 |
| 备份 | `buildBackup` 通过 `listFiles()` 取 `files` 全部键（包括缩略图和孤立文件），逐一计算 `mediaChecksum`（SHA-256；旧版回退 FNV-1a 32），打包成 `media/000001.bin ...` 顺序文件 | 1951–1993、3108 附近 |
| 恢复写入 | `replaceAllFiles(map)` 在单事务内 `clear()` 后逐键 `put`；失败整批回滚；不校验“只有 thumb 没有原图”，仅在引用缺失时判不完整 | 1895–1910、2268–2310 |
| 清理 | 删除记录永久删除后延迟 8 秒 `scheduleMediaCleanup` → `mediaInUse` 检查 → `dropMediaWithThumb`；清空数据 `deleteMediaDB()`；**无启动时孤立文件 GC** | 2614–2626、7800–7810、2416–2438 |

**沙箱位置（推断）**：`/data/data/com.cike.app/app_webview/Default/IndexedDB/<origin>.indexeddb.leveldb/`；origin 为 WebView 本地资产域名（`https://appassets.androidplatform.net` 一类），具体目录名随 WebView 版本不同，**待真机只读确认**。媒体容量计入 WebView 应用数据，卸载即清除；无系统备份。

---

## 7. 原生 SQLite `cike_usage.db`（模块 6）

文件：`/data/data/com.cike.app/databases/cike_usage.db`（同目录可能生成 `-journal`）；`UsageStatsRepository.kt` 管理，数据库版本 1，`SQLiteOpenHelper` 建表（约 263–279 行）：

```sql
CREATE TABLE IF NOT EXISTS usage_daily (
  package_name TEXT NOT NULL,
  day TEXT NOT NULL,                 -- 本地日期 YYYY-MM-DD
  foreground_ms INTEGER NOT NULL,    -- 前台时长（毫秒）
  enter_count INTEGER NOT NULL DEFAULT -1, -- 进入/启动次数；-1 表示未知/不适用
  last_time_used INTEGER,            -- 毫秒时间戳（可空）
  updated_at INTEGER NOT NULL,       -- 毫秒时间戳
  PRIMARY KEY (package_name, day)
);
```

| 审计项 | 结论 |
|---|---|
| 采集来源 | Android `UsageStatsManager` 查询事件/聚合（`UsageStatsRepository`，需用户授予「使用情况访问」权限）；按本地日聚合各应用前台毫秒/进入次数/最后使用时间 |
| 写入方式 | 刷新时按范围插入或更新（`ON CONFLICT`/replace 逻辑），`cike_usage_prefs` 记录 `last_refresh`、`last_range` |
| 保留期 | 滚动保留约 90 天：每次采集删除早于阈值日期行（`MAX_DAYS=90` 语义，具体常量/表达式见 `UsageStatsRepository.kt` 采集函数）；**旧数据不可恢复** |
| 上限/清理 | 无用户清除入口证据；`hardResetAppData` 不删除该库；无软删除、无 schema 版本升级（`onUpgrade` 空/无） |
| 备份/迁移 | **不在 v5 ZIP**；需原生补充导出或放弃；导入 Stage 16 需重授 `PACKAGE_USAGE_STATS`，且系统权限本身不随数据迁移 |
| 敏感性 | 高：应用包名使用清单可高度反映个人生活/工作习惯；仅应本地存储，不默认云备份/不上传 |
| 时间格式/时区 | `day` 本地日字符串；跨时区/改时区后旧记录归属不重算；`updated_at/last_time_used` 毫秒绝对时间 |
| 重复风险 | 主键 `(package_name, day)` 天然防重；导入时可用 INSERT OR REPLACE/upsert |
| 待验证 | 真机实际行数、包数量、最早日期、数据库文件大小、是否有 WAL/journal 文件、权限当前状态 |

`cike_usage_prefs`（同属模块 6/11）：`last_refresh`（long 毫秒）、`last_range`（string，最近一次请求的日期范围/边界，起止含义待逐行确认）——仅元数据，用于刷新节流/增量，非核心历史。

---

## 8. SharedPreferences 7 个文件逐键审计

路径统一为 `/data/data/com.cike.app/shared_prefs/<name>.xml`（Android 私有、明文 XML；`allowBackup=false` 下不进入系统云备份）。键数量：3 + 5 + 2 + 3 + 2 + 5 + 5 = 25。

### 8.1 `cike_ai_overlay`（3 键；**含敏感个人数据**）

| 键 | 类型/结构 | 上限/说明 | 敏感性 | 备份/清空 | 迁移建议 |
|---|---|---|---|---|---|
| `config` | JSON 对象：`{ baseUrl≤500, model≤200, strongModel≤200, proxy≤500, context≤120000, historyAllowed:bool, overlayAnim:bool, pet:{autoCollapse,collapseSeconds(10–300),hidePercent(40–85),defaultDock(left/right),opacity(30–100),size(80–220),animStrength(40–150),animMode(full/soft/off)}, recentHistory:[{role:'user'|'assistant',content≤2000,at}≤30] }` | `AiOverlayStore.syncConfig` 每次从 Web 同步；`context` 为 AI 读取范围授权后拼出的上下文摘要（可能含时间/任务/目标/专注/记录/节点/账本/习惯/记忆/偏好），**可含高度敏感个人数据**；`recentHistory` 是 `state.aiHistory` 的派生副本 | **高** | 不进备份；清历史时只清 `recentHistory` 并保留 `config` 其余字段；硬重置**不清** `config`（含 `context`） | `context` 不迁移（可由新库重建）；`recentHistory` 不单独迁移（以 state/overlay messages 合并为准）；其余基础配置由 settings 重新生成；`overlayAnim` 可映射到 Stage 16 设置 |
| `messages` | JSON 数组：`[{role:'user'|'assistant'|'error', content≤12000, at:ms}]`，最多 30 条 | `appendMessage` 追加，旧消息丢弃；含错误提示文本 | **高**（AI 对话） | 不进备份；`clearHistoryAndUsage` 删除；硬重置调用 `clearAiOverlayData` 删除 | 与 `state.aiHistory` 合并去重后迁移；`error` 条默认丢弃并记录；按 `at` 升序合并 |
| `pending_usage` | JSON 数组：`[{at:ms, model≤200, usageKnown:bool, inputTokens:int, outputTokens:int}]`，最多 50 条 | 悬浮窗直接发起的 AI 请求记录用量，等待 Web 拉取并折算成本后清空；`pullUsage` 读取并清空 | 中（模型与 token 使用） | 不进备份；清历史/待用量时置 `[]`；硬重置清空 | 导出补充数据后，在 Stage 16 按旧 `modelPrice`/`usdToCny` 折算补记 `aiCost`（若旧 Web 尚未拉取），否则丢失 |

> `AiOverlayStore` 注释明确“contains no API key”。`clearHistoryAndUsage`（`AiOverlayStore.kt`）会 remove `messages`、置空 `pending_usage`、清空 `config.recentHistory`，但保留 `config` 其余字段。

### 8.2 `cike_ai_overlay_window`（5 键；全局悬浮窗布局偏好）

| 键 | 类型 | 说明 | 敏感性 | 备份/清空 | 迁移建议 |
|---|---|---|---|---|---|
| `dock` | string | 悬浮球停靠边（左/右等） | 低 | 不进备份；清空数据**不清** | 可迁移但需按新屏幕尺寸/密度校验 |
| `collapsed` | bool | 是否收起 | 低 | 同上 | 可重置为 false |
| `bubble_x` | int | 悬浮球屏幕 X 像素坐标 | 中（位置习惯） | 同上 | 跨设备可能越界，**默认不迁移/夹紧到安全区** |
| `bubble_y` | int | 悬浮球屏幕 Y 像素坐标 | 中 | 同上 | 同上 |
| `pet_dock` | string | 鲸鱼娘停靠边（与 `settings.pet.defaultDock` 联动写入） | 低 | 同上 | 由 `settings.pet.defaultDock` 重建优先 |

### 8.3 `cike_ai_overlay_runtime`（2 键；服务运行控制）

| 键 | 类型 | 说明 | 备份/清空 | 迁移建议 |
|---|---|---|---|---|
| `desired` | bool | 用户期望悬浮窗是否开启（用于进程恢复/重启后判断） | 不进备份；清空**不清** | **不迁移**（瞬态运行意图；Stage 16 默认关闭，由用户主动开启） |
| `last_error` | string | 最近一次启动/运行错误信息 | 不进备份；清空不清 | 不迁移（诊断信息） |

### 8.4 `cike_secure`（3 键；API Key 密文）

| 键 | 类型 | 说明 |
|---|---|---|
| `iv` | Base64 string | AES-GCM 随机 IV（每次写入重新生成） |
| `ciphertext` | Base64 string | `AES/GCM/NoPadding` 加密后的 API Key 密文（含认证标签） |
| `version` | int | 密文版本（当前为 1） |

- 密钥：Android Keystore 别名 `cike.ai.key.v1`，AES 256 GCM，Keystore 内生成、不可导出（`SecureSecretStore.kt`）。
- 读取：`MainActivity`/`HostBridge` 提供 `getAiKey()` / `setAiKey()` / `hasAiKey()` / `clearAiKey()`；Web 层 `callRemoteAI` 优先从桥获取；`migrateLegacyAiKey()`（4766–4780，启动时 8285 调用）把旧 `state.settings.aiKey` 写入 Keystore 成功后清空 state 字段并保存。
- 风险：
  - **不可迁移**：密文离开本机 Keystore 无法解密；备份不含 Key，导出工具也不应导出 `cike_secure`。
  - **明文回退**：若无原生桥/Keystore 写入失败（`setAiKey` 返回失败），旧 `state.settings.aiKey` 可能继续留在 localStorage 中；Web 版也直接在 `state.settings.aiKey` 存 Key。
  - **清空**：`hardResetAppData` 检查 `hasAiKey() && !clearAiKey()` 则中止，确保 Key 清掉才完成。

### 8.5 `cike_usage_prefs`（2 键）

| 键 | 类型 | 说明 | 备份/迁移 |
|---|---|---|---|
| `last_refresh` | long（ms） | 上次刷新使用统计时间（节流） | 不进备份；迁移可选，重建后初始刷新即可 |
| `last_range` | string | 上次采集日期范围标记（格式以 `UsageStatsRepository` 读取逻辑为准） | 不进备份；迁移可选，非核心 |

### 8.6 `cike_root_read`（5 键；Root 只读增强）

| 键 | 类型 | 说明 | 敏感性 | 备份/迁移 |
|---|---|---|---|---|
| `enabled` | bool | 用户是否启用 Root 只读增强 | 中 | 不进备份；不建议默认迁移（需重新检测授权） |
| `state` | string | 当前状态（如 unavailable/ready/denied 等，具体枚举以 `RootReadGateway` 为准） | 低 | 不迁移 |
| `last_checked` | long（ms） | 上次检测时间 | 低 | 不迁移 |
| `last_collected` | long（ms） | 上次采集时间 | 低 | 不迁移 |
| `snapshot` | JSON string | `{collectedAt, uid, processCount, processSample:[{pid,name}], foregroundServices:[{packageName,component}], source, confidence, warnings[]}` | **高**（进程/服务/UID 信息） | 仅在用户明确要求时打包为可选补充；否则不迁移（动态快照，可随时重新采集） |

### 8.7 `cike_native_reminders`（5 键；系统提醒计划）

| 键 | 类型 | 说明 | 备份/迁移 |
|---|---|---|---|
| `plan_json` | JSON 数组 | 由 `ReminderScheduler` 根据 Web 传入的计划生成并保存：条目含 `id, triggerAt(ms), title, body`（日期型提醒的计划时刻由本地日期计算） | 不进备份；属于派生数据，Stage 16 应从迁移后的数据重新计算，不直接作为闹钟恢复 |
| `plan_ids` | string 集合/JSON | 已排程的提醒 ID 列表（用于取消旧 AlarmManager PendingIntent） | 不迁移（旧 PendingIntent 跨版本/新包名无效） |
| `focus_at` | long（ms） | 专注结束提醒时间（0 表示无） | 不迁移（进行中专注重新开始/恢复需重建） |
| `review_enabled` | bool | 每日回顾提醒开关（与 `settings.dailyReviewEnabled` 同步） | 由迁移后 settings 重建 |
| `review_time` | string `HH:mm` | 每日回顾时间（与 `settings.dailyReviewTime` 同步） | 由迁移后 settings 重建 |

> 提醒设置源在 Web `state.settings`（`nativeReminders` 四项 + `dailyReviewEnabled/Time`）与当前任务/目标/人生节点/专注 schedule 调用；原生 prefs 是镜像+调度状态。Stage 15 卸载/禁用旧 App 前应关闭提醒，避免 Stage 15 与 16 双提醒。

---

## 9. 应用私有文件：`files/protection_backups/`（BackupVault）

| 项 | 内容 | 证据 |
|---|---|---|
| 目录 | `context.filesDir/protection_backups/` → `/data/data/com.cike.app/files/protection_backups/` | `BackupVault.kt` |
| 文件名 | `cike-protect-<YYYY-MM-DD-HH-mm-ss>-<rand>.zip`；重名自动 `-2`、`-3` 后缀；临时文件 `.name.tmp` 写入 `fd.sync()` 后原子 `renameTo` | `restoreBackup` 2240–2242、`BackupVault.save`、`uniqueTarget` |
| 内容 | 与用户手动导出相同的 `cike-backup` v5 ZIP（当前数据完整快照：state + extras + 全部媒体），由 `buildBackup()` 生成后经桥 base64 落盘 | 2230–2242、`persistProtectionBackup` 2196–2210 |
| 何时生成 | 每次执行「恢复备份」前自动生成一份当前数据保护备份（若当前媒体超 120MB 或备份不完整则中止恢复） | 2232–2243 |
| 数量/空间 | 最多保留 20 个（新写入后 `pruneOld()` 删除最旧）；单个 base64 输入上限 180M 字符（约 135MB 二进制）；理论目录可达约 2.4GB+，**真机大小待验证** | `BackupVault.kt`（MAX_BACKUPS=20，MAX_ENCODED_CHARS=180*1024*1024） |
| 校验 | 落盘返回 `sha256`；`list()` 每次实时重算每个文件 SHA-256；`HardReset` 前可 `clearProtectionBackups` | `BackupVault.kt` |
| 迁移定位 | **不是当前最新数据源，是历史快照/回滚保险**；Stage 16 默认不导入；可保留旧目录直到验收；若要恢复其中某份，需先在 Stage 15 恢复或由 Stage 16 导入器按 v5 ZIP 解析 | — |
| 风险 | ① 含完整历史敏感数据且明文 ZIP（无密码）；② 多份大文件可能占满存储；③ 崩溃可能遗留 `.tmp`；④ 硬重置时若 `clearProtectionBackups` 失败会中止；⑤ UI 无“导出保护备份到外部”的直接下载入口（仅恢复/删除/列表，见 4792、7595–7618），要取出需读取私有目录（root/辅助导出） | — |

---

## 10. 备份 / 导出 / 恢复 / 清空机制的数据审计

### 10.1 用户手动导出备份（`exportBackup` 6906–6934；`buildBackup` 1945–2000；`zipStore` 1597–1630）

- 触发：设置页「导出备份」→ `buildBackup()` → `saveBlobToDevice(blob, filename, 'application/zip')` → 原生 `CikeHost.exportDocument` → SAF `ACTION_CREATE_DOCUMENT`（`MainActivity`）让用户选择保存位置；文件名 `cike-backup-YYYY-MM-DD-HHmm.zip`（6909）。
- 限制：单次媒体总量 `MAX_BACKUP_BYTES = 120 * 1024 * 1024`（120MB），超过即抛错且不生成；若某媒体对象读不出会进入 `failedMedia`、`manifest.complete=false`，仍生成 ZIP 但标记不完整；导出经过 base64 桥（`saveBlobToDevice`）且原生 `MainActivity` 有 `MAX_EXPORT_BASE64_CHARS = 180*1024*1024` 上限（ZIP 整体 base64，**待真机大包验证**；120MB 媒体 ZIP store 后 base64 约 160MB，接近 180M 上限，属于高风险边界）。
- ZIP 内容（store 模式，不压缩；每项带 CRC32）：

| 路径 | 内容 | 说明 |
|---|---|---|
| `manifest.json` | `{ format:'cike-backup', version:5, app:'此刻', createdAt:ms, counts:{records,goals,actions,focusSessions,lifeNodes,transactions,budgets,recurring,aiHistory,aiCost,media,mediaBytes}, includes:{state,media,focus,recordDraft,errorLog,splash,onboard,apiKey:false}, media:[{id,file,size,type,checksum,algo}], failedMedia[], warnings[], complete:bool }` | `counts` 不含账本 accounts/categories、aiMemory、favoriteQuotes、usage 等；校验时以实际数据为准；`media` 条目校验和主要用 SHA-256（旧/无 crypto 回退 FNV-1a32，`algo` 字段标记）；ID 经 `safeId` 过滤 |
| `extras.json` | `{ focus:{running,paused,mode,durationSec,remainingSec,distractions,endsAt}, recordDraft:string, errorLog:string, splash:string, onboarded:string }` | 不含 `cike_overlay_account_draft_v1`、旧版 `cike_web_v1/v2`、`cike_focus_state` 以外的瞬时数据 |
| `state.json` | `deepClone(state)` 并 `delete safe.settings.aiKey` | 包含全部业务集合 + settings；**不含**原生 SQLite/prefs/overlay/root/reminders/usage |
| `media/NNNNNN.bin` | IndexedDB `files` 全部键 Blob 原字节（含原图、缩略图、孤立文件），按 `listFiles()` 枚举顺序编号 | 原始扩展名/Filename 不保留；类型在 manifest `type`；大小在 `size`；无媒体目录记录（空则无文件，`media:[]`） |

### 10.2 备份校验与恢复（`parseBackup` 2028–2070；`validateBackup` 2072–2145；`restoreBackup` 2211–2410）

- 校验：ZIP 结构/CRC32、逐附件 checksum（SHA-256，旧回退 FNV-1a32；`algo:'none'` 跳过）、`validateStateShape` + `inflate?`/`sanitizeImportedState` 严格类型与长度、清单计数与实际数据比对、`mediaRefsOf(cleaned)` 检查 records.photoId / settings.bgId 引用是否都在媒体集中；缺失/不完整默认拒绝，UI 列出受影响记录后可「二次确认部分恢复」。
- 兼容：旧版 JSON 备份 v4（`{version:4, state, media:{id:dataURL}, exportedAt}`）无 extras/focus/recordDraft/errorLog，且媒体无校验和（`algo:'none'`），仍可解析并走同一清洗；**v4 中已有不完整/损坏无法校验**。
- 重复 ID：`duplicateIdRefConflicts` 检测被引用的重复 ID；若冲突则拒绝，若可安全重分配则 `idAllocator` 重命名并记录 `idMeta.reassigned`（提示用户）。
- 恢复流程（重要，迁移可借鉴其事务/回滚模型）：
  1. 当前数据保护备份（`buildBackup` → 私有 `protection_backups`，失败/不完整则中止）；
  2. 记录 `restoreJournal`（localStorage 全量 `cike*` + `files` 全量 Blob 快照）与全局写入锁；
  3. 媒体单事务替换 `replaceAllFiles`；
  4. 写入 state 与 extras 到 localStorage（对当前本机 AI 配置做保护：`localAi` 保留本机 `aiKey/aiModel/aiBaseUrl/aiProxy` 等，不被备份覆盖）；
  5. 校验提交标记，删除 journal；任何一步失败回滚 localStorage + 媒体库 + 内存。
- 限制：恢复期间不能清空/并发恢复（`restoreInFlight`）；恢复后只保留本机 AI 配置，**原机 `cike_secure` Key 不受影响**；Restore 是“整体替换”而非合并。

### 10.3 其它导出

| 导出 | 触发/文件名 | 位置/持久性 | 内容 |
|---|---|---|---|
| 账单 CSV | `export-csv` → `cike-bills-YYYY-MM-DD.csv`（UTF-8 BOM；防公式注入加 `'` 前缀） | SAF 用户选择位置；不持久、不自动清理 | 交易表（日期、类型、金额、分类、账户、备注等，按当前筛选/账本范围） |
| 单张记录照片 | `save-photo` → 读取 IDB `photoId` 原图 Blob | SAF 用户选择位置；文件名由系统/导出逻辑生成（**待确认**原文件名规则） | 记录照片原图字节 |
| 保护备份 | 恢复前自动存 `files/protection_backups/`；UI 仅可恢复/删除 | 应用私有目录 | v5 ZIP 全量快照 |

> 外部导出文件位于用户选择的任意位置（下载/网盘/Documents），应用无索引；**是否存在旧导出、路径与数量属真机待验证**，迁移不应自动扫描外部存储。

### 10.4 「清空所有本地数据」实际范围审计

`hardResetAppData`（2416–2478）执行：

| 数据 | 是否清除 | 证据/说明 |
|---|---|---|
| `cike*` localStorage 键（v1/v2/v3、focus、draft、error_log、splash、onboarded、overlay_account_draft） | 是 | `clearAllAppData` 遍历 `k.startsWith('cike')` |
| IndexedDB `cike_media` 整库（files + restoreJournal） | 是 | `deleteMediaDB()`，失败则中止 |
| Keystore API Key（`cike_secure` + alias） | 是 | `clearAiKey()` 失败则中止清空 |
| 私有保护备份目录 | 是 | `clearProtectionBackups` 失败则中止 |
| 已排程系统提醒 | 是（清空调度） | `syncPlanReminders('[]')`、`syncDailyReviewReminder(false,'21:30')`、`syncFocusReminder(false,0)`；但 `cike_native_reminders` 的 prefs 键值仍留（空计划/标志位） |
| `cike_ai_overlay.messages` / `pending_usage` / `config.recentHistory` | 是（经 `clearAiOverlayData`） | `stopAiOverlay()` + `clearAiOverlayData()`；**保留 `config` 其余字段（含 `context`）** |
| `cike_ai_overlay_window`（dock/collapsed/bubble_x/y） | **否** | 硬重置未清理 |
| `cike_ai_overlay_runtime`（desired/last_error） | **否** | 硬重置未清理 |
| `cike_usage.db` + `cike_usage_prefs` | **否** | 硬重置未清理（使用统计数据与刷新元数据残留） |
| `cike_root_read`（含 snapshot） | **否** | 硬重置未清理（进程/服务快照残留） |

结论：Stage 15 的“清空”在 Web 主数据层较彻底（有失败中止机制），但**原生层残留多类数据**；界面提示文案（`case 'clear'` 7598–7612）也未向用户说明这些原生残留。迁移/隐私设计不能把“已清空”视为设备上无 Stage 15 个人数据。

---

## 11. 12 个一级模块数据映射与审计

> 每个模块含：数据来源与存储、关联/生命周期、备份与迁移性、风险与待确认、关键源码位置。

### 模块 1｜此刻首页

| 项 | 结论 |
|---|---|
| 存储定位 | **无独立业务表**，首页是实时聚合视图；配置来自 `state.settings`（`birthDate/lifeExpectancy/theme/bgId/timeGranularity/showRemaining/splashFrequency/favoriteQuotes` 等），数据来自 `state.actions`（今日行动）、`state.records`（最近/那年今日、非 deletedAt）、`state.lifeNodes`、`state.focusSessions`、`state.aiCost`/`usage_daily`（若首页展示）等；背景图来自 IndexedDB `files[bgId]` |
| 关键逻辑 | 人生时间层/今日进度由 `birthDate + lifeExpectancy + 当前时间` 实时计算（`lifeStats`/`computeTimeLayers` 3240–3350）；每日一句收藏 `settings.favoriteQuotes`（≤200）；添加/完成/顺延行动复用 `actions`；开屏展示依赖 `cike_last_splash`/`onboarded` |
| 写入 | 仅通过添加行动、收藏句子、主题/背景设置等写入对应源对象，无首页专属落盘 |
| 备份/迁移 | settings、actions、records、lifeNodes、focusSessions 均在 `state.json`；`bgId` 媒体在 ZIP；`cike_last_splash`/`onboarded` 在 `extras.json`。迁移后首页需按新 schema 重算派生值 |
| 风险 | 派生数据一致性取决于源数据；`bgId` 缺失会裂图；时间层计算依赖本地时区与当前日期；首页无快照缓存，无额外丢失风险 |
| 审计状态 | 已确认（源码静态）；真机首页实际展示数据待验证 |
| 源码 | `renderHome` 3564–3690、`lifeStats/computeTimeLayers` 3240–3350、`applyBackground` 3175–3231、`toggle-quote-fav` 7128–7142 |

### 模块 2｜清单与任务

| 项 | 结论 |
|---|---|
| 数据对象 | `state.actions`（任务）+ `state.goals`（长期/短期目标、习惯、阶段、打卡、历史） |
| 存储 | `cike_web_v3` JSON 的 `actions`/`goals` 数组 |
| 关联 | `actions.goalId → goals.id`；`actions.stageId → goals[].stages[].id`；`stages[].linkedActions` 为冗余动作 ID 列表。删除目标会清空动作的 goalId/stageId；删除阶段清空动作 stageId；删除动作**不会**自动移除 `stages[].linkedActions` 中对应 ID（可能悬空） |
| 生命周期 | 任务硬删除（可 undo 快照 8 秒）；任务状态 `pending/done/dropped`；目标状态 `active/paused/abandoned/archived`；习惯打卡按 `date` 切换；目标/阶段 edit 经 `pushHistory` 记入最近 50 条（导入上限 100） |
| 时间/字段 | `actions.date`/`postponedTo` 本地日期字符串；`createdAt` 毫秒；任务无 `updatedAt`；目标有 `createdAt/updatedAt` |
| 备份/迁移 | 全部在 `state.json`；原生提醒计划由 `settings.nativeReminders`+这些数据派生，在 prefs 不在 ZIP，需重建 |
| 风险 | ① `linkedActions` 悬空/冗余双写；② `checkins` 可重复日期（导入清洗未查重）；③ 目标删除/阶段删除只做了单向引用清理；④ 任务/目标无 schema 版本，旧字段（`kind:'daily'`、缺 `horizon` 等）需兼容；⑤ 今日行动软性 3 条上限提示仅 UI 约束 |
| 审计状态 | 已确认（源码静态）；待真机核对重复/悬空引用数量 |
| 源码 | `addActionItem/postponeAction` 3487–3503；`add-plan-goal/add-long/add-stage/habit-checkin/goal-delete` 7050–7255；`renderPlans` 相关 |

### 模块 3｜专注

| 项 | 结论 |
|---|---|
| 数据对象 | 历史：`state.focusSessions`（`id, at, mode, sec, distractions, feeling`）；运行时：localStorage `cike_focus_state`（`running,paused,mode,durationSec,remainingSec,distractions,endsAt`）；配置：`settings.autoPauseFocus/ambientType/fxFocusAmbient`；原生提醒：`cike_native_reminders.focus_at` |
| 存储 | `cike_web_v3.focusSessions` + `cike_focus_state`（亦进 `extras.focus`） |
| 生命周期 | 开始/暂停/继续/结束；分心次数记在当前会话；结束写 `focusSessions.unshift({...})`；未结束会话不会出现在历史，只在运行时键；刷新/重开通过 `cike_focus_state` 恢复（endsAt 绝对时间）；备份恢复时允许用户选择“继续计时”或重置未运行 |
| 备份/迁移 | focusSessions → `state.json`；运行时状态 → `extras.json.focus`；原生 `focus_at` 不进备份（可由状态重建，但跨设备/迁移时进行中专注不应直接续跑）→ Stage 16 建议转入暂停/放弃策略 |
| 风险 | ① 进行中专注状态与历史不同步（迁移中若只导 state 丢失进行中会话；若带 endsAt 跨机时间不一致）；② `focusSessions.sec` 为实际用时且 `<60` 秒会话不记录（无提示，历史本身不存在）；③ 原生提醒可能重复/失效；④ `cike_focus_state` 在 `APP_STORAGE_KEYS` 中，清空会删；旧版本字段缺省由 `sanitizeImportedState` 兜底 |
| 审计状态 | 已确认（源码静态）；`finishFocus` 4200–4208 确认 `sec=used`（实际用时）、`used<60` 不落盘、auto 完成不弹感受输入；真机数据量待验证 |
| 源码 | 专注段 3980–4290（`finishFocus` 4192–4212）；`focusSnapshot` 1924–1929；`extrasSnapshot` 1929–1936；`restoreBackup` 2229–2255 |

### 模块 4｜记账

| 项 | 结论 |
|---|---|
| 数据对象 | `state.ledger.{accounts, categories, transactions, budgets, recurring}`（5 个数组）；另有即时导出 CSV（非持久） |
| 存储 | `cike_web_v3.ledger`；无独立账本数据库/文件 |
| 关联 | `transactions.categoryId → categories.id`（可 null）；`transactions.accountId / toAccountId → accounts.id`；`budgets.categoryId → categories.id`（null=总预算）；`recurring.categoryId/accountId → categories/accounts`；删除分类会清空交易分类并删相关预算；账户删除=归档保留 |
| 生命周期 | 交易/预算/周期模板硬删除（可 undo 快照）；账户归档/恢复；周期记账手动执行，`lastExecutedMonth` 防重复；分类删除级联（只处理分类/预算/交易三类） |
| 时间/金额 | `transactions.date` 本地日 `YYYY-MM-DD` + `time` 本地 `HH:mm`；`createdAt/updatedAt` 毫秒；金额 yuan Number 浮点，经 `cents()` 到分；无 currency 字段 |
| 备份/迁移 | 全在 `state.json`；v5 校验/恢复时对引用与金额清洗；CSV 导出在外部（非数据源） |
| 风险 | ① **浮点金额精度**（银行/汇总对账差异风险）；② 无币种字段，未来多币种需迁移引入 `currency=CNY`；③ 无软删除、删除即消失；④ 分类新旧数据可同名重复；⑤ 总预算/分类预算唯一性只在导入校验与 UI 保证、无数据库约束；⑥ 周期记账无自动执行证据，若用户以为会自动扣款属于产品语义问题；⑦ 账户 type 分类较粗 |
| 审计状态 | 已确认（源码静态）；真机金额样例、是否存在历史脏数据待验证 |
| 源码 | `DEFAULT_LEDGER` 2796–2830 附近；`save-ledger` 7288–7326；`execute-recurring` 7455–7505；`del-category` 7415–7432；`sanitizeImportedState` 1707–1760 |

### 模块 5｜统计

| 项 | 结论 |
|---|---|
| 存储定位 | **无独立存储**，全部实时派生计算；读取 `focusSessions`、`records`、`actions`、`goals`、`ledger`、`settings.birthDate/lifeExpectancy`、`usage_daily`（若有使用页联动）等 |
| 写入 | 无统计专属落盘；`showUsefulRatio` 等偏好写 `settings` |
| 备份/迁移 | 无需迁移统计表；迁移源数据后重算即可；若 Stage 16 更改统计口径，需在验收时对比关键指标（而非迁移缓存） |
| 风险 | 与源数据一致性绑定；时间边界（本地日/月、时区变化）会影响统计；旧版依赖 `deletedAt` 过滤，迁移需保持软删除语义否则统计虚高；删除记录/交易不可恢复导致统计不可回溯 |
| 审计状态 | 已确认（源码静态） |
| 源码 | `renderStats` 4509–4675；`renderUsagePage` 4677–4745 |

### 模块 6｜手机使用

| 项 | 结论 |
|---|---|
| 数据对象 | SQLite `cike_usage.db:usage_daily`（`package_name, day, foreground_ms, enter_count, last_time_used, updated_at`）；`cike_usage_prefs`（`last_refresh, last_range`）；可选 Root 只读快照 `cike_root_read`（`snapshot` JSON） |
| 存储 | 原生私有数据库 + 2 个 prefs（+ 1 个 Root prefs 文件） |
| 关联 | 包名无外键（系统包名）；Root snapshot 独立，不与 usage_daily 做表级关联；展示层按包名/日期聚合 |
| 生命周期 | `UsageStatsManager` 采集 → 按天写库 → 滚动保留约 90 天（自动删旧）；Root 仅当前快照，无历史；无软删除/无 schema 版本升级 |
| 备份/迁移 | **均不在 v5 ZIP**；`cike_usage.db` 需原生补充导出（或放弃）；`cike_usage_prefs` 仅节流元数据可弃；Root snapshot 可选不迁 |
| 风险 | ① **丢失风险高**（仅存原生，系统备份关闭，清空数据不清它还造成“假清空”）；② 90 天滚动截断不可回溯；③ 使用权限不随迁移，需重授；④ 高敏感（应用使用画像）；⑤ 若用户换机/重装前未导出即永久丢失；⑥ 数据库仅版本 1 无迁移升级路径，Stage 16 若新增字段需 Room migration；⑦ 包名/中文应用名依赖系统 PackageManager 实时解析，不存储标签 |
| 审计状态 | 已确认（源码静态）；真机行数/日期跨度/包数量/权限状态待验证 |
| 源码 | `UsageStatsRepository.kt`（DB 建表 263–279、采集/清理逻辑）；`cike_root_read` 读写见 `RootReadGateway.kt`；`renderUsagePage` 4677–4745 |

### 模块 7｜人生记录

| 项 | 结论 |
|---|---|
| 数据对象 | `state.records`（`kind:'quick'` 为主）、`cike_record_draft`（新建草稿）、IndexedDB 媒体（`photo_*` 原图 + `thumb_photo_*`） |
| 存储 | `cike_web_v3.records` + localStorage draft + IndexedDB `files` |
| 关联 | `records.photoId → files[photoId]`；缩略图约定键 `thumb_<photoId>`；无标签字典表（tags 内联字符串数组）；`mediaInUse` 检查引用 |
| 生命周期 | 新建（可带 1 张照片）；编辑（标题/事件时间/标签/照片）；收藏；删除→回收站（`deletedAt`）→恢复或永久删除；永久删除 8 秒后清理附件（需 `mediaInUse` 为假），但清理失败/提前关页可能遗留孤立媒体；草稿自动保存/恢复/丢弃；无启动时孤立附件清理 |
| 备份/迁移 | records 在 `state.json`；draft 在 `extras.recordDraft`；照片与缩略图在 ZIP `media/*.bin`（全部 `files` 键，总量 ≤120MB）；照片原始字节/MIME保留，原始文件名不保存 |
| 风险 | ① 媒体超 120MB 不能走内置备份（P0）；② 仅缩略图/缺原图（部分恢复或异常）→ 列表以缩略图替代，画质降级；③ 孤立原图/缩略图占空间并被打包；④ 草稿仅单个纯文本（不含已选照片/事件时间/标签）；⑤ 记录无 `updatedAt`，无法判断编辑时间；⑥ 照片选择 UI `accept=image/*` 但无 MIME 硬校验/大小限制，可存非图片/超大图；⑦ 删除/替换流程中途崩溃可能残留临时图；⑧ 记录文本/照片高敏感 |
| 审计状态 | 已确认（源码静态）；真机记录数量、附件总字节、孤立数、格式分布待验证 |
| 源码 | 记录/回收站 5246–5420；媒体处理 6935–7015；`save-record` 等 7700–7830；IndexedDB 2995–3173；`mediaInUse` 5309–5313 |

### 模块 8｜人生节点

| 项 | 结论 |
|---|---|
| 数据对象 | `state.lifeNodes`：`[{id, title, date, desc, createdAt}]` |
| 存储 | `cike_web_v3.lifeNodes` |
| 关联 | 独立无外键；部分统计/首页按年份/日期展示；不关联目标/记录 |
| 生命周期 | 新增/编辑/硬删除（确认后）；无回收站；无排序字段（按 `date` 字符串倒序） |
| 备份/迁移 | 完整在 `state.json`；迁移简单 |
| 风险 | 低：字段少；`date` 仅校验 `YYYY-MM-DD`，历史可能非法日期被清洗回落（请记录清洗差异）；时间线顺序同日期依赖数组顺序；`createdAt` 缺失时导入会填当前时间（需在报告中记录） |
| 审计状态 | 已确认（源码静态） |
| 源码 | `renderNodesOverlay` 5352–5395；`add-node/edit-node/del-node` 7740–7800 附近；`sanitizeImportedState` 1770 附近 |

### 模块 9｜每日回顾

| 项 | 结论 |
|---|---|
| 数据对象 | `state.records` 中 `kind:'daily_review'`；`settings.dailyReviewTime/dailyReviewEnabled/lastReviewPromptDate`；原生 `cike_native_reminders.review_enabled/review_time` |
| 存储 | 无独立表；复用 `records` + settings；提醒镜像在原生 prefs |
| 关联 | `records.kind='daily_review'`；按 `eventAt` 本地日匹配当天；`lastReviewPromptDate` 与提醒调度配合防重复通知；`extractReview` 三段前缀解析 |
| 生命周期 | 当天未填时可填；当天已存在未删除回顾时按钮为“更新回顾”；删除进回收站后当天可重新创建（回收站中可多条历史回顾）；`checkDailyReview` 到点且当天未完成且未提醒过时发本地通知或确认弹窗 |
| 备份/迁移 | 与 records 一起在 `state.json`；提醒计划需重建；`lastReviewPromptDate` 可随 settings 迁移但可能使新设备当天不重复提醒（可接受，需说明） |
| 风险 | ① **非结构化文本编码**（换行/前缀丢失会错位；建议 Stage 16 保留 `raw_text` + 结构化字段）；② 无唯一约束，允许同天多条（含已删）；③ 依赖 `eventAt` 本地日，跨时区编辑时归属可能变化；④ 无 `updatedAt` 无法区分最后修改；⑤ 提醒文案不落盘（系统通知文案由代码生成），无需迁移 |
| 审计状态 | 已确认（源码静态）；历史回顾是否存在解析异常需真机样本验证 |
| 源码 | `renderReviewOverlay/extractReview` 5395–5420；`checkDailyReview` 6645–6675；`save-review` 7790 附近；`ReminderScheduler.kt` |

### 模块 10｜AI 助手

| 项 | 结论 |
|---|---|
| 数据对象 | `state.aiMemory`（≤2000）、`state.aiHistory`（运行时≤100）、`state.aiCost`（≤100000）、`state.settings.ai*`（baseUrl/model/strong/proxy/scopes/confirm/allowHistory/usdToCny/priceTable）、API Key（`cike_secure` + Keystore）、悬浮窗消息/待结算用量（`cike_ai_overlay`）、悬浮窗布局/运行（`cike_ai_overlay_window/runtime`）、悬浮窗记账草稿 `cike_overlay_account_draft_v1` |
| 存储 | Web 主数据在 `cike_web_v3`；Key 在原生加密 prefs；悬浮窗会话/配置在 `cike_ai_overlay`（明文，含 `context`） |
| 关联 | `aiMemory` 注入上下文；`aiHistory` 与悬浮窗 messages 双写合并；`aiCost` 由 web 请求与 pending_usage 补记汇总；`aiReadScopes/aiWriteScopes` 决定可读数据与可执行动作；AI 动作可直接写任务/记录/节点/交易/预算/目标/记忆（6078–6240） |
| 生命周期 | 对话发送/取消/超时（20 秒）；`aiMessages` 仅内存；`aiHistory` 每次 push 截断 100；`aiMemory` 可增删；`aiCost` 每次请求新增（不截断注释 vs 导入上限）；悬浮窗消息 ≤30（含 error）、pending_usage ≤50；Key 可清空；无多会话/无 thread 表 |
| 备份/迁移 | state 部分随 v5；**API Key 绝不导出**（Keystore 不可导出）；悬浮窗 `messages/pending_usage` 不在备份；`recentHistory` 为派生副本；`config.context` 不迁；`overlay_window/runtime` 属桌面伙伴/运行态 |
| 风险 | ① API Key 必须重输（安全预期但需明确告知）；② 旧明文 Key 残留（迁移失败/无桥场景）不可带入新包；③ 历史截断：Stage 15 已丢旧对话，无法迁移“全部 AI 对话”；④ 悬浮窗会话未同步即迁移会丢 ≤30 条与待结算成本；⑤ `cike_ai_overlay.config.context`/messages 明文敏感；⑥ `aiRemoteNoticeAccepted` 等字段缺失或重置会影响是否再次弹远程告知；⑦ `aiReadScopes` 默认语义与注释矛盾，误迁移可能导致读取权限变宽/变窄；⑧ `aiCost` 浮点估算、可能为 null，不可当真实账单；⑨ AI 写操作产生的业务数据与手工数据无来源标注（除 `source` 仅用于 cost） |
| 审计状态 | 已确认（源码静态）；真机是否存在明文 aiKey、悬浮窗是否有未拉取消息/成本待只读验证 |
| 源码 | `MODEL_PRICING/modelPrice` 5690–5705；`callRemoteAI` 5750–5850；`aiPush` 5855–5870；`syncAiOverlayState/FromNative` 4845–4955；`aiApplyActions` 6078–6240；`AiOverlayStore.kt`；`SecureSecretStore.kt` |

### 模块 11｜系统设置

| 项 | 结论 |
|---|---|
| 数据对象 | `state.settings` 全部字段（§4.1）、`settings.bgId` 指向 IndexedDB 背景图、原生 `cike_native_reminders`（提醒计划）、`cike_ai_overlay_window`/`runtime`（悬浮窗布局/运行偏好，部分由设置同步）、`cike_root_read.enabled`、localStorage 辅助键（`cike_error_log`/`cike_last_splash`/`cike_onboarded_v1`/`cike_record_draft`） |
| 存储 | `cike_web_v3.settings` 为主；其余为衍生/原生镜像 |
| 写入 | `change` 事件委托（7920–8010）与输入事件委托（8000–8070）：主题、背景文件、动效、提醒、AI 配置、宠物参数、生日/预期寿命、导入/导出/清空等 |
| 备份/迁移 | settings 在 `state.json`（`aiKey` 删除）；背景图在 ZIP media；辅助键部分在 `extras.json`；原生提醒/悬浮窗/Root prefs 不在 ZIP |
| 风险 | ① 原生日志/提醒/布局残留；② 未知或旧版 settings 字段被清洗回落默认且不回显差异（枚举/范围 clamp）；③ `nativeReminders` 默认全关，迁移后需重授通知权限；④ 错误日志可能含敏感信息；⑤ 版本升级无 state schemaVersion，仅靠字段缺省推断；⑥ `bgId` 与媒体一致性 |
| 审计状态 | 已确认（源码静态）；真机设置差异/权限状态待验证 |
| 源码 | `DEFAULT_STATE` 2744–2796；`sanitizeImportedState` 1675–1810；设置页 `renderSettingsPage` 4980–5245；`change`/`input` 委托 7920–8070 |

### 模块 12｜鲸鱼娘桌面伙伴

| 项 | 结论 |
|---|---|
| 用户数据 | `state.settings.pet`（8 个角色参数，§4.1.1）；`cike_ai_overlay_window` 的 `dock/collapsed/bubble_x/bubble_y/pet_dock`（桌面布局偏好）；`cike_ai_overlay.config.pet`（同步副本）；`cike_ai_overlay_runtime.desired/last_error`（运行开关/错误）；AI 表情动作由运行时触发，**不落盘** |
| 资源 | App 自带 `res/drawable-nodpi/whale_*.png` 共 14 个表情图（约 2.2MB：aggrieved/angry/curious/happy/idle/jump/peek_left/peek/shy/sleep/surprised/thinking/wink/working）；`assets/web/whale_idle_preview.png`（203,258 字节）仅 Web 设置页预览；`WhaleCharacterView.kt` 内部表达式映射（如 happy/wink/curious/surprised/thinking/sleep/shy/angry/aggrieved/working/wave/jump/stretch/ai_complete/peek/peek_left/else idle 等）为代码映射，不是用户数据 |
| 动作状态 | `setPetAiState(kind, revertMs)` → 原生 `AiOverlayService.setPetAiState` → 主线程 `onExternalAiState` 更新静态表情（thinking/working/happy/aggrieved 等），带 revertMs 定时回落 idle；进程结束即丢失，**不应迁移** |
| 存储 | 角色设置随 `cike_web_v3.settings.pet` 进入 `state.json`；也被 `syncAiOverlayState` 写入 `cike_ai_overlay.config.pet`；布局在 `cike_ai_overlay_window`（不进备份、清空不删） |
| 备份/迁移 | `settings.pet` 可迁移；`config.pet` 派生不单独导；布局偏好可选迁移并 clamp 到新屏幕；内置 PNG 是 APK 资源，由 Stage 16 重新打包，不需要也不能从用户数据迁移；运行时状态丢弃 |
| 风险 | ① 不同设备分辨率/DPI 下旧 `bubble_x/bubble_y` 可能越界/不可见；② `cike_ai_overlay_window` 不在备份/清空导致“旧配置残留”；③ `pet_dock` 与 `settings.pet.defaultDock` 双写可能不一致，应以 settings 为准；④ 用户是否自定义过角色图片/动画？源码未发现自定义导入功能（**源码未发现，真机待确认**）；⑤ 动画资源文件名/映射需 Stage 16 复刻以保持一致 |
| 审计状态 | 已确认（源码静态）；真机用户是否改过悬浮窗位置待验证 |
| 源码 | `WhaleCharacterView.kt`；`AiOverlayService.kt`（WINDOW_PREFS、setPetAiState/onExternalAiState）；`renderSettingsPage` 宠物设置项 4980–5245；`syncAiOverlayState` 4845–4900 |

### 11.1 12 模块交叉检查矩阵

| 模块 | 是否写入持久化 | 主存储 | 是否在 v5 备份 | 是否被清空数据清除 | 迁移难度 | 关键依赖/风险 |
|---|---|---|---|---|---|---|
| 1 此刻首页 | 仅配置/用户动作写回源集合 | `cike_web_v3` 聚合 + `files[bgId]` | 是 | 是 | 低 | 纯派生，背景媒体一致性 |
| 2 清单与任务 | 是 | `state.actions/goals` | 是 | 是 | 中 | 双写引用、checkins 重复、旧 `daily` 目标 |
| 3 专注 | 是 | `state.focusSessions` + `cike_focus_state` | 是（含 extras） | 是 | 中 | 进行中计时跨机语义 |
| 4 记账 | 是 | `state.ledger.*` | 是 | 是 | 中高 | 浮点金额、引用完整性、无软删 |
| 5 统计 | 否（派生） | 读取各源集合 | 随源数据 | 随源数据 | 低 | 需重算并核对口径 |
| 6 手机使用 | 是 | SQLite + prefs + root prefs | **否** | **否** | 高 | 原生导出缺失、90 天滚动、高敏感 |
| 7 人生记录 | 是 | `state.records` + IDB `files` | 是（媒体≤120MB） | 是 | 高 | 媒体上限/孤立/软删/草稿 |
| 8 人生节点 | 是 | `state.lifeNodes` | 是 | 是 | 低 | 清洗日期回落 |
| 9 每日回顾 | 是 | `state.records(kind=daily_review)` + settings | 是 | 是 | 中 | 文本编码、无唯一键 |
| 10 AI 助手 | 是 | state AI 集合 + `cike_secure` + `cike_ai_overlay` | 部分（Key/悬浮窗不在） | 部分（config 残留） | 高 | Key 重输、历史截断、敏感明文 |
| 11 系统设置 | 是 | `state.settings` + 原生 prefs | 部分 | 部分 | 中 | 提醒重建、原生残留、schema 无版本 |
| 12 鲸鱼娘桌面伙伴 | 是 | `settings.pet` + `cike_ai_overlay_window` + 资源 | 设置部分 | 布局未清 | 低中 | 屏幕坐标、旧布局残留、资源复刻 |

---

## 12. 特殊数据专节（按用户指定清单）

| 特殊数据 | 实际位置与字段 | 是否落盘/可导出 | 敏感性标注 | 迁移结论 |
|---|---|---|---|---|
| 手机使用统计 | `cike_usage.db:usage_daily`（package_name, day, foreground_ms, enter_count, last_time_used, updated_at）；`cike_usage_prefs` | 落盘；**不在 v5 备份** | **高（敏感）** | 需原生只读补充导出；否则放弃；约 90 天滚动历史已不可逆截断 |
| Root 只读增强 | `SharedPreferences cike_root_read`：`enabled/state/last_checked/last_collected/snapshot`；snapshot 内 pid/name/processCount/foregroundServices/source/confidence/warnings | 落盘；不在备份 | **高（敏感）** | 动态快照建议不迁（可重采）；如用户要求仅作补充 JSON 可选导出 |
| AI API 配置 | `settings.aiBaseUrl/aiModel/aiModelStrong/aiProxy/aiReadScopes/aiWriteScopes/aiRequireConfirm/aiAllowHistory/usdToCny/aiPriceTable/aiRemoteNoticeAccepted`；API Key 在 `cike_secure` + Keystore alias `cike.ai.key.v1`；另 `cike_ai_overlay.config` 有 baseUrl/model/strongModel/proxy 副本 | 配置随 state；Key **不导出** | **极高（API Key / 代理地址）** | 配置迁移，Key 必须由用户重输并存入 Stage 16 Keystore；不得导出密文/明文 Key |
| AI 对话 | `state.aiHistory`（≤100 运行截断，role user/bot, content, at）；内存 `aiMessages`；`cike_ai_overlay.messages`（≤30，含 error，user/assistant/error）；`cike_ai_overlay.config.recentHistory`（≤30 派生副本） | 仅 state.aiHistory 随备份；悬浮窗消息不在备份；内存不落盘 | **高（敏感对话内容）** | 合并去重 state.aiHistory + overlay messages（丢 error）；历史已被截断不可恢复更早内容；context/recentHistory 不迁移 |
| AI 记忆偏好 | `state.aiMemory`（id,text,createdAt，≤2000）；AI 权限偏好 `aiReadScopes/aiWriteScopes/aiRequireConfirm/aiAllowHistory`（settings） | 落盘；随备份 | **高（个人长期记忆）** | 随 state 迁移；权限模型建议显式化（修复读默认语义歧义） |
| 通知/提醒 | Web 设置 `settings.nativeReminders{tasks,goals,life,focus}`、`dailyReviewEnabled/Time`；原生 `cike_native_reminders`（plan_json/plan_ids/focus_at/review_enabled/review_time）；系统通知权限 `POST_NOTIFICATIONS`、`RECEIVE_BOOT_COMPLETED` | 设置随备份；原生调度不进备份 | 中（含任务/节点标题进入通知的计划内容） | 设置迁移后在 Stage 16 用新 Alarm/WorkManager 重建；不迁移旧 plan/PendingIntent；关闭 Stage 15 提醒防双发 |
| 鲸鱼娘角色设置 | `settings.pet`（autoCollapse/collapseSeconds/hidePercent/defaultDock/opacity/size/animStrength/animMode）；`cike_ai_overlay.config.pet`（同步副本）；`cike_ai_overlay_window`（dock/collapsed/bubble_x/bubble_y/pet_dock） | pet 设置随备份；布局 prefs 不在备份 | 低（布局坐标中） | pet 设置迁移；布局可选/have 屏幕适配后迁移或重置；副本以 settings 为准 |
| 鲸鱼娘动画资源 | App 资源 `res/drawable-nodpi/whale_*.png`（14 个）+ `assets/web/whale_idle_preview.png` | 随 APK，不是用户数据 | 无 | 不需迁移；Stage 16 复刻资源并保留表情语义映射 |
| 鲸鱼娘动作状态 | `AiOverlayService` 内存字段/`setPetAiState`（thinking/working/happy/aggrieved/idle 等，按 revertMs 回落）；`cike_ai_overlay_runtime.last_error`（诊断） | 不落盘/仅诊断字符串 | 低 | 不迁移（运行态瞬态） |
| 主题/背景设置 | `settings.theme`（system/light/dark）、`settings.bgId`（IndexedDB `bg_*` 原图与 `thumb_bg_*`）、`motionLevel/fx*` 动效偏好 | 设置随备份；背景媒体随备份（≤120MB 总量） | 低-中（背景图可能私人） | 设置 + 背景原图/缩略图迁移；`bgId` 缺失时回退默认背景并报告 |

---

## 13. 完整性与一致性分析

### 13.1 孤立记录 / 失效附件

| 问题 | 是否可能 | 机制/证据 | 影响 | 迁移处理 |
|---|---|---|---|---|
| `records.photoId` 指向不存在的媒体 | 是 | 部分恢复允许缺附件（`validateBackup` 仅报告 `missingIds`，二次确认后可恢复）；IDB 被外部清理/异常；旧数据导入；`loadPhoto` 捕获失败只隐藏图片 | 记录裂图/无照片 | 导入前校验列出每个缺失引用；默认拒绝，用户知情后可选“缺失附件隔离并保留记录” |
| `settings.bgId` 指向不存在媒体 | 是 | 同上；`clear-bg` 清理失败或数据不一致 | 背景失效 | 回退默认主题并报告 |
| 只有 `thumb_*` 没有原图 | 是（低概率） | `saveMediaWithThumb` 先写原图再写缩略图，正常配对；异常写入/部分恢复/手工清理可单边；详情列表 `loadPhoto` 回退缩略图导致看似有图但原图缺失 | 原始画质丢失、备份仍有文件 | 媒体审计先按 `id`/`thumb_id` 配对，缺失原图标 WARN，不把缩略图伪造成原图；导出 `origins` 状态 |
| 孤立原图/缩略图（无任何记录或背景引用） | 是（较常见） | 打开记录面板选照片后未保存直接关闭/崩溃：`_pendingRecordPhotoId` 仅内存，不写 localStorage；永久删除后 8 秒清理回调在页面关闭时未执行；导入后旧媒体残留；`restoreJournal` 回滚残留 | 占用空间、备份体积占用 120MB 配额、隐私残留 | 迁移默认不导入孤立媒体（列清单交用户决定），或导入 staging quarantine 区；不计入源引用校验失败 |
| `restoreJournal` 残留 | 是（仅恢复中断/崩溃） | 恢复流程写入 `current`，正常提交/回滚后删除；进程被杀/页面异常可残留；包含全量旧媒体快照 + localStorage 快照 | 存储翻倍、隐私残留；v5 备份不包含它但也不检测它 | 迁移前只读报告其存在/大小；不迁移；提醒用户可在 Stage 15 内再次恢复/清空或从私有目录清理（需授权） |
| `actions.goalId` / `stageId` 悬空 | 是 | 运行时删除目标/阶段/改目标均有清理路径，但导入清洗是否做存在性校验需复核；异常写入/手工导入可悬空；`stages[].linkedActions` 删除动作时从不反向清理 | 任务关联丢失/进度计算错；悬空 ID 仍被计入 `computeAutoProgress` 时可能少算 | 迁移前引用图校验；悬空 goalId/stageId 置 null 并计入报告；`linkedActions` 按 actions 存在性过滤/保留审计 |
| `ledger` 引用失效 | 是 | 删除分类清空交易分类/删预算；账户仅归档；导入清洗对无效引用可能保留原串（需逐字段复核）；周期模板引用的分类/账户失效时执行会阻止 | 显示未分类/无法展示账户/周期不能执行 | 校验并映射；账户缺失时建“未知账户”占位或报告阻断；分类 null 合法；周期失效列 WARN |
| `checkins` 重复日期 | 是 | 导入清洗仅过滤合法日期，不查重；运行时 UI 切换 prevents 单日重复，但历史/导入可重复 | 打卡统计重复计 | 去重并报告，或保留原数组 + 唯一索引冲突报告 |
| `budgets` 重复 categoryId/多个 null | 导入被拒（校验层） | `importLimitViolations` 显式拒绝重复预算；运行时 UI 保证唯一 | 正常不出现；旧数据/直接改存储可能 | 迁移前先按 categoryId 合并或阻断报告 |
| 跨实体 ID 撞车 | 低 | `uid()` 不同实体共享生成方式，不同命名空间独立；引用均带类型语义，跨命名空间撞车通常无害；导入 `idAllocator` 按 kind 独立命名空间 | 仅当用错表关联时错配 | Stage 16 采用每表独立主键 + `legacy_type+legacy_id` 映射 |
| `aiHistory` / overlay messages / recentHistory 重复或缺失 | 是 | 双写与拉取合并；去重粒度 `(at, role, content)`；error 角色不进 state；各自有 30/100 截断 | 重复对话/±30 条缺失 | 合并去重算法 + 审计去重计数；记录被截断/丢弃数量供用户确认 |

### 13.2 重复、旧字段、迁移历史

1. **旧版 localStorage 键残留**：`cike_web_v1/v2` 只在 v3 缺失时被读，迁移后不删除；可能长期并存成为“幽灵副本”。清空才删；导出备份只含当前 `state` 与本次 extras，不含旧键。
2. **旧版 `goals.kind='daily'` 兼容**：`migrateState` 与 `sanitizeImportedState` 会把 `daily` 归为 `habit`（或迁移为 actions，具体旧版兼容分支见 2805–2920）；旧数据可能缺 `horizon`、`stages/checkins/history/progressManual` 等字段，靠默认补齐。**迁移前的规范化应由审计报告记录每个被默认填充/丢弃的旧字段计数（待真机数据验证）。**
3. **备份历史**：格式 `cike-backup` v4（仅 JSON + dataURL 媒体，无校验和/extras）与 v5（ZIP + manifest + extras + SHA-256/FNV 校验）；app 内同时存在用户 SAF 导出文件、私有 `protection_backups` 20 份历史快照。**真机现存哪些导出文件与保护备份数量/时间待验证。**
4. **settings 字段差异**：`DEFAULT_STATE` 无 `aiRemoteNoticeAccepted`、`aiPriceTable`，但清洗层会保留；清洗层对未知字段直接丢弃（不写入 `st.extend`）；枚举非法值会静默回落默认（如 `motionLevel/ambientType/theme/pet.animMode`）；`aiReadScopes/aiWriteScopes` 对象最多保留 60 项；`favoriteQuotes` 最多 200 条。
5. **不可导出项**（相对于内置 v5 备份）：原生 `usage_daily`、`cike_usage_prefs`、`cike_root_read`、`cike_native_reminders`、`cike_ai_overlay` 三键、`cike_ai_overlay_window`、`cike_ai_overlay_runtime`、`cike_secure`（含 Keystore）、`protection_backups`、`restoreJournal`、旧 localStorage 键 `cike_web_v1/v2`、`cike_overlay_account_draft_v1`、运行时 `aiMessages`/undo/待保存照片/内存专注未落盘部分。
6. **时间一致性**：历史日期字符串按设备本地时区生成但无时区标记；换设备/改时区后按字符串原样保留最安全；`eventAt/at/createdAt` 是绝对毫秒；`cike_usage.day` 按旧设备本地日，迁移后不要按新设备时区重算。`sec` 与 `at` 推算开始时间等。

### 13.3 容量、截断与保存失败

- 主 state 全量 JSON 写在单键 `cike_web_v3`，无分片；localStorage 有配额（典型 ~5MB/源，WebView 具体配额待真机确认）。当 `records`（50k 上限、单条 2 万字）、`aiCost`（100k）、`transactions`（100k）等增大时可能触顶；`saveState` 失败会提示并支持重试/导出（1538 附近），但**失败期间内存新数据未落盘**，迁移只读取已落盘内容，可能少最近一次修改 → 迁移前要求用户在 Stage 15 确认保存无错误提示。
- 单条 `safeText` 截断 `MAX_TEXT=20000`、`title 500`、`note 4000` 等；导入时超限或字段非法会被清洗/截断/回落，**不会保留原始非法值**；迁移校验必须报告“清洗差异”。
- 历史上限：`aiHistory` 100（运行时）意味着最旧对话已丢失；`history` 50；`usage_daily` 90 天；备份媒体 120MB；这些是**Stage 15 已发生的数据丢失边界**，Stage 16 无法逆向恢复，只能保现存。

### 13.4 无证据 / 待确认项（统一标注）

| 项 | 状态 | 说明 |
|---|---|---|
| 真机 `/data/data/com.cike.app` 实际文件大小、行数、键值 | **待验证** | 需真机只读检查（root 或 adb backup 不可用因 allowBackup=false）；本审计未连接设备 |
| WebView `Local Storage` / `IndexedDB` 具体目录名（含 origin 目录命名） | **待验证** | 随 Android System WebView 版本变化 |
| 用户实际是否存有视频/语音/录音/PDF/Word/TXT 业务附件 | **未发现（源码）/待确认（真机）** | 源码无相关 UI/权限/存储路径；用户可能通过外部应用另存了文件（不在 Stage 15 管理范围） |
| 历史 `cike_web_v1/v2` 是否仍存在 | **待验证** | 若存在需决定是否 Quarantine 而不是合并 |
| 是否存在明文 `state.settings.aiKey` 残留 | **待验证** | 依赖历史版本及 Keystore 迁移是否曾失败 |
| `restoreJournal` 是否残留及大小 | **待验证** | 仅异常恢复中会出现 |
| `protection_backups` 实际数量、总大小、最早/最新时间 | **待验证** | 每次恢复前生成，最多 20 份 |
| 用户外部 SAF 导出文件与「存照片」副本位置/新旧 | **待验证** | 在应用私有目录之外，应用无记录 |
| `cike_usage.db` 实际最早日期/包数/权限授予状态 | **待验证** | 受 90 天滚动限制 |
| 原生日志/错误日志是否含敏感内容 | **待验证** | `cike_error_log` 内容取决于用户历史异常 |
| `focusSessions.sec` 是设定时长还是实际用时 | **已复核确认** | `finishFocus` 4192–4208：`sec = durationSec - remainingSec`（实际用时），`used >= 60` 才写入；`auto` 结束时 `feeling=''` |
| 鲸鱼娘是否支持用户自定义角色图片/动画 | **未发现/待确认** | 源码只发现内置 `whale_*.png` |

---

## 14. 审计结论与建议衔接

1. **数据资产核心在 Web 层**：`cike_web_v3` 单键承载 13 个业务集合与 36 个设置项，配合 IndexedDB 图片即可覆盖 12 个模块中的绝大部分（1/2/3/4/5/7/8/9/11/12 及 10 的 Web 侧）。
2. **原生层是迁移盲区**：SQLite 使用统计（模块 6）、悬浮窗会话/待结算成本、Root 快照、提醒调度、窗口布局均不在内置备份中；需在 Stage 16 方案中设计“原生补充只读导出（需用户授权后续在 Stage 15 加只读导出入口或 root 只读拉取）”或明确放弃并取得用户确认。
3. **安全边界不可突破**：API Key 采用 Android Keystore 加密且不可导出，Stage 16 必须要求用户重新输入；任何迁移包/日志严禁包含 `cike_secure`、明文 `aiKey`、Keystore 材料；`context` 与 `cike_error_log` 默认不进包或需脱敏。
4. **内置备份不足以单独承载完整迁移**：120MB 媒体上限、OOM/桥大小边界、不含原生层、不包含旧键与恢复日志；建议 Stage 16 导入器同时是“校验器+转换器+回滚器”，并优先支持从真机应用私有目录只读拉取或经授权的 Stage 15 只读导出器生成标准迁移包。
5. **迁移方案详见** `Stage16-数据迁移方案建议.md`；风险逐项处理见 `Stage15-数据迁移风险清单.md`；媒体专项见 `Stage15-多媒体附件存储审计报告.md`；12 模块结构化索引见 `Stage16-数据结构审计总表.csv`。

---

## 附录 A：关键源码证据索引（`assets/web/index.html` 除注明外）

| 主题 | 行号 / 文件 |
|---|---|
| 存储键、备份格式常量、ID 约束 | 1362–1372 |
| 校验函数 / 清洗 / 导入限制 / sanitizeImportedState | 1373–1830 |
| 快照与回滚 / 导出 / 保护备份桥 / buildBackup | 1843–2000 |
| parseBackup / validateBackup / restoreBackup / 清理恢复日志 | 2028–2410 |
| clearAllAppData / hardResetAppData | 2409–2478 |
| 撤销附件清理 / 恢复日志处理 | 2614–2626、3050–3075 |
| DEFAULT_STATE / DEFAULT_LEDGER / migrateState / loadState / saveState | 2744–3010 |
| IndexedDB 打开 / CRUD / makeThumb / saveMediaWithThumb / dropMediaWithThumb | 2995–3173 |
| 背景 / 时间层 / 首页 / 专注 / 统计 / 使用页 | 3175–4830 |
| AI key 迁移、悬浮窗同步、设置页、记录、节点、回顾 | 4745–5420 |
| AI 模型定价、请求、成本、历史、记忆上限 | 5690–5870 |
| AI 动作写入各类业务对象 | 6078–6240 |
| 悬浮窗草稿 / 每日回顾提醒检查 | 6433–6675 |
| 账单 CSV / 背景与记录照片处理 | 6935–7015 |
| 备份导出入口 / 保护备份恢复/删除 / 清空 | 6906–6934、7593–7630 |
| 记录编辑/照片/节点/回顾/AI key 清空等 action | 7680–7920 |
| 设置与输入事件委托 | 7920–8070 |
| `migrateLegacyAiKey` 启动调用 | 4766–4780、8285 |
| 原生存储 | `UsageStatsRepository.kt`、`AiOverlayStore.kt`、`BackupVault.kt`、`SecureSecretStore.kt`、`RootReadGateway.kt`、`ReminderScheduler.kt`、`AiOverlayService.kt`、`WhaleCharacterView.kt`、`HostBridge.kt`、`HostProtocol.kt`、`MainActivity.kt` |

---

# 第二部分｜Stage15-多媒体附件存储审计报告

> 原独立文件：`Stage15-多媒体附件存储审计报告.md`（内容原样整合，仅调整标题层级归属）

> 审计对象：`cike-android-stage15-source.zip` 解压工程（`com.cike.app`，versionName `1.3.0-stage15`）
> 审计日期：2026-12-20
> 审计性质：**只读静态源码审计**（未运行工程、未修改任何 Stage 15 源码/资源/数据、未连接真机、未导出真实用户附件）。
> 路径与行号口径：`android/app/src/main/assets/web/index.html` 行号；原生位于 `android/app/src/main/kotlin/com/cike/app/`；资源位于 `android/app/src/main/res/` 与 `assets/`。运行时实际 IndexedDB 内容/字节数与外部导出文件均标「**待验证**」。

---

## 0. 结论摘要（直接回答）

1. **Stage 15 唯一在管的多媒体附件类型是「图片」**：① 人生记录照片（每条记录至多 1 张）；② 主题背景图（全局 1 张）；③ 上述两者的 480px JPEG 缩略图。全部存于 WebView IndexedDB `cike_media` 的 `files` objectStore。
2. **未发现视频、音频/录音/语音、PDF、Word、TXT 或其它文档附件的任何支持**：无对应选择器入口、无存储键/表、无上传/下载/播放器路径，Manifest 也无 `CAMERA`、`RECORD_AUDIO`、外部存储读写权限。此类文件若用户手里存在，属于**其它应用/用户自行另存的文件，不归 Stage 15 管理，不能从 Stage 15 迁移**（真机是否存在另说，标「未发现（源码）/待确认（真机）」）。
3. **可迁移性结论**：
   - **记录照片原图 + 背景图原图 + 缩略图：可完整迁移**（前提：IndexedDB 完整、单次媒体总量 ≤120 MB 走内置 v5 ZIP；若 >120 MB 必须走原生只读导出/补充导出，否则 Stage 15 内置备份会直接失败）。
   - **原始画质**：原图以用户所选文件的原始字节、原始 MIME 写入 IndexedDB，不压缩、不重编码、保留 EXIF；缩略图是有损 JPEG（长边 480 px、quality 0.82），仅用于列表预览；若原图丢失只剩缩略图，会降级显示，**迁移时不可把缩略图当原图**。
   - **原始文件名**：**未持久化保存**（`File.name` 在保存时被丢弃，只保留 Blob 内容与 MIME）；备份包内媒体文件名为顺序号 `media/000001.bin` 等，仅 `manifest.json` 保留 `id/type/size/checksum`。迁移后无法还原拍摄/原始文件名，只能由 Stage 16 按规则重新命名。
   - **不能迁移/不应迁移**：`restoreJournal` 恢复快照（不是业务附件）、`protection_backups` 历史保护 ZIP（旧整包快照，默认不导入）、App 内置鲸鱼娘 PNG 资源（APK 资源，非用户数据）、运行时孤立临时文件（默认不导入，可列清单）。
4. **无外部 URI 依赖**：照片来自系统文件选择器后立即复制进 IndexedDB，不保存 `content://` 持久授权或外部路径，因此**不存在“原相册文件被移动/删除导致附件失效”的问题**（应用内副本独立）；但应用卸载/清数据/系统清除存储会整体丢失（`allowBackup=false`）。

---

## 1. 审计范围与方法

| 项 | 说明 |
|---|---|
| 已检查源码 | `index.html` 全量媒体相关函数（导入/缩略图/IDB CRUD/读取/清理/备份/恢复/清空/导出照片）；`MainActivity.kt`、`HostBridge.kt`、`HostProtocol.kt`（导出桥与 SAF）；`BackupVault.kt`（保护备份）；`AndroidManifest.xml`（权限）；`res/`、`assets/` 资源清单 |
| 全量关键词检索 | `image`、`photo`、`bg_`、`thumb_`、`IndexedDB`/`indexedDB`、`Blob`、`FileReader`、`accept=`、`<input type="file"`、`video`、`audio`、`pdf`、`doc`、`txt`、`speech`、`recorder`、`camera`、`MediaStore`、`getExternal` 等；仅命中图片相关处理与导出 `text/csv`、`application/zip`、照片另存；无音视频/文档附件链路 |
| 未执行项 | 未真机读取 IndexedDB 实际键列表、对象数、字节数、MIME 分布、缩略图配对率、孤立对象数量、`restoreJournal` 是否残留；未读取外部 Downloads/Documents 下旧导出文件；均标「待验证」 |

---

## 2. 媒体存储全景

```
/data/data/com.cike.app/   （应用私有沙箱；具体 WebView 目录名待真机确认）
├─ app_webview/Default/IndexedDB/<origin>.indexeddb.leveldb/   ← IndexedDB: cike_media (version 2)
│    ├─ objectStore "files"           : key 字符串 → Blob
│    │     ├─ "photo_<uid>"           : 记录照片原图（原始字节/原始 MIME/EXIF）
│    │     ├─ "thumb_photo_<uid>"     : 记录照片缩略图（JPEG, ≤480px, q0.82）
│    │     ├─ "bg_<uid>"              : 主题背景原图（原始字节/原始 MIME）
│    │     └─ "thumb_bg_<uid>"        : 背景图缩略图（JPEG）
│    └─ objectStore "restoreJournal"  : key "current" → 恢复前全量快照（含全部 files 的 Blob）
├─ shared_prefs/…                     : 不含媒体二进制；cike_ai_overlay_window 仅含悬浮球屏幕坐标
├─ files/protection_backups/*.zip     : 历史保护备份（每个是 v5 全量 ZIP，内含媒体副本，≤20 个）
└─ databases/cike_usage.db            : 纯文本/数值，无媒体
（应用沙箱之外）
└─ 用户通过系统「另存为」选择的任意位置：备份 ZIP、账单 CSV、单张记录照片副本（非应用管理，待验证）
```

**存储位置（推断，待真机确认）**：
- IndexedDB 实际 LevelDB 目录：`/data/data/com.cike.app/app_webview/Default/IndexedDB/<origin>.indexeddb.leveldb/`，origin 由 WebView 本地资产映射域名决定（通常类似 `https_appassets.androidplatform.net_0.indexeddb.leveldb`，不同 Android System WebView 版本可能不同）。
- 不存在 `filesDir/photos` 或 `cacheDir` 媒体目录（源码只通过 IndexedDB 存 Blob）。

---

## 3. 各类媒体逐项审计

### 3.1 记录照片（人生记录附件）

| 审计项 | 结论 | 证据 |
|---|---|---|
| 入口 | 记录面板「附带照片」按钮触发隐藏 `<input type="file" id="recPhotoFile" accept="image/*">`；选完文件走 `handleRecordPhoto(file)` | 5280 附近、6950–6990、`input` 委托 8000–8070 |
| 校验 | `file instanceof Blob && file.size > 0`；**无 MIME 白名单校验、无文件大小上限、无图片解码前置校验**（`accept="image/*"` 仅是系统选择器建议，可被非图片文件/超大文件绕过） | 6970–6983 |
| 存储方式 | `saveMediaWithThumb(file, 'photo_')`：`id = 'photo_' + uid()`；先 `putFile(id, file)` 存原 Blob，再 `makeThumb` 生成缩略图并 `putFile('thumb_'+id, thumb)`；缩略图失败只 `logError` 不阻断（原图仍保存） | 3158–3170、3138–3157 |
| 原图质量 | 原 `File` Blob 原样存储，不缩放、不重编码、不剥离 EXIF；MIME 取浏览器识别的 `file.type`；**原始文件名 `file.name` 未保存** | `putFile` 直接存 file；源码注释「原图按原始格式保存，列表使用缩略图」 |
| 缩略图 | `createImageBitmap(blob)` → canvas 等比缩放至长边 ≤480 → `canvas.toBlob('image/jpeg', 0.82)`；仅预览，不替代原图 | `makeThumb` 3138–3154 |
| 关联 | 每条 `records` 最多 1 个 `photoId`；`record.photoId = photo_<uid>`；缩略图键为其加 `thumb_` 前缀，不单独存 DB 引用；渲染 `<img data-photo="photoId">` → `loadPhoto` 先取 `thumb_<id>`，无则取原图 `id` | `loadPhoto` 3505–3520、`recordCardHtml` 5315–5330、`save-record` 7700–7790 |
| 保存时序 | 选图后先写入 IDB，仅把 `photoId` 放内存 `window._pendingRecordPhotoId`；**保存记录时**才写入 `records[].photoId`。未保存前关闭/崩溃/取消：取消与替换有清理；崩溃/关页时内存 ID 丢失 → 成为**孤立原图 + 缩略图** | `handleRecordPhoto` 6968–6985、`discardPendingPhoto` 6986–6993 |
| 编辑 | 可更换照片：新图先保存；保存记录成功后旧图按 `mediaInUse` 决定是否删除（8 秒撤销期后） | 7700–7790 附近 |
| 删除 | `del-record` 为软删除（设 `deletedAt`），**照片保留**（回收站仍指引用）；回收站「永久删除」8 秒后才 `scheduleMediaCleanup` → `mediaInUse(id)` 检查（records 含回收站 + `settings.bgId`）→ 删除原图与缩略图 | `renderRecordsTrash` 5296–5310、`mediaInUse` 5309–5313、`scheduleMediaCleanup` 2614–2626、`purge-record` 7800–7812 |
| 撤销窗口 | 删除后 8 秒内可撤销；期间不删图；若 8 秒后回调因页面关闭未执行，可能留下无引用媒体，无启动 GC | 2614–2626、7802–7803 |
| 导出 | ① 备份 ZIP 把 `files` 全部键（含原图/缩略图/孤立）打包为 `media/NNNNNN.bin`；② 记录卡片「存照片」读原图 Blob → `saveBlobToDevice` → SAF 另存到用户选择位置（生成外部副本，文件名/命名规则以实际导出逻辑为准，待真机确认） | 1950–1995、`save-photo` 6935–7015 与 7690 附近 |
| 失效风险 | 记录 `photoId` 指向的键不在 IDB：占位/裂图（`loadPhoto` 捕获后只写错误日志）；只存在 `thumb_*` 没有原图：列表能显示缩略图但画质降级、导出/存照片可能失败或得缩略图；`images[].photoId` 共享时由 `mediaInUse` 保护 | 3505–3520、5309–5313、`validateBackup` 2120–2140 |

### 3.2 主题背景图

| 审计项 | 结论 | 证据 |
|---|---|---|
| 入口 | 设置页选择背景文件 `bgFile` → `handleBgFile(file)`；无背景时回退 CSS/默认样式 | `handleBgFile` 6955–6977、`pick-bg`/`clear-bg` 7520–7530 |
| 校验与保存 | 与记录照片同一套：`Blob && size>0`，`saveMediaWithThumb(file, 'bg_')` → `bg_<uid>` 原图 + `thumb_bg_<uid>` | 3158–3170、6958–6964 |
| 关联 | 单值 `state.settings.bgId`；保存 state 失败则回滚 `bgId` 并删除新图；换新背景成功后删除旧 `bg_*` 及其缩略图（若失败则 toast 警告，可能留下孤立旧背景） | 6962–6975 |
| 质量 | 原图原始字节/MIME/EXIF 保留（同上）；缩略图 JPEG 480px | 同上 |
| 导出/迁移 | 背景图被 ZIP 打包并计入 120MB 限额；`validateBackup` 检查 `settings.bgId` 是否在媒体清单内；缺图时报告为受影响项（背景图） | `mediaRefsOf`、`validateBackup` 2135–2140 |
| 失效风险 | `bgId` 指向不存在的键（部分恢复/IDB 丢失/清理失败）；背景图只有原图无缩略图时仍可显示（`applyBackground` 直接读原图或回退），不影响主功能；旧背景未清理时成孤立媒体；主题亮暗 `settings.theme` 是枚举非媒体 | 3175–3231、5309–5313、7524–7529 |

### 3.3 缩略图

| 审计项 | 结论 |
|---|---|
| 生成 | `makeThumb(blob, maxSide=480, quality=0.82)`；`createImageBitmap` 可能对 `HEIC/AVIF/损坏图/非图文件` 抛错，此时只记日志，不生成缩略图；GIF 等动图缩略图为静态首帧，原图仍保留动画；SVG 等可绘制格式取决于 WebView 支持 |
| 命名 | `thumb_` + 原图 ID（如 `thumb_photo_<uid>`、`thumb_bg_<uid>`），与原图同存 `files` store；与照片/背景共用键空间 |
| 质量角色 | 有损 JPEG、长边 ≤480、q=0.82，仅列表/背景预览用；**绝不可当原始质量** |
| 备份影响 | 备份 `files` 全部键，因此每个附件会同时打包原图 + 缩略图，**媒体文件数量≈原图数×2**（无缩略图则 ×1），且缩略图也占 120MB 总量额度；迁移包应把 `thumb_*` 识别为派生缩略图而非独立附件 |
| 缺失影响 | 缩略图缺失 → `loadPhoto` 回退原图，自动修复/可重建；原图缺失只剩缩略图 → 画质永久降级，须报告 |
| 迁移建议 | Stage 16 可保留原缩略图迁移或按原图重新生成（需注意动图/透明图/方向 EXIF 的缩略图方向差异）；`media_assets` 表显式区分 `original` 与 `thumbnail` 角色 |

### 3.4 `restoreJournal`（IndexedDB 第二 store）

| 审计项 | 结论 |
|---|---|
| 位置/键 | `cike_media` v2 的 `restoreJournal` store，key 固定 `'current'` |
| 内容 | 恢复备份流程在改动任何持久数据前写入的快照：localStorage 全部 `cike*` 键的原值 + `files` store 全部 Blob 的副本 + 阶段信息（详见 `writeRestoreJournal` / `readRestoreJournal` 3050–3075） |
| 何时存在 | 仅“恢复备份”进行中或异常中断后残留；正常提交/回滚后 `deleteRestoreJournal` 删除 |
| 性质 | **恢复事务日志，不是用户附件**；不进入 `buildBackup`（只读 `files` store）；不进入 v5 备份 |
| 风险 | 若残留：① 以 Blob 副本形式约占与当前媒体库等量的空间（可能很大）；② 含旧数据（含已删除记录的照片/旧设置）形成隐私残留；③ 无界面展示/入口清除（只有下一次恢复成功或整库清空才删）；④ 可能被备份/空间清理忽略但实际占配额 |
| 迁移结论 | **不迁移**；真机需只读检查是否存在及大小并在报告中单列；若存在，建议让用户在 Stage 15 完成一次恢复或清空数据后再导出最新数据，或由只读导出器报告并跳过 |

### 3.5 用户导出到外部存储的媒体/文件

| 项目 | 来源代码 | 性质 | 备注 |
|---|---|---|---|
| 备份 ZIP（`cike-backup-*.zip`） | `exportBackup` 6906–6934 → SAF | 整包副本（含全部媒体 + state + extras） | 不在应用私有目录，可能被用户放在下载/网盘；**路径/份数/时间待验证**；不能自动扫描 |
| 单张记录照片副本 | `save-photo` → SAF | 原图 Blob 副本 | 用户主动导出，可能遗失/过期；不是应用数据源 |
| 账单 CSV（`cike-bills-*.csv`） | `export-csv` → SAF | 文本表格（非附件） | UTF-8 BOM，防公式注入；不含图片 |
| 保护备份 ZIP（私有目录） | `files/protection_backups/` | 旧整包快照（≤20 个，单个 ≤~180M 字符 base64 输入） | 不属于“附件”，见 §5 |

### 3.6 非图片类附件审计（逐类核对）

| 类型 | 源码是否发现支持 | 选择器/权限/存储/代码路径 | 结论 |
|---|---|---|---|
| 视频（mp4/mov/…） | **未发现** | 无 `<input accept="video/*">`、无 `<video>` 存储引用、无 `MediaRecorder`/`CAMERA`/`READ_MEDIA_VIDEO`、无对应 IDB 键前缀；`accept="image/*"` 仅图片 | 无视频附件；如用户实际存有视频，属于外部应用文件，Stage 15 不能迁移 → 待真机确认 |
| 音频/语音/录音 | **未发现** | 无 `RECORD_AUDIO` 权限；`ambientType` 的 rain/tick 是内置/生成白噪音非录制；AI 无语音输入代码 | 无录音/语音附件；`expo`/外部录音不归本应用 |
| PDF | **未发现** | 无文件选择入口、无 PDF 存储/预览依赖或 Java 层文件复制 | 无；用户另存 PDF 不归 Stage 15 |
| Word（.doc/.docx） | **未发现** | 同上 | 无 |
| TXT / 纯文本文件 | **未发现为附件** | 文本仅存于 records/notes/AI/drafts 等 JSON 字符串；无 `.txt` 文件导入/保存附件 | 不是附件；若需迁移纯文本可导出 JSON/备份，而非文件型 TXT |
| CSV | 仅导出（账单） | `export-csv` 写文本到 SAF 外部，不留在应用 | 不是应用内附件；不自动迁移 |
| 其它任意二进制 | 理论可被 IDB 存（无 MIME 强校验） | 若用户通过文件选择器绕过 `accept=image/*` 选到非图片，`handleBgFile`/`handleRecordPhoto` 会将其原 Blob 存为 `bg_*`/`photo_*`；缩略图生成失败只记日志，仍占记录 `photoId` | 源码未设计为非图片附件；迁移验证时应检测非图片 MIME/魔数并列为异常对象，保留原字节或交用户决定，不强行解码 |

> 权限证据：`AndroidManifest.xml` 权限列表仅 `INTERNET`、`POST_NOTIFICATIONS`、`RECEIVE_BOOT_COMPLETED`、`SYSTEM_ALERT_WINDOW`、`FOREGROUND_SERVICE`、`FOREGROUND_SERVICE_SPECIAL_USE`、`PACKAGE_USAGE_STATS`——不含相机、麦克风、读取/写入外部存储权限。

---

## 4. 命名规则、目录映射与关联关系

### 4.1 应用内命名规则

| 对象 | 键/ID 规则 | 示例 | 生成位置 |
|---|---|---|---|
| 记录照片原图 | `'photo_' + uid()`；`uid()` 为时间 base36 + 随机串 | `photo_m9x2k7a1zq4f` | `saveMediaWithThumb(file,'photo_')`（3158） |
| 记录照片缩略图 | `'thumb_' + 原图 id` | `thumb_photo_m9x2k7a1zq4f` | 3165 |
| 背景原图 | `'bg_' + uid()` | `bg_m9x2k7b2abcd` | `saveMediaWithThumb(file,'bg_')`（6959） |
| 背景缩略图 | `'thumb_' + 原图 id` | `thumb_bg_m9x2k7b2abcd` | 3165 |
| 备份 ZIP 内媒体文件 | `media/` + 6 位递增序号 + `.bin`（按 `listFiles()` 返回顺序） | `media/000001.bin` | `buildBackup` 1961 |
| 保护备份 | `cike-protect-<YYYY-MM-DD-HH-mm-ss>-<Date.now().toString(36)>.zip`，重名 `-2…` | `cike-protect-2026-12-20-14-30-00-m9x2k7.zip` | `restoreBackup` 2241–2242、`BackupVault.uniqueTarget` |
| 备份导出 | `cike-backup-YYYY-MM-DD-HHmm.zip` | `cike-backup-2026-12-20-1430.zip` | `exportBackup` 6909 |
| 账单 CSV | `cike-bills-YYYY-MM-DD.csv` | — | `exportCsv` |

### 4.2 关联关系（图）

```
settings.bgId ──1:1──▶ files["bg_<uid>"]（原图）
                         └─约定派生─▶ files["thumb_bg_<uid>"]（缩略图，可缺）

records[i].photoId ─1:1─▶ files["photo_<uid>"]（原图）
（可共享/导入重复引用）       └─约定派生─▶ files["thumb_photo_<uid>"]（缩略图，可缺）

restoreJournal["current"].mediaSnapshot ──复制──▶ 全部 files Blob（恢复日志）

protection_backups/*.zip ──内含──▶ media/*.bin（快照副本，旧数据）
```

- **外键约束全部在 JS 层**：IDB 无外键、无反向索引；`mediaInUse(id)` 只查 `settings.bgId` 与 `records[].photoId`（含回收站记录），不查 `restoreJournal`，也不检查 `thumb_*` 自身是否被孤立引用。
- **共享附件**：正常 UI 不产生多记录共享同一 `photoId`，但 v5 导入允许；永久删除时 `mediaInUse` 会保留仍被其它记录（含回收站）引用的图；迁移保留共享关系需按原 ID 图映射到同一新资产主键。

### 4.3 生命周期状态图（记录照片）

1. `选择图片` → `files[photo_id]` + `files[thumb_photo_id]` 写入，`_pendingRecordPhotoId=photo_id`（仅内存）。
2. `取消/替换` → 删除旧临时原图+缩略图；`页面关闭/崩溃` → ID 丢失，媒体变**孤立**（仍在 `files`，无 GC，备份仍打包）。
3. `保存记录` → `records[i].photoId = photo_id`。
4. `删除记录` → `deletedAt=now`（软删除），媒体保留（回收站可恢复）。
5. `永久删除` → 延迟 8 秒 → `mediaInUse` 为假 → 删除原图+缩略图；清理失败或提前关页 → 可能残留孤立。
6. `清空所有数据` → 整库 `deleteDatabase('cike_media')`，阻塞则中止。

---

## 5. 备份包（v5 ZIP）中的媒体与校验

| 项 | 结论 | 证据 |
|---|---|---|
| 打包范围 | `listFiles()` 取 `files` store **全部键值**（`photo_*`、`bg_*`、`thumb_*`、孤立对象、甚至被绕过存进来的非图片 Blob），**不打包** `restoreJournal` | 1950–1990、3108 附近 |
| 文件位置/命名 | 按枚举顺序 `media/000001.bin`、`media/000002.bin` …；固定 6 位补零 | 1961 |
| manifest 条目 | `{ id, file, size, type, checksum, algo }`；`id` 经 `safeId` 校验/兜底（`SAFE_ID_RE`），`type` 取 `blob.type`（截 100），`size` 原字节数，`checksum` 为 SHA-256 十六进制（旧环境回退 FNV-1a 32，`algo` 标记对应算法） | 1962–1966、`mediaChecksum` |
| 完整性标记 | 如果某个媒体读不出/对象无效 → 进入 `failedMedia`，`manifest.complete=false`、`warnings` 追加；仍生成 ZIP 但不完整；校验/恢复阶段默认拒绝，需二次确认部分恢复 | 1960–1995、2080–2135 |
| 大小上限 | 累计原字节 > `120*1024*1024`（120MB）立即 `throw`，**不生成备份文件**；所有媒体先读入 `Uint8Array` 进内存，再由 `zipStore` 拼接 Blob，随后 `saveBlobToDevice` 转 base64 经 `exportDocument` 传输（原生端另有 180M 字符 base64 上限） | 1955–1981、1851–1886、`MainActivity` |
| 恢复写入 | 解析 ZIP（store 模式逐项读取、校验 CRC32）→ 校验每个附件 checksum → `replaceAllFiles(media)` 单事务 `clear`+`put` 写回 IDB；恢复前自动生成保护备份 + 写 `restoreJournal`；任一步失败回滚 | 2028–2145、2211–2410 |
| 恢复后媒体键 | 保留原键名（`photo_*`/`bg_*`/`thumb_*`）和 manifest 中的 `type`，不重新编码 | 2045–2055 |
| 旧版 v4 JSON | `{version:4, state, media:{id: dataURL}, exportedAt}`；媒体以 DataURL 内嵌，无 checksum（`algo:'none'`），无 extras；兼容读取但完整性保证弱 | 2040–2070 |

**实际保护备份目录**：`/data/data/com.cike.app/files/protection_backups/`（`BackupVault.kt`），每次恢复前自动写入一份 v5 ZIP（`buildBackup` 生成 → base64 落盘 → fsync + 原子 rename；SHA-256 实时计算；最多 20 份，超限自动删除最旧；`.tmp` 残留可能占空间）。它含**媒体副本 + 全部 Web 数据**，不是当前唯一最新数据源。

---

## 6. 失效风险与完整性检查清单（媒体专项）

| 编号 | 风险/异常场景 | 触发条件/机制 | 对用户的影响 | 迁移阶段检查与处置 |
|---|---|---|---|---|
| M-01 | 媒体总量 >120MB 无法导出内置备份 | `buildBackup` 硬上限；缩略图也计入 | 用户可能完全无法生成 ZIP，无法走常规迁移 | 导入器/导出器需支持原生只读流式导出；先统计总字节（含 thumb）；超限给出替代方案，绝不输出不完整包伪装完整 |
| M-02 | 大包内存/OOM / base64 桥超限 | 全量媒体读入内存 + ZIP Blob + base64；120MB 媒体 → base64 约 160MB，接近/超过 180M 字符 | 中低端机可能崩溃或导出失败 | 迁移导出器改**流式写文件**（分块 hash/copy），不把全量媒体进 JS 内存；逐文件校验；限流提示可用空间 |
| M-03 | `failedMedia`/不完整备份 | Blob 读取异常/对象无效 | 不完整包可能缺照片 | 迁移校验 `manifest.complete===true` 且 `failedMedia.length===0`；否则阻断或经用户明确“接受缺失清单” |
| M-04 | 记录 `photoId` 失效 | 部分恢复缺附件、IDB 异常、外部误删 | 记录裂图 | 校验引用完整性；缺失清单逐条列出（记录 ID/文本摘要/photoId）；默认阻断，不静默生成无图迁移包 |
| M-05 | `bgId` 失效 | 同上/旧背景清理失败 | 背景丢失 | 校验并回退默认背景；报告 |
| M-06 | 原图缺失、仅剩缩略图 | 写入部分失败、部分恢复只带回 thumb_*、人工清理 | 画质永久降级；无法恢复原图 | 配对检查 `photo_*` ↔ `thumb_photo_*`、`bg_*` ↔ `thumb_bg_*`；原图缺失标记 WARN/阻断，绝不将 thumb 重命名为原图 |
| M-07 | 孤立原图/缩略图 | 选图未保存即关页/崩溃（`_pendingRecordPhotoId` 仅内存）；永久删除 8 秒清理未执行；旧背景清理失败；历史残留 | 占用存储/备份 120MB 配额、隐私残留 | 统计孤立数量与字节；默认不导入业务库，可选导出至 quarantine 清单；记录决策 |
| M-08 | `restoreJournal` 残留 | 恢复过程进程被杀/页面崩溃 | 空间≈2 倍媒体、旧数据隐私残留 | 只读探测并报告大小/是否存在；不迁移；建议用户在 Stage 15 内处理或清空（需用户确认） |
| M-09 | 非图片/超大文件混入 | 输入无 MIME/大小强校验，`accept=image/*` 仅提示；普通用户通常不会遇到 | 缩略图失败、预览失败、备份占用大 | 迁移包对每个媒体做魔数/MIME 校验与可解码性抽检；非图片保留隔离并报告；超大图检查尺寸/OOM |
| M-10 | 损坏或非标准图片 | 文件本身损坏、HEIC/AVIF 等 WebView 不支持解码、透明 PNG/动图/GIF 首帧 | 缩略图缺失/方向/透明通道/动画差异 | 原字节+原 MIME 保留；缩略图缺失时允许 Stage 16 重试；不要在迁移中重编码原图 |
| M-11 | 原文件名/文件夹结构丢失 | 仅存 Blob + 自定义 ID；导出变 `000001.bin` | 用户无法按原文件名找照片 | 上游本就未保存原始文件名；迁移报告中明确告知；Stage 16 可统一命名或展示拍摄日期/来源记录 |
| M-12 | `protection_backups` 占满存储/旧数据泄露 | 每次恢复前生成，最多 20 份，单个可达 ~120MB+ | 空间耗尽；旧敏感照片/对话留在旧备份 | 默认不导入；只读统计目录总大小与前 5 份时间；提示用户在验收后清理 Stage 15 |
| M-13 | 外部另存副本不完整/过期 | 用户只在 Downloads 存过旧 ZIP/照片，不是应用最新数据 | 误用旧备份造成数据倒退 | 迁移器只接受用户明确选择的包，展示 `createdAt/counts` 与当前校验；不扫描外部目录 |
| M-14 | 无系统备份、卸载即清空 | `allowBackup=false`、`dataExtractionRules` exclude root、`fullBackupContent=false` | 卸载/换机未导出即永久丢失全部媒体 | 切换流程必须先导出校验→再验收 Stage 16→最后才卸载 Stage 15；验收前保留旧应用 |
| M-15 | 共享 `photoId` 被拆分或重复 | 导入数据允许共享；Stage 16 按原 ID 映射不当可能重复存两份或断链 | 冗余存储/引用错误 | 媒体主键按旧 ID 唯一映射到新资产 ID；引用计数或关系表；共享资产只存一份 |
| M-16 | 缩略图方向/EXIF 差异 | `createImageBitmap` 通常应用 EXIF 方向再画 canvas；不同 WebView 行为差异 | 缩略图方向与预期不同，原图不受影响 | 缩略图视作派生缓存，可重新生成；原图 EXIF 不剥离；验收时比对方向 |

---

## 7. 分类型迁移可行性总表

| 媒体/文件类别 | 当前存储 | 是否在 v5 备份 | 是否可完整迁移 | 原始质量/完整性说明 | 建议目标（Stage 16） | 风险等级 |
|---|---|---|---|---|---|---|
| 记录照片原图（`photo_*`） | IDB `files` | 是（≤120MB 总媒体） | **是**（完整保留原字节/MIME/EXIF；若总量超限需原生只读流式导出） | 原文件未压缩；无原始文件名；依赖 photoId 引用 | 复制到 `files/media/original/<new_uuid>.<ext>`，`media_assets(role='original', sha256, mime, bytes, width/height...)`，保留旧 ID 映射 | 高（容量/缺失/孤立） |
| 记录照片缩略图（`thumb_photo_*`） | IDB `files` | 是（计入限额） | 可迁移或可重建 | 480px JPEG q0.82 有损；仅预览；缺失可回退原图 | `media_assets(role='thumbnail')` 或按原图重新生成 | 低-中 |
| 主题背景原图（`bg_*`） | IDB `files` | 是（≤120MB） | **是** | 原始字节/MIME/EXIF；`settings.bgId` 单引用 | 同上 `role='background'` 或通用媒体资产 + preferences.bg_media_id | 中（bgId 失效/容量） |
| 背景缩略图（`thumb_bg_*`） | IDB `files` | 是 | 可迁移或可重建 | 同缩略图 | 同上 | 低 |
| `restoreJournal` | IDB `restoreJournal` | 否 | **不迁移**（不是业务附件） | 恢复事务快照，可能含全量旧媒体副本 | 丢弃；只读报告是否存在/大小 | 中（隐私/空间残留） |
| 保护备份 ZIP（私有目录） | `files/protection_backups/*.zip` | 否 | 不导入为业务数据；可按旧 v5 ZIP 只读备份 | 20 份以内的整包历史快照；明文 ZIP | 不进入 Room；可保留原文件直到验收后删除；需要时作为旧版本恢复源解析 | 中 |
| 视频 | 未发现 | — | **否（未发现支持）** | — | 无迁移路径；如真机有需用户另行保存 | 待确认 |
| 音频/录音/语音 | 未发现 | — | **否（未发现支持）** | — | 无迁移路径 | 待确认 |
| PDF | 未发现 | — | **否（未发现支持）** | — | 无迁移路径 | 待确认 |
| Word（.doc/.docx） | 未发现 | — | **否（未发现支持）** | — | 无迁移路径 | 待确认 |
| TXT 附件 | 未发现为附件 | — | **否（无附件功能）** | 文本仅存于 JSON 字段 | 若指记录/笔记文本 → 随 state JSON 迁移 | 待确认 |
| CSV 导出 | 仅 SAF 外部导出 | — | 非应用数据，不迁移 | 用户另存文本 | 无 | 低 |
| 鲸鱼娘 PNG 资源（14 个） | APK `res/drawable-nodpi/` + `assets/web/whale_idle_preview.png` | — | 不需要从用户数据迁移 | App 内置资源，非用户数据，无用户自定义素材证据 | Stage 16 重新打包相同图片资源并复刻表情映射 | 低（资源版权/一致性需复刻） |
| 用户外部另存的单张照片/旧备份 | SAF 用户选择位置 | — | 非应用数据，不由本审计管理 | 可能过期 | 不自动扫描；如用户主动提供旧备份，按 v4/v5 解析并校验时间与完整性 | 中（以旧覆盖新） |
| `restoreJournal` 之外的 WebView cache | WebView 默认缓存 | — | 不迁移 | 非业务数据 | 丢弃 | 低 |

---

## 8. Stage 16 媒体迁移设计建议

1. **迁移包中媒体独立分层**（在标准包 §规范内）：
   - `media/original/<legacy_id>.<ext>`：原字节流式写入，MIME 以 manifest 记录 + 魔数嗅探双校验；保留 `sha256`、`bytes`、`width/height`（若可解码）、`legacy_id`、`source_role`（record_photo/background）。
   - `media/thumbnail/<legacy_id>`：可带旧缩略图；导入后按需从原图重生成（推荐统一由原图生成，旧缩略图仅作比对/降级备份）。
   - 不重建 `restoreJournal`；不导入孤立对象（进入 `orphans.json` 报告）；不把 `thumb_*` 当 independent original。
2. **Stage 16 媒体存储**：
   - 原图/缩略图移出 WebView，存应用私有 `filesDir/media/original/<uuid>.<ext>` 与 `filesDir/media/thumbs/<uuid>.jpg`（不放入可被系统/用户轻易清理的缓存目录）；Room `media_assets` 表存元数据与引用关系（原图键、MIME、字节数、SHA-256、宽高、创建时间、来源 `stage15`、`legacy_id` 唯一）。
   - 采用**流式复制 + 边写边算 SHA-256**，写完 fsync 再入 DB，避免 120MB 内存峰值；导入前要求可用空间 ≥ 包大小 + 目标副本大小 + 20% 余量。
   - 显示统一走缩略图，打开/导出/备份按需读原图；缩略图缺失可从原图重建；坏图保持原字节可导出，不强制解码。
3. **清单与校验**：
   - 迁移 manifest 必须列出每个原图与缩略图的 `legacy_id, role, path, bytes, mime, sha256`；校验器检查：① 所有 `records.photoId`、`settings.bgId` 至少映射到存在且可读的 original（或显式标记缺失清单）；② `thumb_*` 必有对应 original（缺失记 WARN）；③ 无重复 `legacy_id`；④ 所有 original 的 SHA-256 与源一致（若来源为 v5 ZIP，先验证 ZIP 内 manifest checksum 与 CRC32，再落盘二次校验）；⑤ 孤立媒体数量/字节报告，默认排除。
   - 迁移校验报告应展示：原图数、缩略图数、背景数、孤立数、缺失引用数、非图片 MIME 数、总字节、最大单文件字节、不能迁移的新格式数。
4. **质量保障**：原图字节级复制，不转码、不缩放、不剥离 EXIF；缩略图可重建；对非常规格式（HEIC/AVIF/动图/SVG/非图）记录兼容性报告，保留原图并提供“无法预览但原图已保存”的降级展示。
5. **安全**：媒体属高敏感私人内容，迁移包整体按敏感资产处理（不默认上传/不上云/日志不打印文件内容或文件名）；Stage 16 媒体目录不放外部存储；备份默认关闭云备份或由用户显式同意。
6. **容量与回退**：
   - 导入前检查设备空间（至少要能容纳：迁移包 + 解包后媒体副本 + 备份 + 20% 余量），避免写到一半 `ENOSPC`。
   - 导入采用 staging 目录 → 逐文件写完校验 → 事务提交 DB → 原子切换/标记 active；失败保留原 Stage 16 数据不动，清理 staging；`import_journal` 支持进程重启后续处理（回滚或继续校验）。
   - 成功验收后，提示用户保留 Stage 15 原数据/导出文件至少一个观察期，再决定是否清理旧应用与旧保护备份。

---

## 9. 待真机确认清单（只读，不在本轮执行）

> 若设备已 root 或后续获得用户授权的只读导出入口，可只读查看以下内容；当前仅列检查项，不提供任何写入/删除命令。

1. **IndexedDB 实际位置与体量**：`/data/data/com.cike.app/app_webview/Default/IndexedDB/` 下实际目录名；`cike_media` 的 `files` / `restoreJournal` 是否存在及总大小。
2. **`files` 键统计**：`photo_*`、`thumb_photo_*`、`bg_*`、`thumb_bg_*`、其他键的数量；原图与缩略图配对缺口；孤立对象数量与总字节；最大单文件字节；非 `image/*` MIME 列表。
3. **总媒体字节**：是否超过 120MB（决定内置 v5 备份是否可用）。
4. **记录/背景引用有效性**：`records[].photoId` 去重后的引用数与 IDB 原图集合的差集；`settings.bgId` 是否命中；回收站内带图记录数量。
5. **`restoreJournal`**：是否存在、大小、阶段字段；若存在视为隐私/空间残留待用户处理。
6. **`protection_backups`**：目录总大小、文件数、最早/最新时间；是否含 `.tmp` 残留。
7. **外部 SAF 产物**：Downloads/Documents/网盘客户端目录中是否有 `cike-backup-*.zip`、`cike-bills-*.csv`、曾导出的照片副本；以最新、校验通过的一份为准，不自动信任旧文件。
8. **非图片附件确认**：与用户确认是否确实有视频/语音/PDF/Word/TXT 需要迁移；若有，明确告知不属于 Stage 15 附件，需另行导出提供。
9. **鲸鱼娘自定义素材**：确认是否使用过自定义角色图片/动画（源码未发现入口，若实际存在需真机取证）。

---

## 10. 关键源码证据索引

| 主题 | 位置 |
|---|---|
| 媒体库常量、DB 名、ID 正则 | `index.html` 1362–1372 |
| IDB 打开/升级（version 2，建 `files` 与 `restoreJournal`） | 2995–3025 |
| `putFile` / `getFile` / `delFile` / `listFiles` | 3025–3120 |
| `dataURLToBlob` / `makeThumb(480, 0.82)` / `saveMediaWithThumb` / `dropMediaWithThumb` | 3125–3173 |
| `loadPhoto`（thumb 优先，原图回退）/ `hydratePhotos` / `revokePhotoUrls` | 3505–3530 |
| 背景应用 `applyBackground` | 3175–3231 |
| `handleBgFile` / `handleRecordPhoto` / `discardPendingPhoto` | 6955–7000 |
| 记录/回收站/`mediaInUse`/`recordCardHtml` | 5246–5340 |
| 附件延迟清理 `scheduleMediaCleanup` / `undo` 清理 | 2614–2626、7800–7812 |
| 备份构建 `buildBackup`（120MB 上限、`media/*.bin`、manifest、failedMedia） | 1945–2000 |
| `saveBlobToDevice` / `persistProtectionBackup` | 1851–1886、2196–2210 |
| 备份解析/校验（CRC32、checksum、引用检查、不完整报告） | 1597–1630、2028–2145 |
| 恢复写入/回滚/`restoreJournal` | 2211–2410、3050–3075 |
| 清空数据 `deleteMediaDB` / `hardResetAppData` | 2416–2478 |
| 文本导出（账单 CSV）与照片另存 | 6906–6950、7593–7630 |
| 鲸鱼娘内置资源 | `res/drawable-nodpi/whale_*.png`（14 个，约 2.2MB）、`assets/web/whale_idle_preview.png`（203,258 B）、`WhaleCharacterView.kt` |
| 保护备份原生实现 | `BackupVault.kt`（≥20 prune、180M 字符上限、SHA-256、原子 rename） |

---

# 第三部分｜Stage15-数据迁移风险清单

> 原独立文件：`Stage15-数据迁移风险清单.md`（内容原样整合，仅调整标题层级归属）

> 文档用途：将 Stage 15 只读审计发现的全部数据/媒体/原生存储风险，转化为 Stage 16 迁移设计与验收时可直接勾选的风险登记册。
> 审计口径：静态只读源码审计；未真机取证；未修改 Stage 15 任何文件；未编写迁移程序。
> 风险编号：`R-01` 起；等级定义见 §1。每条均给出源码证据、触发条件/影响、迁移期控制措施、验收标准。

---

## 0. 结论速览

**是否存在严重数据丢失风险：是，且不止一处。** 如果不做专项处理，以下场景会造成不可逆丢失或严重不完整：

1. **直接卸载/换机未导出**：`allowBackup=false` + `dataExtractionRules` exclude root → 所有应用私有数据（WebView localStorage/IndexedDB、SQLite、SharedPreferences、Keystore、保护备份）随卸载永久消失（R-01）。
2. **把内置 v5 ZIP 当作完整迁移源**：它不含任何原生 SQLite/SharedPreferences/Keystore 数据 → 手机使用统计（≤90 天）、悬浮窗独立对话/待结算用量、Root 快照、提醒计划、悬浮窗布局全部缺失（R-02/R-03/R-04）。
3. **媒体总量 >120 MB**：内置导出直接抛错不生成备份，用户可能完全无法迁移（R-05）。
4. **API Key**：Keystore 密文不可跨机解密，必须重输；如果误把 `cike_secure` 当可迁移数据或尝试导出明文 Key，会造成安全风险（R-10/R-11）。
5. **所有已发生的历史截断**（AI 历史仅 100 条、使用统计 90 天、目标历史 50 条、悬浮窗消息 30 条）在 Stage 15 已丢失，Stage 16 无法恢复，只能保现存并如实告知（R-15）。
6. **清洗差异/精度/格式**：账本浮点金额、每日回顾文本三段式、日期/时间戳混用、无 schema 版本、无 ID 幂等 → 若直接 JSON 导入而不校验转换，会出现对账差异、回顾丢段、重复导入（R-19～R-25）。
7. **清空数据不彻底**：`hardResetAppData` 遗留使用统计库、Root 快照、悬浮窗 config（含 `context` 个人上下文）、窗口/运行 prefs → 不能把“用户已清空 Stage 15”当作设备上无旧数据（R-08）。

> 结论：**通过“标准迁移包 + 原生补充只读导出 + 校验/转换/Room 事务/回滚”可把 P0 级风险降为可控**；唯一不可迁移项是 **API Key（安全设计使然，应由用户重输）** 与 **Stage 15 已截断/从未落盘的数据**。视频/音频/PDF/Word/TXT 附件未发现支持，不能迁移。

---

## 1. 评级标准

| 等级 | 定义 | 处置要求 |
|---|---|---|
| **P0 致命** | 直接导致大范围不可逆数据丢失、无法迁移、或极高敏感信息泄露/不可回退 | 迁移启动前必须有明确方案与用户确认；验收一票否决 |
| **P1 高** | 可导致部分数据丢失、对账/语义错误、明显隐私风险、导入失败无法回滚 | 必须设计检测 + 修复/回滚 + 报告；进入验收项 |
| **P2 中** | 影响体验/局部数据/边界场景，可控或可逆 | 建议在 Stage 16 首版或后续修复；有明确记录 |
| **P3 低** | 轻微配置/显示差异、可重建派生数据 | 记录即可 |

可检测性：**自动**（程序校验可发现）/ **半自动**（需报告/人工确认）/ **难**（依赖真机或用户确认）。

---

## 2. 风险总览（按等级与类别）

| 等级 | 数量 | 风险编号 |
|---|---:|---|
| P0 | 8 | R-01、R-02、R-05、R-06、R-10、R-11、R-12、R-13 |
| P1 | 24 | R-03、R-04、R-07、R-08、R-09、R-14、R-15、R-16、R-19、R-20、R-21、R-22、R-23、R-24、R-27、R-28、R-30、R-31、R-32、R-33、R-34、R-36、R-40、R-45 |
| P2 | 15 | R-17、R-18、R-25、R-26、R-29、R-35、R-37、R-38、R-39、R-41、R-42、R-43、R-44、R-46、R-47 |
| P3 | 1 | R-48 |
| 合计 | 48 | R-01–R-48 |

| 类别 | 编号 |
|---|---|
| A. 丢失/覆盖/卸载 | R-01–R-09 |
| B. 安全与隐私 | R-10–R-14、R-32–R-35 |
| C. 数据完整性/格式/语义 | R-15–R-30 |
| D. 导入工程/回滚/兼容 | R-31、R-36–R-44 |
| E. 真机未验证/认知边界 | R-45–R-48 |

---

## 3. 详细风险登记册

### A. 数据丢失 / 覆盖 / 不可导出

#### R-01｜卸载或换机未导出即永久丢失全部数据（P0）

- **模块**：全部（1–12）
- **证据**：`AndroidManifest.xml`：`android:allowBackup="false"`、`android:fullBackupContent="false"`、`android:dataExtractionRules="@xml/data_extraction_rules"`；`data_extraction_rules.xml` 仅 `exclude domain="root" path="."`（云备份/设备迁移都排除）。私有沙箱数据包含 WebView LevelDB/IndexedDB、SQLite、SharedPreferences、Keystore、保护备份。
- **触发/影响**：用户在 Stage 16 验收完成前卸载 Stage 15、清除应用数据、或换机 → 所有业务数据、媒体、账本、AI 记忆/对话、使用统计永久不可恢复。
- **迁移控制**：① 切换流程强制“先导出并校验，再装 Stage 16 导入，验收通过后再考虑卸载 Stage 15”；② Stage 16 首页/迁移向导与交付说明醒目提示；③ 保留 Stage 15 旧应用与原导出包至观察期结束（建议 ≥7 天）；④ 不支持依赖系统换机助手/云备份。
- **验收标准**：迁移说明书含不可卸载前置条件；Stage 16 导入成功并完整性验证通过前，不提示/不自动清理 Stage 15；用户确认保留窗口。

#### R-02｜把内置 v5 备份当成全量数据源，原生数据整块缺失（P0）

- **模块**：6 手机使用、10 AI 助手（悬浮窗）、11 系统设置（提醒）、12 鲸鱼娘桌面伙伴（窗口布局/运行）
- **证据**：`extrasSnapshot`（`index.html` 1929–1936）只含 `focus/recordDraft/errorLog/splash/onboarded`；`buildBackup`（1945–2000）只打包 `state` + `extras` + IndexedDB `files`；未触及 `cike_usage.db`、`cike_usage_prefs`、`cike_root_read`、`cike_native_reminders`、`cike_ai_overlay`、`cike_ai_overlay_window`、`cike_ai_overlay_runtime`、`cike_secure`、`protection_backups`、`restoreJournal`。
- **触发/影响**：仅解析 v5 ZIP 导入 Stage 16 → 手机使用历史全部丢失；悬浮窗未拉取消息/待结算成本丢失；提醒不恢复；窗口布局/运行状态丢失（通常可接受，但需明示）。
- **迁移控制**：① 定义两级导出：现有 v5 ZIP（Web 数据+媒体）+ **原生补充只读导出**（优先 `usage_daily`、`usage_prefs`、`ai_overlay.messages/pending_usage`；可选 root/window）；② 若用户不接受新增只读导出入口且无 root，则明确列出将被放弃的原生项并取得书面确认；③ 提醒/悬浮窗 config/窗口布局可从迁移后 `settings` 重建的项目归为“重建”而非“丢失”。
- **验收标准**：迁移前检查清单列出每个原生项“迁移/重建/放弃”三选一及用户确认；导入报告逐项标注结果与数量。

#### R-03｜悬浮窗 AI 对话与待结算 token 用量不在备份（P1）

- **模块**：10 AI 助手、12 桌面伙伴
- **证据**：`AiOverlayStore.kt`：`messages`（≤30 条，含 `error` 角色，content≤12000）、`pending_usage`（≤50 条）；`pullAiOverlayHistory`（`index.html` 4890–4915）会将 assistant→bot 合并到 `state.aiHistory`，`content` 被截 4000、重复键 `(at, role, content)`，然后 `slice(0,100)`；`pullAiOverlayUsage`（4917–4955）补记成本并清空队列；`syncAiOverlayFromNative` 仅在 `cikeOnHostResume` 等时机触发。
- **触发/影响**：悬浮窗中最近未同步的对话（最多 30 条）或刚发起请求的 pending_usage（最多 50 条）在 v5 备份中不存在；若直接导入，Stage 16 丢失这些对话/成本；错误提示消息永久不进入 state。
- **迁移控制**：原生补充导出完整 `messages` + `pending_usage`；导入器先与 `state.aiHistory`/`aiCost` 合并去重（规则见方案 §5）；`pending_usage` 按迁移时 `aiPriceTable/modelPrice + usdToCny` 折算成本；`error` 条隔离到诊断或丢弃并报告；合并后明确告知因 100 条上限被截掉多少条。
- **验收标准**：报告列出 `state.aiHistory` 原数、overlay 新增数、重复跳过数、error 跳过数、最终库内条数及因上限丢弃数；`pending_usage` 每条都有对应成本记录或明确标注 skipped。

#### R-04｜手机使用统计仅存原生 SQLite 且滚动 90 天，失败即全失（P1）

- **模块**：6 手机使用
- **证据**：`UsageStatsRepository.kt`：`cike_usage.db` 表 `usage_daily`（主键 `package_name, day`），采集后删除早于约 90 天行；`hardResetAppData` 不清该库；v5 备份不含。
- **触发/影响**：不导出即永久丢失全部现存使用历史；系统日历滚动仍在继续，拖延迁移期间旧日期继续被删；真机已授权的 Usage Access 不随 Stage 16 迁移，首次需重新授权，之后才能采集新数据。
- **迁移控制**：在 Stage 16 开发前/迁移前尽快只读导出 `usage_daily` 全部行（NDJSON/JSON）与 `cike_usage_prefs`；导入 Room `usage_daily` 保留原 `day` 字符串与原时区语义，不重算；Stage 16 重新申请使用权限并继续增量采集（upsert 幂等）；用户可选“不迁使用统计”。
- **验收标准**：`usage_daily` 源行数 = 目标行数；`SUM(foreground_ms)`、`SUM(CASE WHEN enter_count>=0 THEN enter_count END)`、最早/最晚 day、包名去重数全部一致；权限申请引导验证。

#### R-05｜媒体总量 >120MB 时内置备份直接失败，无法走常规迁移（P0）

- **模块**：7 人生记录、11 系统设置（背景）、4 记账（无媒体但走同导出）
- **证据**：`buildBackup` 1955–1981：`MAX_BACKUP_BYTES = 120*1024*1024`，累计附件字节超限 `throw`，**不生成备份**；`files` 包含原图 + 缩略图 + 孤立文件，全部计入；`listFiles` 全量读入 `Uint8Array[]` 后 ZIP store + base64 桥（1851–1886），原生 `MainActivity` 有 180M 字符 base64 上限。
- **触发/影响**：照片较多的用户无法生成 v5 ZIP → 无法迁移照片/记录；强行在低内存机导出可能 OOM/超时；即使 <120MB，base64 后约 160M 字符也接近 180M 上限，边界失败风险高。
- **迁移控制**：① 提供原生侧**流式只读导出器**（按文件分块读、边读边写 ZIP/目录、SHA-256 流式计算，不把全量媒体进 JS/内存/base64）；② 迁移前统计 IDB 总字节（含 thumb）与孤立占比，>120MB 自动走流式方案；③ 不通过截断媒体/跳过附件来“凑上限”，除非用户明确接受缺失清单；④ 对 v5 ZIP 作为输入时仅作为 Web 数据/媒体源，超限时拒绝并给替代路径。
- **验收标准**：>120MB 的夹具可在不 OOM 的情况下生成完整迁移包并导入；每个原图 SHA-256 与源一致；导入报告显示媒体总数/字节与源完全一致。

#### R-06｜旧版 v4 JSON 备份无校验和、无 extras，误当最新完整源（P0）

- **模块**：全部（旧备份兼容）
- **证据**：`parseBackup` 2040–2070：v4 `{version:4, state, media:{id:dataURL}, exportedAt}`，`manifest.complete=true`、`algo:'none'`、`includes.focus=false/recordDraft=false`；无 SHA-256/CRC 校验（仅 DataURL 可解码）。
- **触发/影响**：用户可能拿旧 v4 文件导入 → 损坏的媒体字节无法发现；专注运行状态、记录草稿、错误日志、旧版新字段缺失；若其早于最新数据会倒退。
- **迁移控制**：迁移入口明确区分 v4/v5 并显示 `createdAt`、counts、是否含 extras；默认拒收 v4 直接迁移（要求先在 Stage 15 恢复并重新导出 v5），若用户坚持则按“低完整性/丢弃草稿等”列明差异并单独签名确认；导入包校验媒体实际可解析/尺寸与 MIME。
- **验收标准**：导入器拒绝无时间戳/超期 v4 或展示明确降级报告；用户确认记录留存于迁移报告；v5/v4 夹具测试通过。

#### R-07｜导入中断/部分恢复导致“缺附件但看起来成功”（P1）

- **模块**：7 人生记录、11 系统设置、媒体
- **证据**：`validateBackup` 仅把缺失附件列为 `incompleteReasons`，用户可「二次确认部分恢复」（`force-partial-restore` 7607–7615）；`loadPhoto` 失败仅隐藏图；恢复中断 `restoreJournal` 可回滚；无修复入口。
- **触发/影响**：缺图记录被带入 Stage 16 后永久缺图；用户误以为备份完整；孤立临时媒体与部分缩略图残留。
- **迁移控制**：导入器默认 **拒绝不完整包**；只有用户明确选择“接受缺失清单”才继续，并生成 `missing_media.json` 与受影响记录列表；缺原图仅剩缩略图标记 `degraded` 而不是静默成功；恢复过程用 staging + journal 支持崩溃恢复。
- **验收标准**：不完整 v5 测试夹具默认被拒；确认接受后报告中缺失清单与源 `failedMedia/missingIds` 一一对应；所有引用均可追踪到 `ok | missing | degraded` 三态之一。

#### R-08｜“清空所有数据”不清原生层，造成假清空与旧数据残留（P1）

- **模块**：6 手机使用、10 AI 助手、11 设置、12 桌面伙伴
- **证据**：`hardResetAppData` 2416–2478 只清 `cike*` localStorage、IDB、Key、保护备份、提醒调度和 overlay messages/pending_usage/recentHistory；**不清理** `cike_usage.db`、`cike_usage_prefs`、`cike_root_read`、`cike_ai_overlay.config`（含 `context`≤120000 字符、baseUrl/model/proxy/pet）、`cike_ai_overlay_window`、`cike_ai_overlay_runtime`。清空确认文案（7598–7612）未提及这些残留。
- **触发/影响**：用户先点“清空”再迁移 → 导入器若读取原生补充数据，会把用户以为已删的旧使用统计/上下文/布局带进 Stage 16（隐私与体验问题）；设备转卖/交付时仍残留个人数据。
- **迁移控制**：迁移向导先只读盘点残留并展示（如有多少 usage 行、context 长度、Root snapshot）；询问“迁移/忽略”；若用户已执行清空并要求隐私清理 → 默认忽略所有原生残留；提供旧 Stage 15 端清理指引（由用户自行操作，不在本审计执行）；Stage 16 不复刻此缺陷，清空覆盖 Room + 媒体 + DataStore/Keystore + staging/journal。
- **验收标准**：迁移包不会携带未确认的原生残留；Stage 16 自身的“清空数据”测试验证所有表/文件/prefs/Keystore/提醒均清空；导出报告列出忽略的残留项。

#### R-09｜媒体孤立对象/恢复日志/保护备份占用空间与备份配额（P1）

- **模块**：7 人生记录、11 设置（背景）、所有备份
- **证据**：`handleRecordPhoto` 先写 IDB 后仅内存持有 `_pendingRecordPhotoId`（未落盘），关页/崩溃成孤立；永久删除 8 秒 `setTimeout` 清理，提前关页成孤立；`restoreJournal` 残留复制全媒体；`protection_backups` ≤20 个整包 ZIP；`buildBackup` 包含 `files` 中孤立对象与缩略图并计入 120MB。
- **触发/影响**：孤儿媒体可能把总量推过 120MB 导致备份失败；`restoreJournal` 令占用翻倍；旧保护备份占用数 GB 空间；包含已删记录照片导致隐私残留。
- **迁移控制**：迁移前只读扫描 `files` 做引用图，分类 `referenced_original / referenced_thumb / orphan / thumb_without_original`；默认只迁移被引用对象，孤立对象写入报告可选导出到 quarantine；不迁移 `restoreJournal`；保护备份不导入业务库，仅保留原目录至验收结束并告知用户如何清理；迁移后 Stage 16 可提供“孤儿媒体清理”工具（默认不自动删）。
- **验收标准**：报告给出孤立数/字节与决策；目标媒体表中 `legacy_id` 唯一且每条都有归属引用；不导入 `restoreJournal`；清理旧保护备份动作由用户显式触发。

---

### B. 安全与隐私

#### R-10｜API Key 被误当作可迁移数据，或尝试导出明文/密文（P0）

- **模块**：10 AI 助手、11 设置
- **证据**：`SecureSecretStore.kt`：Keystore alias `cike.ai.key.v1`、`AES/GCM/NoPadding`、prefs `cike_secure` 存 `iv/ciphertext/version`；密钥不可导出；`buildBackup` 删除 `safe.settings.aiKey`（1946–1948）；`restoreBackup` 保留本机 `localAi` 配置不覆盖；`callRemoteAI` 经 `CikeHost.getAiKey()` 取。
- **触发/影响**：把 `cike_secure` 抄到新设备无法解密，AI 报“未设置 Key/解密失败”；若为迁移而要求用户导出/明文存储 Key，则造成 Keystore 保护被绕过、凭据泄露风险；网络日志/错误日志若打印 Key 也会泄露。
- **迁移控制**：迁移包规范显式 `apiKeyIncluded:false`，导入器遇到 `cike_secure`/`aiKey` 一律忽略并在报告提示；Stage 16 首次启动 AI 引导用户重输 Key，用 Stage 16 自己的 Keystore 别名加密（建议新 alias，如 `cike.stage16.ai.key`）；日志/异常/迁移报告全链路脱敏（不打印 Key、不打印完整请求头）。
- **验收标准**：迁移包扫描确认不含 `aiKey` 字段明文/`cike_secure` 内容/24+ 位疑似 Key 串；导入后 `hasAiKey=false`，用户重输后 AI 请求正常；文档明确告知“Key 需重输”。

#### R-11｜旧版明文 `aiKey` 残留被导出或留在明文存储（P0）

- **模块**：10 AI 助手、11 设置
- **证据**：`migrateLegacyAiKey`（4766–4780，启动 8285 调用）将 `state.settings.aiKey` 写入 Keystore，成功才清空并 `saveState`；若原生桥不可用/`setAiKey` 失败，旧 Key 留在 `cike_web_v3.settings.aiKey`（localStorage 明文）；Web/无桥环境 `callRemoteAI` 直接使用 `state.settings.aiKey`。
- **触发/影响**：历史遗留或异常情况下 localStorage/旧备份中可能含明文 Key；迁移若直接复制 `cike_web_v3` 原文/错误日志/导出调试信息会泄露 Key；用户设备上其他能读应用私有目录的 root/备份工具亦可看到。
- **迁移控制**：导出器读取 `state` 后立即从内存副本删除 `aiKey`（不只依赖 `buildBackup`）；扫描 v1/v2 旧键与 `extras.errorLog` 是否含疑似 Key/`sk-` 前缀并脱敏/阻断；禁止把原始 `cike_web_v1/v2` 原样入包；若用户设备存在明文 Key，报告提示用户改密/吊销旧 Key（由用户决定，不代为操作）。
- **验收标准**：对含 `aiKey` 的测试 state 和旧键做导出，迁移包/日志/报告均不含该值；导入器不把旧 `aiKey` 写入任何表；安全测试通过。

#### R-12｜敏感个人数据进入迁移包明文流通/上云（P0）

- **模块**：全部（尤其 4 记账、7 记录、10 AI、6 使用统计）
- **证据**：state 含账本、人生记录文本、AI 记忆/历史、生日、背景/照片；`cike_ai_overlay.config.context`（≤120000 字符）与 `messages`/`recentHistory` 明文；`cike_error_log` 可能含文本片段；`cike_usage.db` 含应用包名使用画像；导出的 v5 ZIP 无密码；SAF 可能保存到云盘；`allowBackup=false` 已是安全设计。
- **触发/影响**：迁移包在下载目录/网盘/聊天工具中被他人或云服务读取；旧导出 ZIP 长期留存在外部；Stage 16 若重新打开系统云备份会扩大泄露面。
- **迁移控制**：① 迁移包整体标 `containsSensitive:true`，默认只允许导入到 Stage 16 应用私有 staging，不默认上传云端；② 提供可选加密迁移包（建议口令加密，如 AES-GCM + KDF，分块流式；若实现成本高，首版至少支持“仅本地私有目录交接 + 明确明文警告”，但导出到 SAF 时强提示）；③ `context`、`errorLog`、`recentHistory` 默认不入包；④ 导入成功后提醒并协助用户删除外部临时迁移包（用户确认后）；⑤ Stage 16 保持 `allowBackup=false`/数据提取规则排除敏感数据或采用用户显式加密备份；⑥ 日志脱敏。
- **验收标准**：威胁建模/隐私清单通过；迁移包清单标注敏感数据类型；可选加密包测试通过（错误口令/篡改检测）；导入完成页提供“删除迁移包”指引；Stage 16 Manifest 备份策略检查通过。

#### R-13｜Root 快照与使用统计等高敏数据被默认迁移并长期留存（P0）

- **模块**：6 手机使用、11 设置
- **证据**：`cike_root_read.snapshot`（进程 PID/名称、前台服务包名/组件）；`usage_daily`（每应用每天前台时长/次数/最后使用）；两者不在 v5 备份也不被清空；Stage 16 数据留存无自动过期。
- **触发/影响**：迁移后高敏使用画像与系统进程信息长期留在新应用中，用户并不知情或已不想要；扩散面增大。
- **迁移控制**：默认 **不迁移 Root snapshot**（动态诊断快照、可重采）；手机使用统计迁移设为显式勾选项（默认关或显著告知数据范围），导入后仅本地存储、无云备份；提供分类清理入口（清使用统计/清诊断快照）。
- **验收标准**：默认迁移不含 Root snapshot；使用统计只有在用户勾选后导入；Stage 16 隐私设置可见并可按类清除。

#### R-14｜迁移包/迁移器路径穿越、ZIP 炸弹、伪造类型、大小滥用（P1）

- **模块**：全部（安全）
- **证据**：Stage 15 的 `parseBackup`/`unzipStore` 对 ZIP 条目名和大小有既有校验（1600–1630、2028–2045），但 Stage 16 若自行解析 ZIP/迁移包，需同等或更强防护；媒体原文件名被丢弃有利于防路径问题。
- **触发/影响**：恶意/损坏包造成文件写到应用目录外、内存/磁盘耗尽、解析异常崩溃；伪造 JSON 巨型数组导致 OOM。
- **迁移控制**：条目名白名单（`manifest.json|state.json|extras.json|data/*|media/*|raw/*`）、拒绝绝对路径/`..`/反斜杠/符号链接；限制条目数、单文件与总解压大小、压缩比；流式解析；JSON 解析深度/大小限制；所有字段按清洗规则校验；包内 hash 清单签名式校验（SHA-256 每文件 + manifest.counts 与实际一致）。
- **验收标准**：路径穿越、zip bomb、超大 JSON、重复条目、CRC 错误、空文件夹具全部被拒且不写盘到预期目录外；错误信息不泄露本机路径。

---

### C. 数据完整性 / 格式 / 语义

#### R-15｜Stage 15 已截断的历史无法恢复，迁移承诺需降级为“保现存”（P1）

- **模块**：10 AI、6 使用统计、2 目标历史、10 悬浮窗
- **证据**：`aiPush` `slice(0,100)`（5855–5865）；`pushHistory` `slice(0,50)`（3457–3462）；`cike_ai_overlay.messages` ≤30、`pending_usage` ≤50（`AiOverlayStore.kt`）；`usage_daily` 约 90 天；`aiMessages` 仅内存（重启最多从 `aiHistory` 前 30 恢复）。
- **触发/影响**：用户期望“完整备份所有对话/使用历史”，但 Stage 15 磁盘上本来就没有更早数据；迁移器只能搬现存记录，不能虚构。
- **迁移控制**：迁移前报告明确“源数据现存 N 条（AI 历史最多 100、使用最多约 90 天）”；不承诺恢复更早内容；Stage 16 若要避免再截断，应设计分页/归档存储上限；旧 Stage 15 导出/保护备份中若含更早快照，可单独列出仅供用户参考，不自动合并覆盖。
- **验收标准**：迁移说明与导入报告均标注上限与现存数；测试夹具验证目标条数等于源现存条数（经合并规则后）。

#### R-16｜AI 历史三方副本合并：重复、截断、字段不一致（P1）

- **模块**：10 AI
- **证据**：`state.aiHistory`（role `user|bot`）；`cike_ai_overlay.messages`（role `user|assistant|error`，≤30，content≤12000）；`cike_ai_overlay.config.recentHistory`（≤30，content≤2000，派生）；`pullAiOverlayHistory` 把 overlay 内容截 4000 后合并、去重 `(at, role, content)`、按 `at` 降序 `slice(0,100)`；error 忽略；`recentHistory` 不在备份。
- **触发/影响**：若导入器简单拼接 → 重复消息、error 进对话、角色错乱、旧消息被新上限截掉；`recentHistory` 若当第三份源会带 2000 字截断噪声。
- **迁移控制**：只以 `state.aiHistory` + `cike_ai_overlay.messages` 为源；`recentHistory` 丢弃；先标准化角色（assistant→bot、error 隔离）；按 `(at, role, content)` 去重，同 at 不同 content 保留并标冲突；按时间升序入库，展示时降序；不应用 Stage 15 的 100 条截断到 Stage 16（或按 Stage 16 新上限并报告丢弃数）；报告列出各来源数、重复数、error 数、保留数。
- **验收标准**：合并夹具（含重复、error、同 at 冲突、长文本）结果显示无重复、无 error 混入、丢失条数可解释。

#### R-17｜每日回顾以带前缀纯文本编码，迁移易丢段/错位（P2）

- **模块**：9 每日回顾、7 记录
- **证据**：`renderReviewOverlay`/`extractReview` 5395–5420：按 `今天值得记住：`、`感受：`、`变化：` 逐行取最新匹配；`todayReview` 用 `kind==='daily_review' && fmtDate(eventAt)===today && !deletedAt`；同日可有多条已删；无独立字段。
- **触发/影响**：用户输入多行文本/包含这些前缀/旧数据格式不完整 → 迁移按行解析丢段或串段；若直接沿用 `kind=daily_review` 无 `review_json`，Stage 16 UI 继续脆弱；同日多条未删（极端导入）导致选择歧义。
- **迁移控制**：保留 `raw_text` 原文（不可丢）；按首个前缀行解析 `thing/feel/change`，解析失败字段置 null 并报告；`eventAt` 本地日转为 `review_date` 字段；同日多条未删记录按 `createdAt` 保留最新或全部保留并标异常；Stage 16 改为结构化字段 + 原文只读备份。
- **验收标准**：所有源 daily_review 记录 `raw_text` 一致；解析成功/失败计数报告；多行测试不丢原文。

#### R-18｜`records.deletedAt` 软删除语义在迁移中丢失或误过滤（P2）

- **模块**：7 人生记录、9 每日回顾
- **证据**：`deletedAt` 非 0 为回收站；列表/统计/每日回顾过滤 `!deletedAt`；备份包含全部 records；`mediaInUse` 检查全部 records（含回收站）；永久删除才是硬删。
- **触发/影响**：若迁移只导出/导入 `!deletedAt` → 回收站记录永久丢失；若把 deletedAt 当普通字段丢失 → 已删记录复活出现在列表/统计里；或者删除时间格式错乱导致恢复不了。
- **迁移控制**：全量保留 `deleted_at`（可空/0 统一为 null）；Stage 16 记录表保留回收站查询与恢复/永久删除语义；统计查询显式过滤；报告给出 active/trash 数量；媒体引用检查包含 trash 记录。
- **验收标准**：源 `records` 总数 = active + trash；trash 记录文本/照片引用/删除时间均保留；统计口径与 Stage 15 一致。

#### R-19｜账本金额浮点存储（元）与到分舍入差异（P1）

- **模块**：4 记账、5 统计
- **证据**：金额写入前 `yuan(cents(...))`（`save-ledger` 7288–7291 等）；`cents()` 为 JS 四舍五入到分，结果以 `Number` 存 JSON；无 currency 字段；部分字段（旧导入）可能保留更多小数或 NaN 被 safeNum 清洗为 0。
- **触发/影响**：直接转 Double/Float 到 Stage 16 或错误使用 `(amount*100).toInt()` 截断 → 0.1+0.2、19.99*100=1998.9999 等造成 1 分误差；汇总/对账不一致；把 `amount` 当分或元单位搞混导致 100 倍错误。
- **迁移控制**：解析 JSON 时保留数字原始十进制字符串（或 BigDecimal(double) 精确短表示），按元→分 `setScale(2, HALF_UP)` 转 Long；对每个交易打印/记录转换前后 `(old_amount_str -> cents)` 差异（如有）；对历史异常（负数/NaN/缺）单独报错不入库；Stage 16 数据库全部用 `Long` 分 + `currency='CNY'`。
- **验收标准**：每个交易 `old_amount * 100` 四舍五入结果 == `new.amount_cents`；收支/转账总额、各账户余额、预算金额逐项与源 JS 计算结果一致（容差 0 分）；异常金额清单为空或经用户确认。

#### R-20｜时间字段混用（epoch ms / 本地日期 / 本地时间 / 月份）与时区漂移（P1）

- **模块**：1/2/3/4/7/8/9/10/11
- **证据**：见总报告 §3.3；日期字符串由 `todayStr()`/`fmtDate` 按设备本地时区生成，无时区标记；`eventAt` 等为绝对毫秒；`goal.checkins[].date`、`actions.date`、`transactions.date`、`lifeNodes.date`、`usage_daily.day`、`lastReviewPromptDate` 为字符串。
- **触发/影响**：换设备/改时区后把日期字符串当 UTC 解析或重新按新时区计算 → 记录/交易/打卡日期偏移一天；`eventAt` 转 LocalDate 用系统时区 → 原“当天”归属变化；`focus `endsAt` 绝对时间跨机继续执行产生超长/负数剩余。
- **迁移控制**：日期字符串一律用“无时区 LocalDate”原样保留，不换算；毫秒时间戳保留 Instant，并在迁移报告中记录导出时区（由设备读取）；如需生成 `local_day` 派生字段，用导出设备时区或原日期字符串来源字段对应（记录 eventAt 无原始日期字符串，只能依赖导出时区，**要求导出时记录设备时区**）；时间 `HH:mm` 原样；进行中专注不自动续跑，转 paused/放弃。
- **验收标准**：迁移验收在源时区与新时区分别检查抽样日期与展示一致；交易/打卡/节点日期无 ±1 天漂移；专注进行中状态按明确规则处理。

#### R-21｜目标/任务/账本引用悬空与冗余双写（P1）

- **模块**：2 清单与任务、4 记账、1 首页、5 统计
- **证据**：`actions.goalId/stageId` 弱引用；`stages[].linkedActions` 是反向冗余数组，删除动作不清理；`del-stage`/`goal-delete` 单向清空；账本 `transactions.categoryId/accountId/toAccountId`、`budgets.categoryId`、`recurring.categoryId/accountId` 均为字符串弱引用；删除分类置空交易分类、删预算；账户归档而非删除；导入清洗对部分引用可能保留。
- **触发/影响**：导入后外键约束加入时插入失败，或悬空引用导致目标进度错/周期记账不能执行/交易显示未知账户；`linkedActions` 与 actions 不一致造成迁移后进度不同。
- **迁移控制**：导入前构建引用图并校验；对每类悬空引用按明确策略处理并报告：`goalId/stageId` 不存在 → 置 null（记录原因）；`linkedActions` 仅保留存在动作并去重；`categoryId/accountId` 不存在 → 建“未知账户/未分类”占位或阻断（用户选择）；`toAccountId` 与 type 校验（非 transfer 置 null 并报告）；保留原始 raw JSON 以便追溯。
- **验收标准**：`PRAGMA foreign_key_check` 为空；悬空引用修复清单与源比对完整；目标自动进度/周期模板可用性抽检与旧版语义一致。

#### R-22｜重复 ID、无 schema 版本、重复导入非幂等（P1）

- **模块**：全部
- **证据**：state 无 schemaVersion；ID 为 `uid()` 时间+随机；`idAllocator` 仅导入清洗用并按实体类型分命名空间；`aiCost`/`aiHistory`/`checkins` 无 id 或可重复；备份有 `manifest.version=5` 但数据无版本；旧 localStorage `cike_web_v1/v2` 与 v3 并存。
- **触发/影响**：用户重复导入同一包 → 数据翻倍；跨实体 ID 撞车被错误合并；未来 Stage 16 数据升级无法识别旧格式；旧 v1/v2 被误合并进新库造成回退/重复。
- **迁移控制**：Stage 16 为每个可迁移实体保留 `legacy_source='stage15'` + `legacy_id`（或内容哈希用于无 id 对象）并建唯一索引；导入采用 `id_map` 表；无 id 对象稳定指纹去重（见方案 §5）；每次导入生成 `import_batch` 记录（包哈希、时间、结果），同一包哈希+模式重复导入默认跳过或要求显式“重新导入”；迁移包 `schemaVersion` 独立管理并拒绝未知高版本；旧 `cike_web_v1/v2` 不读取合并、仅列入残留报告。
- **验收标准**：同一迁移包连续导入两次，第二次新增 0 条（或按策略报告跳过数）；跨实体同 ID 夹具无错误合并；schema 版本检查生效。

#### R-23｜`checkins` 重复、`budgets` 唯一冲突、`linkedActions` 重复等集合级脏数据（P1）

- **模块**：2 清单与任务、4 记账
- **证据**：`importLimitViolations` 会拒绝重复预算（1699–1706）；`checkins` 清洗不查重；`linkedActions` 未去重；分类可同名；`del-category-inline` 运行时对同名做复用。
- **触发/影响**：Stage 16 若建唯一索引（goalId+date）插入失败；统计重复；预算合并歧义。
- **迁移控制**：导入前逐类做去重/冲突检测：`checkins` 同日保留最早或唯一并报告；`linkedActions` 去重+存在性过滤；`budgets` 按 categoryId 保留首条或合并（若源本身重复校验已拒，正常不会）；分类同名保留但允许（不同 ID）并提示；所有修正写入 `migration_issues`。
- **验收标准**：唯一索引全部建立成功且无未解释跳过；issues 清单可查。

#### R-24｜设置字段缺省/枚举回落/清洗截断导致行为变化（P1）

- **模块**：11 设置、10 AI、12 桌面伙伴、1 首页、3 专注
- **证据**：`sanitizeImportedState` 对枚举非法值静默回落默认（theme/motionLevel/ambientType/timeGranularity/splashFrequency/pet.animMode 等）；`aiRemoteNoticeAccepted`、`aiPriceTable` 仅清洗有而默认无；`aiReadScopes` 默认语义注释与 `aiScopeOn` 实现矛盾；未知字段被丢弃；`aiKey` 清空；`favoriteQuotes` 截 200；`scopes` 截 60 项。
- **触发/影响**：迁移后主题/动效/提醒/AI 权限与用户预期不符；AI 远程告知被重置或误为已接受；权限由“读取默认关”变“默认开”导致隐私问题；自定义模型单价丢失影响成本估算。
- **迁移控制**：迁移校验对比 Stage 15 原始 JSON 与清洗后 JSON，输出逐字段差异报告（缺失/被默认/被 clamp/被丢弃/被截断）；枚举未知值不静默降级而是 `HOLD` 并让用户确认；`aiRemoteNoticeAccepted` 建议重置为 false 让用户在新应用重新知情（并默认不自动发送数据）；AI scopes 显式迁移为 Stage 16 权限表并沿用“读取默认全关、写入按旧语义明确化”；`aiPriceTable` 原样保留；未知字段进 `legacy_extra_json` 备查。
- **验收标准**：设置差异报告为空，或每处差异均经用户确认；AI 权限默认值符合隐私默认关；`aiPriceTable` 等无 UI 字段往返一致。

#### R-25｜记录/标题/文本清洗截断与非法字段回落造成静默丢失（P2）

- **模块**：2/7/8/9 等
- **证据**：`safeText` `MAX_TEXT=20000`、title 500、note 4000、tags≤50、草稿纯文本；无警告时清洗层直接截断；`isDateStr` 会校验真实日期，旧非法日期被回落（如 actions.date 回落今天，lifeNodes.date 可能回落空/今天，需按字段）；无效 ID 会重新分配。
- **触发/影响**：用户旧数据中长文本被截断、非法日期被改成今天/丢失、非法 ID 被重分配导致外部引用断。
- **迁移控制**：迁移转换不先走“截断式 sanitize”；先对比原值与转换值并生成截断/回落清单（字段、记录 legacy_id、原长度、新长度、原值摘要），用户确认后才写库（或保留原文到 `raw` 扩展列）；ID 重新分配通过 `id_map` 保持全部引用更新。
- **验收标准**：截断/回落清单为 0 或用户逐项接受；无引用的 ID 重分配不破坏关联。

#### R-26｜记录照片/背景引用与 `thumb_` 前缀误解析（P2）

- **模块**：7 记录、11 设置
- **证据**：`files` 同一 store 混放 `photo_*`、`bg_*`、`thumb_*`；`mediaRefsOf` 只取 records.photoId 与 settings.bgId；备份把缩略图计为独立 `media` 条目。
- **触发/影响**：迁移按“每个 media 条目=一张照片”计数会翻倍；把 `thumb_photo_x` 误建为记录照片；原图键推导错误；共享 photoId 被复制多份。
- **迁移控制**：解析 `files` 键规则，先按 `thumb_` 前缀拆为 `original_id = key.slice(6)` 与 thumbnail；`legacy_id` 唯一映射共享原图；报告分列原图/缩略图；缺失原图仅 thumb 标记 degraded；未知前缀键进 `orphan/unknown` 报告。
- **验收标准**：记录照片数 == 唯一被引用 `photo_*` 数；缩略图不进入原图集合；背景单例校验；孤立报告完整。

#### R-27｜账本/首页/统计口径随迁移变化（P1）

- **模块**：4 记账、5 统计、1 首页
- **证据**：Stage 15 统计实时计算，依赖本地日/月、`deletedAt`、账户归档、转账不计入收入支出等规则；Stage 16 若重写统计逻辑，数值可能不同。
- **触发/影响**：用户发现总额/预算/人生进度与旧版不一致，误以为数据丢失。
- **迁移控制**：迁移验收以“迁移前后同一口径对照表”为准：交易总数/收支合计/各账户余额/预算数/周期数/记录数/专注总时长与次数/目标打卡数/节点数/AI 记忆与历史数/使用总时长；对已知口径变化（如转账、归档）单独说明；不修改源显示逻辑前先做 golden 对照。
- **验收标准**：对照表所有指标一致（允许的 0 分/0 条差异）；不一致项均有文档化原因及用户接受。

#### R-28｜`focusSessions` 语义与进行中专注跨机处理不当（P1）

- **模块**：3 专注
- **证据**：`finishFocus` 4192–4208：`sec = durationSec - remainingSec` 实际用时，`used >= 60` 才落 `focusSessions`，`at = Date.now()` 结束时间，`feeling` 可空；`cike_focus_state` 存 `running/paused/remainingSec/endsAt`；恢复备份时询问是否继续计时并重算 `endsAt = now + remaining`。
- **触发/影响**：迁移时若直接带入旧 `endsAt`，在新设备时间基准/等待期间会话可能瞬间结束或剩余时间为负；未满 60 秒的历史本来不在 focusSessions（只有运行时状态），用户可能以为丢了一条；`sec` 与 `at` 推算开始时间在长暂停下不准确。
- **迁移控制**：历史 sessions 完整迁移 `at/mode/sec/distractions/feeling`；导入时对 `sec<60` 的旧异常记录标记异常；进行中状态**不自动运行**：询问用户“丢弃/转为一条暂停草稿/按原 remainingSec 重新开始（重置 endsAt=now+remaining）”，默认丢弃并在报告写明；`cike_native_reminders.focus_at` 不迁移。
- **验收标准**：历史条数与总秒数一致；进行中状态处理符合用户选择且无后台误触发；`endsAt` 无旧值直接进 DB 活跃计时。

#### R-29｜每日回顾/提醒时间与 `lastReviewPromptDate` 导致漏提醒或重复提醒（P2）

- **模块**：9 每日回顾、11 提醒
- **证据**：`checkDailyReview`（6645–6675）比较 `lastReviewPromptDate === today` 与 `now >= dailyReviewTime`；原生 `review_enabled/review_time` 与 `plan_json` 为镜像；Stage 15 与 Stage 16 双应用可能同时存在。
- **触发/影响**：迁移当天 `lastReviewPromptDate` 若为今天，则 Stage 16 不再提醒（可接受但需知道）；旧 Stage 15 未停用会双通知；提醒时间若被当 UTC 解析会偏移。
- **迁移控制**：`lastReviewPromptDate` 作为历史字段保留但 Stage 16 可重置为空让当天重新提醒（用户选择）；提醒时间按本地 `HH:mm` 重建；导入验收后提醒用户关闭/卸载旧 Stage 15 通知；新系统通知权限需重新申请（POST_NOTIFICATIONS）。
- **验收标准**：Stage 16 重建后的提醒触发时间与旧设置一致（本地时间）；无双应用同时提醒测试；权限拒绝时降级明确。

#### R-30｜AI 权限 scopes 语义歧义与动作历史无来源（P1）

- **模块**：10 AI
- **证据**：`DEFAULT_STATE` 注释“`aiReadScopes: {}` 空=全开”与 `aiScopeOn` 实现（读取 `!!(map && map[id]===true)` 空=全关）矛盾；`aiHistoryAllowed` 需 `aiAllowHistory && 任一 read scope on`；`aiApplyActions` 写入的数据不带“AI 生成”标记（除 cost.source）。
- **触发/影响**：迁移时若按注释把空 map 解释成全开 → 严重隐私越权（AI 读取全部账本/记录并可能经远程发送）；若错误关闭 → AI 功能不可用；AI 写入记录无法区分来源。
- **迁移控制**：以代码 `aiScopeOn` 实际语义为准并逐项转成 Stage 16 明文权限表；空对象 = 全部读取关闭、全部写入开启（写入在 Stage 16 建议默认关闭或保留确认）；`aiRequireConfirm` 保持 true 优先；报告列出实际生效的读写权限项；不迁移 `context`；考虑为 AI 新建记录打 `created_by='ai'` 标记（仅新数据）。
- **验收标准**：权限迁移对照表审阅通过；默认迁移后未开启读取的 scope 不被 AI 读取；远程请求在 `aiAllowHistory=false` 时不带历史。

---

### D. 导入工程 / 回滚 / 兼容

#### R-31｜导入无事务/无回滚/进程被杀造成半导入状态（P1）

- **模块**：全部（Stage 16 导入器）
- **证据**：Stage 15 采用保护备份 + `restoreJournal` + localStorage/IDB 回滚（2211–2410），可借鉴；Stage 16 将涉及 Room DB + 文件系统 + 媒体文件多资源，若逐条插入且中途失败/被杀，会部分写入且无法恢复。
- **触发/影响**：用户数据处于半新半旧状态、媒体文件与 DB 不一致、再次导入重复/冲突。
- **迁移控制**：两阶段导入：① 所有文件写 stage 目录并校验；② Room 单事务（或新 DB 文件构建后原子替换）+ `import_journal` 状态机（preparing/applying/committed/rolled_back）；启动时检测 journal 自动回滚或完成清理；导入前对现有 Stage 16 数据做备份（`VACUUM INTO`/文件复制 + 媒体清单哈希）；失败恢复备份与原文件。
- **验收标准**：在导入各阶段注入杀进程/断电/磁盘满故障，重启后要么完整成功，要么原样回滚，无半状态；journal 清理正常。

#### R-32｜Stage 16 备份/日志/分析把敏感数据带出（P1）

- **模块**：全部（安全）
- **证据**：Stage 15 无云备份；`cike_error_log` 和外部导出为明文；AI 请求经 HTTP 发往用户配置的 baseUrl/proxy（Key 在 Authorization 头）；Stage 16 若默认开启 Android Auto Backup 或 Crashlytics 日志，可能外泄账本/记录/AI。
- **触发/影响**：个人财务、日记、AI 对话、照片、使用统计被上传/备份到云端或第三方；迁移包放在公共目录被其他 App 读取。
- **迁移控制**：Stage 16 Manifest 明确 `allowBackup=false`（或自定义 data extraction 仅允许恢复导出，不允许云备份）；日志/崩溃上报必须脱敏且默认本地；迁移导入路径不打印正文；迁移包/媒体仅存应用私有目录；网络请求仅在调用时发送授权范围内数据，不把整库上传。
- **验收标准**：隐私/安全测试确认无敏感内容进入 logcat/崩溃信息/云备份；外部存储无 Stage 16 私有文件；Stage 16 设置页可导出/清空数据。

#### R-33｜迁移包格式/版本演进缺少兼容规范（P1）

- **模块**：全部
- **证据**：Stage 15 备份仅有 `manifest.version=5` 与 v4 兼容；state 无版本号；未来 Stage 16 格式迭代若无规范，旧包无法解析或静默忽略字段。
- **触发/影响**：未来无法重放/修复迁移；旧包在新版应用打不开；解析器被未知字段破坏。
- **迁移控制**：标准包 `format:'cike-migration'`、`schemaVersion` 整数（首版 1）、`minImporterVersion`；未知字段保留到 `raw/` 与 `legacy_extra`；明确只支持 `N..N` 版本并在不支持时给出升级指引；raw `cike-backup v5 ZIP` 原样保存在包内以便映射 bug 时重跑解析。
- **验收标准**：未来版本/旧版本兼容测试样例通过；未知字段不丢失（保存或报告）。

#### R-34｜媒体与 DB 提交顺序/路径提交非原子，产生断链（P1）

- **模块**：7 记录、11 背景、媒体
- **证据**：Stage 15 媒体在 IDB，记录在 localStorage，两者原本就跨存储无法同一事务（故用 journal 回滚）；Stage 16 把媒体放文件系统，Room 存路径，若先写 DB 后写文件或反序，崩溃时出现文件缺/DB 缺。
- **触发/影响**：记录指向不存在文件、孤立残留文件；背景图指向空。
- **迁移控制**：先写 staging 文件并 fsync/校验哈希 → 再 DB 事务插入指向最终相对路径（或提交后原子 rename 目录 + DB 标记 active）→ 提交成功再切 active；DB 路径存相对路径（迁移/备份后可恢复）；启动时提供媒体一致性检查与修复建议（不自动删原图）。
- **验收标准**：故障注入后 DB 与文件系统一致；无 dangling 路径；重跑校验通过。

#### R-35｜导入已有数据时的合并/覆盖冲突与用户预期不符（P2）

- **模块**：全部（若支持在非空 Stage 16 上导入）
- **证据**：Stage 15 `restoreBackup` 是整体替换（"用备份替换当前全部数据"）并保留本机 AI 配置；Stage 16 未来可能有新数据，若无策略会覆盖或重复。
- **触发/影响**：用户新记录/交易被覆盖丢失；或同 ID 冲突处理不可预期。
- **迁移控制**：首版仅支持**空库首次导入**或提供“整体替换（先自动备份当前 Stage 16 数据）”单一明确路径；合并模式作为后续里程碑，定义逐实体冲突策略（按 legacy_id 存在即跳过/保留新值/逐项询问）；导入前向用户展示冲突预览。
- **验收标准**：替换模式先备份且可回滚；非空库合并逻辑（若提供）经冲突夹具验证并展示预览。

#### R-36｜校验不完整：只核清单计数不核引用/哈希/语义（P1）

- **模块**：全部
- **证据**：Stage 15 `validateBackup` 已较严格（哈希、计数、引用），但仍有局限：未检查 `stages[].linkedActions` 悬空、checkins 重复、分类/账户引用是否全部存在、未知字段、thumb 配对；v4 无哈希。
- **触发/影响**：坏包通过导入后才发现业务异常；后期修复成本高。
- **迁移控制**：Stage 16 导入前校验覆盖：包结构/路径安全/版本/每文件 SHA-256/CRC（若有）/JSON 结构/类型/范围/枚举/日期真实性/ID 唯一/每类引用图/checkins 唯一性/budgets 唯一性/媒体配对与魔数/百分比可解码抽检/counts 一致性/特殊语义校验（金额、每日回顾、AI roles）/未知字段清单；分为 FAIL（阻断）与 WARN（可确认继续）。
- **验收标准**：每类坏数据夹具均被对应规则检出；校验报告字段完整可审计。

#### R-37｜外部 SAF 导出/导入路径与生命周期不受控（P2）

- **模块**：全部（导出/导入）
- **证据**：`saveBlobToDevice` 走 `ACTION_CREATE_DOCUMENT`，用户可保存到云盘；外部文件不随应用清空；用户可能选到只读/限容 Provider；导入用文件选择器读取用户任选文件。
- **触发/影响**：用户把包放公共目录泄露隐私；云盘同步大文件失败；重复选择旧备份；读取被撤销的 URI 失败。
- **迁移控制**：导出/导入用临时权限 URI 即时读写；导入后复制到应用私有 staging 再校验，不长期持有外部 URI；UI 显示所选文件时间/大小/摘要；导入完成后提示删除外部包（用户确认）；不默认写入公共 Downloads，而由用户选择或写应用私有 staging。
- **验收标准**：选择慢/中断/不可写 Provider 时提示清晰且无半写；导入完成后不依赖外部文件后续可用性。

#### R-38｜大包/大 JSON 解析内存峰值与 ANR（P2）

- **模块**：房间/全部
- **证据**：Stage 15 全量 state JSON 解析 + 媒体 base64 多次峰值；`records` 5 万条、`transactions` 10 万条、`aiCost` 10 万条 → state JSON 可达数十 MB；Room 导入若一次性 `JSONObject` 转 List 内存放大。
- **触发/影响**：低内存设备 OOM/ANR/被系统杀，迁移失败。
- **迁移控制**：导入在后台/WorkManager + 前台通知进度；JSON 流式解析（如 Moshi/JsonReader streaming）或限制单次内存；分批次入库同事务；媒体流式；给出进度与预计剩余；失败可重试/回滚；对超大包提示预留空间与电量。
- **验收标准**：满上限夹具（5 万记录/10 万交易/100MB+媒体）在目标设备内存下不 OOM、不 ANR，可后台完成。

#### R-39｜保护备份历史快照与新库混淆/被误恢复（P2）

- **模块**：全部（旧备份）
- **证据**：`protection_backups` ≤20 个 v5 ZIP，每次旧恢复前自动生成；无列表导出入口；Stage 16 若扫描旧目录可能导入多个快照冲突。
- **触发/影响**：误把旧快照当最新数据导入造成回退；多份重复占用空间；敏感旧数据留存。
- **迁移控制**：Stage 16 导入器只导入用户**显式选择**的一个迁移包，不自动扫描旧保护备份；若用户选择旧保护备份 ZIP，按普通 v5 ZIP 解析并要求确认其 `createdAt` 较旧；旧保护备份列清单（时间/大小）供用户自行决定保留/删除。
- **验收标准**：自动扫描不会读入多个快照；选择旧 ZIP 时有明显警告与创建时间对比；迁移报告显示包来源时间戳。

#### R-40｜提醒重建/权限/旧应用双提醒（P1）

- **模块**：11 设置、2/3/8/9 提醒
- **证据**：`cike_native_reminders`（plan_json/plan_ids/focus_at/review_enabled/review_time）；`ReminderScheduler` + `ReminderReceiver` + `BootReceiver`；`POST_NOTIFICATIONS` 与 `RECEIVE_BOOT_COMPLETED` 权限；Stage 15 旧版不会被卸载直到验收。
- **触发/影响**：不重建 → 用户丢失任务/目标/人生节点/每日回顾提醒；直接导入 plan_json → PendingIntent/requestCode 与新包不匹配、旧绝对时间过期导致乱响；双应用同时提醒打扰；通知权限未授予导致静默不响。
- **迁移控制**：不迁移 `plan_json`/`plan_ids`/`focus_at` 原值；按迁移后的任务/目标/人生节点/专注设置与 `nativeReminders`、`dailyReviewEnabled/Time` 重新计算计划（明确未来时间点/本地日语义）；首次启动引导通知权限；提供“关闭旧 Stage 15 提醒”步骤；导入后立即抽检 4 类提醒计划数量与下个触发时间。
- **验收标准**：提醒计划与旧版规则对照（如每日回顾时间、任务日期 09:00 规则）一致；重启设备后提醒仍有效；无旧包 PendingIntent 崩溃；权限拒绝有提示。

#### R-41｜重置/清空后旧残留导致“迁移了一个以为已删的过去”（P2）

- **模块**：6/10/11/12
- **证据**：同 R-08；另 `clearAllAppData` 匹配 `startsWith('cike')` 会删除所有 cike 键但也可能漏非 cike 键（目前无）；保护备份 `.tmp` 可能残留。
- **触发/影响**：用户先清空想重新开始，迁移器仍带出旧 usage/context/窗口布局。
- **迁移控制**：见 R-08；迁移前展示“原生残留摘要”，默认忽略；若用户需要旧 usage 需明确勾选。
- **验收标准**：清空后迁移默认不携带旧原生数据；需用户确认才导入原生残留。

#### R-42｜日期范围/月历边界、`dayOfMonth 1–28`、预算月份逻辑变更（P2）

- **模块**：4 记账
- **证据**：`recurring.dayOfMonth` 限 1–28（UI 校验），避开月底；`ledgerMonth` 是 UI 当前月份状态（不落盘）；周期执行依赖 `currentMonth()` 本地月字符串；预算按月。
- **触发/影响**：Stage 16 若支持 29–31 或按 UTC 算月，周期记账日期与预算归属变化；旧模板 `dayOfMonth` 非法值需清洗报告。
- **迁移控制**：保持 `dayOfMonth 1–28` 与本地月 `YYYY-MM` 语义；迁移按原值校验（越界报 WARN）；预算无月份字段（月预算模板），不要虚构历史月份预算。
- **验收标准**：周期模板字段一致、执行规则回归测试通过（含 2 月/闰年/本地月边界）。

#### R-43｜重复使用旧 `lastExecutedMonth`/`lastReviewPromptDate` 等状态字段阻塞新操作（P2）

- **模块**：4 记账、9 回顾
- **证据**：`execute-recurring` 若 `lastExecutedMonth === currentMonth()` 拒绝执行；`checkDailyReview` 若 `lastReviewPromptDate === today` 当天不再提醒。
- **触发/影响**：迁移当月/当天，用户看到“本月已执行过/今天已提醒”但新应用里看不到对应交易/提醒记录，产生疑惑；若旧应用已执行过同月交易会重复执行风险。
- **迁移控制**：`lastExecutedMonth` 保留（因为它对应已迁移的历史交易月份，可防重复）；迁移报告解释该语义并关联展示对应月份交易是否存在；`lastReviewPromptDate` 建议按天重置或保留并在 UI 写明，取决于产品偏好；测试迁移当天执行周期记账行为。
- **验收标准**：不出现同一模板同月重复交易；用户可理解状态来源；回顾提醒当天表现符合文档约定。

#### R-44｜旧字段/缺省值（`goals.kind='daily'`、缺 `horizon`、AI 字段缺失）转换不一致（P2）

- **模块**：2 目标、10 AI、12 宠物
- **证据**：`migrateState`（2805–2920）与 `sanitizeImportedState` 对 `kind='daily'` 归为 habit/迁移；旧目标无 `horizon` 时 `sanitize` 默认 long；旧 AI 配置无 `aiModelStrong`/`aiReadScopes` 等；宠物 `animMode` 默认 soft 而 `motionLevel` 默认 full。
- **触发/影响**：旧习惯显示为长目标/短期目标丢失截止日；旧 AI 配置被默认模型覆盖；宠物动效与旧观感不同。
- **迁移控制**：原始 `state` 保留在 raw/；转换前后对比报告（旧值→新值→原因）；`goals.kind='daily'` 根据旧版真实语义（习惯 vs 每日任务）选择转换，不能一刀切；缺失字段填默认时写入报告而非静默；Stage 16 兼容旧字段保留 `legacy_extra_json`。
- **验收标准**：旧版夹具转换清单逐项可审；目标类型/习惯周期/宠物参数抽样人工核对通过。

---

### E. 真机未验证 / 认知边界

#### R-45｜未真机取证，实际数据量/异常未知（P1）

- **模块**：全部
- **证据**：本审计仅解压源码，未连接设备；`/data/data` 路径、文件大小、索引计数、历史残留均未实测。
- **触发/影响**：实际可能存在源码外异常（旧键残留、明文 Key、restoreJournal、超 120MB 媒体、损坏记录、旧版本格式）；若按假设直接迁移可能失败或漏项。
- **迁移控制**：Step 0 真机只读盘点（root 或经用户授权的导出器）：存储清单/大小/键统计/记录计数/校验状态；产出 `device-inventory.json` 作为迁移基线；若无法盘点，明确告知仅能基于用户导出的文件判断，并加“未验证项”清单。
- **验收标准**：迁移前有真机只读盘点报告（或用户确认无法提供并接受风险）；计划/报告中的数字与实际包核对一致。

#### R-46｜使用统计/SQLite 无样本验证采集与格式（P2）

- **模块**：6 手机使用
- **证据**：`UsageStatsRepository.kt` 建表/采集逻辑已读，但未运行；`enter_count=-1` 语义、`last_range` 字符串格式、时区边界、系统权限未授予时行为需真机验证。
- **触发/影响**：导入字段映射或默认值错；空库/权限拒绝导致首次采集异常。
- **迁移控制**：真机只读导出 `usage_daily` 样本并统计 `enter_count=-1` 占比、day 范围；在 Stage 16 测试权限拒绝→授权→增量采集；对 `-1` 保留为可空/未知而不是 0 次。
- **验收标准**：样本导入后逐列比对一致；权限/首次刷新测试通过。

#### R-47｜WebView 版本/webassets origin 目录差异（P2）

- **模块**：7/11/12（媒体与 Web 存储读取）
- **证据**：IndexedDB/LocalStorage 实际目录名随 System WebView 版本/应用升级可能变化；迁移若依赖硬编码路径易失败。
- **触发/影响**：只读导出器找不到数据目录或读错 origin；遗漏旧数据。
- **迁移控制**：只读导出优先走应用内 WebView API/导出入口而不硬编码内部路径；若必须目录扫描，枚举 `app_webview/Default` 下实际目录并报告来源；不依赖路径假设写入。
- **验收标准**：真机确认实际目录；导出器报告来源路径/大小；不在源码中硬编码未经验证的目录（Stage 16 实施时注意）。

#### R-48｜鲸鱼娘自定义素材/非图片附件是否存在与源码判断不符（P3，待确认）

- **模块**：12 桌面伙伴、多媒体
- **证据**：源码未发现用户自定义鲸鱼娘图片/动画入口（仅内置 `res/drawable-nodpi/whale_*.png` 14 个 + `assets/web/whale_idle_preview.png` + `WhaleCharacterView` 映射）；未发现视频/音频/PDF/Word/TXT 附件入口；无 CAMERA/RECORD_AUDIO/外部存储权限。
- **触发/影响**：若真机实际存在用户另存/其它版本功能产生的内容，按本审计结论会被遗漏。
- **迁移控制**：与用户确认实际使用情况；只读盘点应用私有目录与用户指定的外部文件夹（用户主动提供路径才看）；若发现意外文件在报告单列（不自动并入业务迁移）。
- **验收标准**：用户签字确认无此类内容或清单已纳入新增导出项。

---

## 4. 按 12 个模块的风险映射（速查）

| 模块 | 关联风险编号 | 最高等级 | 迁移结论 |
|---|---|---|---|
| 1 此刻首页 | R-01、R-20、R-24、R-27 | P0（卸载） | 配置随 state；背景图随媒体；派生重算 |
| 2 清单与任务 | R-21、R-23、R-44、R-40 | P1 | 状态/数组可迁；引用清理+报告；提醒重建 |
| 3 专注 | R-20、R-28、R-40 | P1 | focusSessions 可迁；进行中状态按用户选择，不自动续跑 |
| 4 记账 | R-19、R-21、R-27、R-42、R-43 | P1 | 必须元→分精确转换并逐笔对账 |
| 5 统计 | R-19、R-27、R-45 | P0（卸载） | 无表可迁；迁移后重算并对照指标 |
| 6 手机使用 | R-02、R-04、R-08、R-13、R-45、R-46 | P0 | 只能原生补充导出；默认或勾选迁移；重新授权 |
| 7 人生记录 | R-01、R-05、R-07、R-09、R-18、R-25、R-26、R-34 | P0 | 可迁（≤120MB 或流式）；回收站/媒体校验/GPS 无 |
| 8 人生节点 | R-25、R-40 | P2 | 可迁+提醒重建 |
| 9 每日回顾 | R-17、R-18、R-29、R-43 | P1 | 原文保留+结构化解析+报告 |
| 10 AI 助手 | R-02、R-03、R-10、R-11、R-12、R-15、R-16、R-24、R-30、R-32 | P0 | Key 重输；历史合并去重；scope 默认关；context 不迁 |
| 11 系统设置 | R-02、R-08、R-12、R-24、R-40、R-47 | P1 | 设置迁移+差异报告+原生提醒重建+备份策略检查 |
| 12 鲸鱼娘桌面伙伴 | R-02、R-08、R-24、R-45、R-48 | P1 | pet 设置迁移；布局可选/重置；资源复刻；运行态丢弃 |

---

## 5. 风险控制落地顺序（迁移实施时）

| 阶段 | 必须先关闭的风险 | 交付门槛 |
|---|---|---|
| 迁移前（只读盘点） | R-01、R-45、R-05 评估、R-10/R-11 检查、R-04 导出、R-03 导出 | 真机只读盘点报告 + 用户确认迁移范围/放弃项 |
| 导出器实现 | R-02、R-03、R-04、R-05、R-06、R-11、R-12、R-14 | 标准迁移包（可加密）生成，哈希清单完整，无明文 Key/context |
| 导入器校验 | R-06、R-07、R-14、R-22、R-23、R-24、R-25、R-26、R-36 | Dry-run 报告：0 FAIL；所有 WARN 用户确认；差异逐字段 |
| 转换入库 | R-19、R-18、R-20、R-21、R-28、R-30、R-31、R-34 | 全量完整性对照表 + `foreign_key_check` 为空 + 事务/故障注入测试通过 |
| 验收/切换 | R-01、R-08、R-27、R-29、R-32、R-35、R-40、R-41、R-43 | 用户抽样验收通过；保留旧应用/包；Stage 16 隐私/清空/提醒复测通过；最后才卸载 Stage 15 |

---

## 6. 用户必须确认的事项（汇总）

1. **原生数据取舍**：手机使用统计（`usage_daily`，约 90 天）、悬浮窗独立消息/待结算 token 成本、Root 快照、悬浮窗窗口布局、旧提醒计划，分别选择「迁移 / 重建 / 放弃」哪些？其中使用统计和悬浮窗消息不在内置备份，若不接受在 Stage 15 上加只读补充导出入口（需后续授权修改 Stage 15 只读功能或 root 只读拉取），则只能放弃或由用户另行提供。
2. **API Key**：确认接受“不迁移、在 Stage 16 重新输入”；确认不允许导出/明文保存任何旧 Key；是否要求在迁移发现旧明文 Key 时给出安全提示。
3. **数据范围**：回收站记录是否迁移（建议迁移）；记录草稿/错误日志/旧保护备份/旧 `cike_web_v1/v2` 是否迁移（建议草稿可迁、错误日志脱敏可选、保护备份与旧键不迁）；`restoreJournal` 不迁。
4. **媒体现状**：**确认附件总大小是否超过 120 MB**；确认是否有视频/语音/PDF/Word/TXT 等不属于 Stage 15 的文件需要另外处理；确认是否接受缩略图仅派生缓存、原文件名无法恢复。
5. **只读导出方式**：是否同意后续在**不改动 Stage 15 业务数据/不删除文件**的前提下，为其增加只读迁移导出入口（或允许在已 root 设备上只读拉取应用私有目录）？若都不同意，则按“仅内置 v5 ZIP（Web 数据+媒体）+ 原生可重建项重建 + 其余明示放弃”方案执行并签字。
6. **迁移模式**：Stage 16 首次导入是否在空库执行？是否接受“仅支持整体替换（先自动备份 Stage 16 当前数据）”，不做自动合并？若需合并，冲突策略（跳过/保留新/逐项询问）为何？
7. **隐私与加密**：迁移包是否要求口令加密？是否接受明文包仅保存在应用私有/本地并由用户在导入后删除？Stage 16 是否保持禁用系统云备份与第三方日志上报？
8. **桌面伙伴与提醒**：旧悬浮球坐标/停靠偏好是否迁移（建议重置到默认，仅迁移 `settings.pet` 参数）？迁移期间如何安排关闭旧 Stage 15 提醒（避免双提醒）？
9. **时区/日期**：是否确认历史日期保持旧设备原始本地日、不随新设备时区重算？导出时是否允许读取系统时区用于记录基准？
10. **验收与保留**：导入前是否要求先看 Dry-run 报告再确认？导入成功后保留 Stage 15 旧应用/原导出包多久？验收指标与回退接受标准是否同意方案建议中的清单？

---

## 7. 附：关键证据索引

| 风险关联 | 源码位置 |
|---|---|
| 系统备份禁用 | `AndroidManifest.xml`、`res/xml/data_extraction_rules.xml` |
| 备份内容/120MB/媒体格式 | `index.html` 1924–2000、1851–1886、2040–2145 |
| 清空不彻底 | `index.html` 2409–2478；`AiOverlayStore.kt` 65–72；`BackupVault.kt` |
| 原生 prefs / SQLite / Keystore | `AiOverlayStore.kt`、`AiOverlayService.kt`、`SecureSecretStore.kt`、`UsageStatsRepository.kt`、`RootReadGateway.kt`、`ReminderScheduler.kt` |
| 金额/时间/校验清洗 | `index.html` 1373–1830、7288–7326、7455–7505、4192–4212 |
| AI 合并与截断 | `index.html` 4890–4955、5855–5870、5690–5705、5750–5850 |
| 日常回顾/专注/记录/软删 | `index.html` 5395–5420、6645–6675、4192–4212、5246–5420、7700–7830 |
| 媒体 IDB/缩略图/清理 | `index.html` 2995–3173、3505–3530、2614–2626、5309–5313、6955–7000 |
| 提醒调度 | `ReminderScheduler.kt`、`ReminderReceiver.kt`、`BootReceiver.kt` |
| 恢复/回滚模型可借鉴 | `index.html` 2211–2410、3050–3075 |

---

# 第四部分｜Stage16-数据迁移方案建议

> 原独立文件：`Stage16-数据迁移方案建议.md`（内容原样整合，仅调整标题层级归属）

> 文档性质：**迁移方案设计文档（不编写、不生成任何迁移程序/脚本/工程代码）**。
> 关系：本文基于《Stage15-全量数据存储结构审计报告》《Stage15-多媒体附件存储审计报告》《Stage15-数据迁移风险清单》，提出 Stage 16 原生层（建议 Room + 应用私有媒体目录 + 加密偏好）的迁移路线、标准包规范、校验规则、字段映射、事务与回滚、验收标准。
> 硬约束重申：**现在不修改 Stage 15 任何源码/文件/数据；不创建 Stage 16 工程；不写迁移实现代码**；本文所有需要改动 Stage 15（例如未来新增“只读迁移导出”入口）的事项均为**后续需用户明确授权的可选步骤**。

---

## 1. 目标、范围与原则

### 1.1 目标

将 Stage 15 的 12 个一级模块中**用户确认迁移**的现存数据，无损/可解释地迁移到 Stage 16 原生存储（建议 Room/SQLite + 应用私有媒体目录 + Keystore/加密偏好），做到：

- **源数据只读**：Stage 15 应用数据、源码、保护备份、数据库全程不被修改/删除/重置。
- **可验证**：导入前 Dry-run 报告、导入后逐项对账（数量/金额/引用/哈希）。
- **可回滚**：任何阶段失败都能回到导入前状态；Stage 16 导入前自动备份当前 Stage 16 数据。
- **可解释**：每一处清洗、默认补齐、截断、去重、丢弃、引用修复都写入迁移报告，不静默。
- **幂等**：同一迁移包重复导入不会造成重复数据。
- **安全**：API Key 不导出、不明文；敏感数据本地流转、可选口令加密、最小化不迁移（`context`/Root 快照/错误日志默认不迁/脱敏）。

### 1.2 范围（按 12 模块决策表）

| 模块 | 建议迁移级别 | 数据内容 | 备注 |
|---|---|---|---|
| 1 此刻首页 | 随源迁移/重算 | settings + 源集合 + bgId 媒体 | 无独立表；派生重算 |
| 2 清单与任务 | 必须迁移 | actions、goals/stages/checkins/history | 引用修复+报告；提醒重建 |
| 3 专注 | 必须迁移（进行中状态需确认） | focusSessions + focus 运行快照（可选转草稿/丢弃） | `sec` 实际用时；不自动续跑 |
| 4 记账 | 必须迁移（金额精确转换） | ledger 5 数组 | 元浮点→Long 分；逐笔对账 |
| 5 统计 | 不迁移，重算 | 无独立数据 | 迁移后指标对照 |
| 6 手机使用 | **可选（强建议迁，但属敏感）** | SQLite `usage_daily` + prefs（prefs 可选） | 原生补充导出；重新授权 |
| 7 人生记录 | 必须迁移（含媒体） | records（含回收站）+ tags + photoId 媒体 | 媒体校验；草稿可选 |
| 8 人生节点 | 必须迁移 | lifeNodes | — |
| 9 每日回顾 | 必须迁移（保留原文） | records(kind=daily_review) + 解析字段 | 原文优先，解析失败报告 |
| 10 AI 助手 | 必须迁移（Key 除外） | aiMemory/aiHistory/aiCost + settings.ai* + overlay 合并 | API Key 重输；context 不迁；依据风险 R-03/R-10/R-15/R-16/R-30 |
| 11 系统设置 | 必须迁移（差异报告） | settings + 补充选择 | 原生提醒计划重建；布局可选 |
| 12 鲸鱼娘桌面伙伴 | 设置迁移；布局可选 | settings.pet + 可选 window 布局；内置资源由 Stage 16 复刻 | 运行态/坐标不直接沿用 |

**明确不迁移**：`cike_secure`/Keystore 密文、任何明文 `aiKey`、`cike_ai_overlay.config.context`、`restoreJournal`、`protection_backups/*.zip`（不作为业务数据导入）、`cike_overlay_account_draft_v1`（10 分钟临时草稿）、运行时 `aiMessages`/undo/`pendingRecordPhotoId`/`ledgerDraft`、旧 `cike_web_v1/v2`（仅检测报告）、外部 SAF 文件（除非用户明确选择作为旧 v4/v5 备份源）。

### 1.3 原则

1. **原文保留**：标准迁移包保留 `raw/`（原 v5 ZIP 或原始 state JSON、原始原生补充 JSON），Stage 16 映射错误时可在不重新接触 Stage 15 的情况下重跑转换。
2. **先校验后写入**：FAIL 零写入；WARN 需用户逐项/汇总确认。
3. **先 staging 后原子提交**：媒体与 DB 不在 live 目录半写。
4. **ID 解耦 + legacy 映射**：Stage 16 用自身主键（建议 UUID/ULID 或自增+UUID），所有旧对象经 `id_map` 映射；`legacy_source='stage15'` + `legacy_id` 唯一，用于幂等/追溯。
5. **最小权限/最小数据**：默认不迁高敏非必要项（Root、context、errorLog 原文），使用统计为显式可选。
6. **不修改 Stage 15**：只读来源；如需 Stage 15 新增只读导出入口，单独立项/授权，且不改变业务数据与现有功能。

---

## 2. 总体迁移流程（六阶段 + 导入后收尾）

```
阶段 0  真机只读盘点（前置）
   ↓
阶段 1  只读导出（Stage 15 数据 → 原样 v5 ZIP / 原生补充只读导出）
   ↓
阶段 2  标准迁移包（cike-migration v1）封装 + 哈希清单 + 可选加密
   ↓
阶段 3  导入前校验（Dry-run：结构/哈希/引用/语义/冲突 → 报告 → 用户确认）
   ↓
阶段 4  字段映射与转换（内存/临时映射，不直接写 live DB；输出转换差异）
   ↓
阶段 5  导入 Stage 16 原生层（Room + 私有媒体目录：staging → 单事务/原子提交 → journal）
   ↓
阶段 6  完整性验证（数量/金额/引用/哈希/抽样展示/对照表 → 用户验收）
   ↓
阶段 7  切换与保留（停用旧提醒、保留 Stage 15 旧数据/迁移包观察期；不自动卸载旧应用）
```

### 2.1 阶段 0：真机只读盘点（待用户授权后执行）

- 目的：把「待验证」变成事实，防止基于假设迁移失败（风险 R-45）。
- 方式：优先通过后续获得授权的只读导出入口或 root 只读拉取；只读列出：
  - `cike_web_v3` 是否存在、顶层计数、settings 关键项（不输出 Key/密码）；
  - `cike_web_v1/v2` 是否残留；
  - IndexedDB `files` 总键数、原图/缩略图配对、孤立、总字节、最大文件；
  - `restoreJournal` 是否存在及大小；
  - `cike_usage.db` 行数/日期范围/包数；`cike_usage_prefs`；
  - 7 个 SharedPreferences 是否存在及大小（不打印 `cike_secure` 值、不打印 `config.context` 正文）；`cike_ai_overlay.messages` 条数、`pending_usage` 条数；`cike_ai_overlay_window` 值；`cike_native_reminders` 计划条数；`cike_root_read.enabled/snapshot` 大小；
  - `files/protection_backups` 文件数/总大小/时间范围/`.tmp`；
  - 外部 SAF 导出文件证据（由用户告知，不自动扫盘）。
- 输出：`device-inventory.json`（不含密钥/不打印个人正文）→ 用于确认迁移范围与可行性。

### 2.2 阶段 1：只读导出（三种路径，按用户选择）

| 路径 | 适用 | 能导出 | 限制 | 需用户授权 |
|---|---|---|---|---|
| **A. 现有 v5 ZIP（内置导出）** | 所有用户；媒体总量 ≤120MB 且 IDB 完整 | Web state + extras + 全部 `files` 媒体 | 不含原生 SQLite/prefs/Keystore；>120MB 失败；不包含 `restoreJournal`/旧键；不含 `context`/errorLog?（errorLog 在 extras 有但需脱敏） | 否（用户自己点导出） |
| **B. Stage 15 只读迁移导出入口（后续新增，不改业务）** | 需要完整迁移（含原生数据/超 120MB 媒体）且用户同意后续改动 Stage 15 | A + `usage_daily` 全部/`usage_prefs` + overlay messages/pending_usage + 可选 root/window/reminders；流式写包、直接加密/分块，不把媒体全读进内存 | 需在 Stage 15 后续版本实现并安装（**本轮不做**）；仍不导出 Key/context | **需要**（授权修改 Stage 15 只读导出功能/发布新 APK） |
| **C. Root 只读拉取（用户设备已 root）** | 技术用户、不愿改动 Stage 15 APK | 直接只读复制应用私有目录（WebView LevelDB/IndexedDB、SQLite、prefs、protect backups） | 需 root；WebView LevelDB/IDB 原文件不可直接给 Stage 16 用，需解析（建议仍通过应用内 JS/只读导出器生成 JSON+Blob 包，而不是解析 LevelDB 二进制）；仅作为补充；操作风险高、需谨慎 | **需要**（用户明确同意并自行操作/授权） |
| **D. 仅放弃原生** | 用户不愿授权 B/C 且只有 v5 ZIP | A，声明放弃 usage/overlay 独立消息/pending cost/root/window；提醒/config/宠物设置按可重建处理 | 丢失项书面确认 | 需要（签字确认放弃清单） |

**导出必须遵守**：
- 不写 Stage 15 任何存储/文件；导出过程仅读，生成本地临时文件到 Stage 16 staging 或用户选择路径，不修改原数据。
- 导出时记录导出设备时区/语言/系统时间/屏幕密度（用于时区/布局判断；不包含设备标识符）。
- 导出后立刻校验生成包（数量/SHA-256），并保留原始 v5 ZIP 哈希。
- 导出前提醒用户：若 Stage 15 有保存失败提示/未完成草稿，先在 Stage 15 处理并正常保存后再导出（只读原则下导出器不代为保存）。
- 若用户旧数据只有 v4 JSON，建议先在 Stage 15 恢复并重新导出 v5；无法做到时按 R-06 降级路径处理。

### 2.3 阶段 2：标准迁移包 `cike-migration` v1

#### 2.3.1 目录结构（建议）

```
cike-migration-<exportedAt>-<shortId>/
├─ manifest.json                  # 包元数据、版本、来源、内容清单、SHA-256、标记
├─ data/
│  ├─ state.raw.json              # 原始 Web state 副本（已剔除 aiKey；未映射前原样）
│  ├─ state.normalized.json       # 校验/规范化后的 Web state（canonical，供导入）
│  ├─ extras.json                 # focus 快照、recordDraft、splash、onboarded（errorLog 默认不放或脱敏可选）
│  └─ native/
│     ├─ usage_daily.jsonl        # 仅当导出：每行一 usage_daily 行（含原字段类型）
│     ├─ usage_prefs.json         # 可选（last_refresh/last_range）
│     ├─ ai_overlay.messages.json # 仅当导出：messages 原样
│     ├─ ai_overlay.pending_usage.json # 仅当导出：pending_usage 原样
│     ├─ app_window.json          # 可选：window 布局偏好
│     ├─ root_snapshot.json       # 可选：默认不导出/不迁移
│     └─ reminders.raw.json       # 可选：旧计划只读参考（不直接作为 Stage 16 闹钟）
├─ media/
│  ├─ original/<legacy_id>.<ext>  # 原图原字节；ext 按 MIME 安全映射（bin 可作未知兜底）
│  └─ thumbnail/<legacy_id>.jpg   # 可选：旧缩略图（派生）
├─ raw/
│  ├─ source-backup.zip           # 可选：用户提供的原 v5 ZIP（原样保存，便于重放）
│  └─ exporter-notes.json         # 导出器/设备上下文（时区、来源版本、导出方式 A/B/C）
└─ checksums.sha256               # 全包文件哈希列表（manifest 内也列）；可另附外部 .sha256
```

> 若使用加密包（推荐对敏感用户）：整体打包为单个加密容器（如 `.cikepkg`），采用“分块加密 + 每块认证标签 + 头部存 KDF 参数/盐/nonce/版本”，支持流式解密；口令不落盘；包名与内容大小做最小暴露（必要时填充到块边界）。加密格式细节在 Stage 16 实施设计时冻结，本方案不写实现代码。

#### 2.3.2 `manifest.json` 字段规范（建议 schema）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `format` | string | 是 | 固定 `cike-migration` |
| `schemaVersion` | int | 是 | 首版 `1`；导入器按自身支持范围接受 |
| `packageId` | string | 是 | 随机 UUID/ULID，用于去重/导入记录 |
| `exportedAt` | number(ms) | 是 | 导出时间（绝对毫秒） |
| `exportedTimezone` | string | 是 | 导出设备时区 ID（如 `Asia/Shanghai`）及 UTC 偏移；用于历史本地日期语义说明 |
| `source` | object | 是 | `{applicationId:'com.cike.app', versionCode:17, versionName:'1.3.0-stage15', backupVersion:5, exportMethod:'A|B|C', webViewVersion?}` |
| `contents` | array | 是 | 每项 `{path, kind:'json'|'jsonl'|'media_original'|'media_thumb'|'raw'|'binary', bytes, sha256, mime?, legacyId?, role?, recordCount?}`；所有非 manifest 文件必须列出 |
| `counts` | object | 是 | 各业务对象源计数：records(active/trash)、goals、stages、checkins、actions、focusSessions、lifeNodes、accounts、categories、transactions、budgets、recurring、aiMemory、aiHistory(state)、aiCost、overlayMessages、pendingUsage、usageDailyRows、mediaOriginal、mediaThumbnail、orphanMedia 等 |
| `includes` | object | 是 | `{state:true, extras:true, media:true, nativeUsage:bool, overlayMessages:bool, pendingUsage:bool, overlayWindow:bool, rootSnapshot:bool, remindersRaw:bool, protectionBackups:false, apiKey:false, overlayContext:false, errorLog:bool, legacyKeys:false}` |
| `sensitive` | object | 是 | `{containsPersonalData:true, categories:[...], encrypted:bool, encryption?:{algo,kdf,iterations,salt...不含口令}}`；提醒用户妥善保管 |
| `warnings` | array | 是 | 导出阶段已知警告（如“旧版 v4 源：无媒体哈希”“部分缩略图缺失”“存在孤立媒体未纳入”等） |
| `decisions` | object | 是 | 用户导出时已确认的放弃/保留项（如 `nativeUsage:'excluded_by_user'`） |
| `complete` | bool | 是 | 导出是否完整（FAIL 级导出设为 false，导入器默认拒绝） |

#### 2.3.3 导出内容规则

- **`state.normalized.json`**：不是重新发明数据；与 `state.raw.json` 同构，仅做类型/枚举/空值规范与去除 `aiKey`；不要在这一步做业务字段重命名（映射在 Stage 16 导入器阶段 4 完成）；保留原始未知字段于 `settings._legacyExtra`/对象内或 `raw/`。
- **AI Key/context/errorLog**：`state.raw/normalized` 中 `settings.aiKey` 必须删除；`cike_secure` 不读取；`cike_ai_overlay.config.context` 不导出；`errorLog` 默认不入包（若用户要求，脱敏可疑 Key/长文本并标记）。`config.recentHistory` 不导出（派生副本）。
- **媒体**：原图与缩略图分目录，保留 `legacy_id`；若原图缺失仅存在 thumb → 原图项标记 missing，thumb 标 `degraded_only:true`；孤立媒体默认不进 `media/`（列 `orphan_media.json` 报告，用户可选指定导出但不自动导入）；所有文件流式计算 SHA-256。
- **原生 usage**：`usage_daily.jsonl` 每行原字段类型（`package_name:string, day:string, foreground_ms:long, enter_count:int, last_time_used:long|null, updated_at:long`），不重算 day；行按 `(day, package_name)` 排序；报告行数与合计时长。
- **提醒/布局/Root**：提醒 raw 仅作参考；布局可选；Root 默认 `includes.rootSnapshot=false`。

### 2.4 阶段 3：导入前校验（Dry-run）

#### 2.4.1 校验分级

- **F（Fatal / FAIL）**：阻断导入，零写入。例：包损坏、哈希不符、路径非法、版本不支持、必需文件缺失、JSON 结构/类型不可修复、`complete=false`、必需媒体文件缺失且用户未接受缺失清单、空间不足、包内包含非法 Key 字段且未处理。
- **W（Warn / 需确认）**：可在用户知情确认后继续，且必须写入报告。例：孤立媒体、仅 thumb 缺原图、重复/悬空引用将被修复、字段默认回落、截断/去重、旧 v4 源、`cike_web_v1/v2` 残留不迁、原生项未导出、提醒时间规则变化、旧布局偏出屏幕。
- **I（Info）**：统计信息（计数、总字节、去重数、转换前后对照）。

#### 2.4.2 校验项矩阵（V0–V16）

| 编号 | 校验 | 规则要点 | 失败级别 |
|---|---|---|---|
| V0 | 包结构与安全 | 条目白名单；拒绝 `..`、绝对路径、反斜杠、空条目、符号链接、异常条目数/压缩比；流式读取；加密包先验口令/完整性；manifest 与 `checksums.sha256` 互校 | F |
| V1 | 格式/版本 | `format==='cike-migration'`、`schemaVersion` 在支持范围、`source.backupVersion`（5/4）已知、未知高版本拒绝并提示升级 | F |
| V2 | 文件完整性 | 每文件 `bytes` 与 `sha256` 匹配 manifest；`raw/source-backup.zip` 若存在校验 manifest/CRC（v5）；所有 JSON 可解析且编码 UTF-8 | F |
| V3 | 清单与计数 | `contents` 覆盖全部实际文件（manifest/checksums 除外）；`counts` 与解析后实际数量逐项一致（不一致需重算并标 W，但若缺失源文件则 F） | F/W |
| V4 | 重复与幂等 | `packageId`/包哈希是否已导入过（默认跳过并报告）；`contents` 无重复路径/重复 `legacyId`（媒体）；JSON 内实体 ID 无被引用重复（对照 Stage 15 的 `duplicateIdRefConflicts` 语义）；无 id 对象可计算稳定指纹 | F（已导入则按策略跳过） |
| V5 | 数据结构与类型 | state 顶层九大容器齐全；records/goals… 数组内每项类型合法；settings 36 字段类型/枚举/范围校验；`safeId`、日期真实性、时间 `HH:mm`、月份 `YYYY-MM`、`dayOfMonth 1–28`、金额有限非负（交易 >0）、布尔/字符串长度记录（超限列 W 不静默截断，由用户确认或保留原文） | F（结构不可修复）/W（可修复/超限） |
| V6 | 引用完整性（Web） | records.photoId 与 settings.bgId → media 原图存在性（缺失列 W/需确认）；actions.goalId→goals；actions.stageId→该 goal stages；stages[].linkedActions→actions；ledger.transactions.categoryId/accountId/toAccountId、budgets.categoryId、recurring.categoryId/accountId → 存在性；type 与字段一致性（transfer 必须有不同 toAccountId、非 transfer toAccountId 置空并报告；income/expense 分类类型匹配检查并报告） | W（修复清单经过确认）或 F（若用户不接受修复） |
| V7 | 集合级约束 | budgets 按 categoryId 唯一（含 total null 唯一）；checkins 同 goal+date 去重；tags 去重/去空；stages ID 在 goal 内唯一；每条记录最多一 photo；同天多条 active daily_review 报告 | W/F |
| V8 | 媒体 | 原图字节读取；magic/MIME 检查（允许 image/*；非图片/未知标 W 并保留原字节隔离）；SHASHA-256 重算一致；尺寸/解码抽检（全部原图小图测试、大图抽样）；缩略图与原件配对；总字节/可用空间评估；禁止把 thumb 充作 original；孤立与缺失报告 | F（哈希/关键文件错）/W（孤立/非图/仅 thumb） |
| V9 | 每日回顾语义 | `kind='daily_review'` 保留 raw_text；按前缀解析；解析失败列 W 清单（数量+legacy_id）；同日多条 active 列 W；不丢原文 | W |
| V10 | 金额/时间 | 每笔金额元→分转换 dry-run 计算并检查 `old≈new/100`（HALF_UP 容差 0）；异常值（NaN/null/负数/超范围）列 F/W；时间字段类型与范围（年份合理、ms 在合理区间）；时区信息存在；本地日期字符串合法性 | W/F |
| V11 | 设置差异 | 对比源 settings 键集合与 Stage 16 期望键；输出缺失/枚举回落/超范围 clamp/丢弃未知字段/`aiRemoteNoticeAccepted` 重置建议/`aiKey` 删除；`aiReadScopes` 按 `aiScopeOn` 语义解释后对照；`aiPriceTable` 保留 | W（逐字段清单） |
| V12 | 原生补充 | `usage_daily` 逐行类型/主键唯一/day 合法/foreground_ms≥0/enter_count≥-1；`ai_overlay.messages` 字段/role 合法；`pending_usage` 合法；`ai_overlay.pending_usage` 折算成本 dry-run；缺文件说明 `includes=false` 或 F（声明包含却缺失） | F/W |
| V13 | 提醒/布局 | 旧提醒 raw 不直接排程；计算新计划预览（数量、下一触发时间）供确认；window 布局按当前屏幕 clamp 结果预览；pet 参数范围 | W/I |
| V14 | 敏感项扫描 | 扫描 `state`/extras/原生 JSON 是否含 `aiKey`/疑似 Key/`cike_secure` 字段；发现则 F 阻断（要求重新导出脱敏）或自动剥离（导出器缺陷）；确认 `context` 不在包内；errorLog 状态 | F |
| V15 | 冲突/目标状态 | Stage 16 目标库是否为空、是否有同 legacy 数据、是否已有导入记录；替换模式先确认自动备份当前 Stage 16 数据；合并模式给出冲突预览（若支持） | F/W |
| V16 | 资源/环境 | 可用空间 ≥（迁移包解压媒体副本 + 媒体迁移包大小 + 当前 Stage 16 备份 + 20% 余量）；电量/前台服务可用性提示；目标数据库版本兼容 | F |

#### 2.4.3 Dry-run 报告内容（给用户确认）

1. 包来源/导出时间/方法、是否加密、是否完整、原 v5 `createdAt`；
2. 总计数表：12 模块每个对象的源数量 vs 预计导入数量 vs WARN 差异；
3. 每个 WARN 的逐项清单（截断/默认/修复/去重/缺失/孤立/非图等），可展开查看前 N 条与导出完整 CSV；
4. 不迁移/放弃清单及原因（原生未导出、context、Key、restoreJournal、保护备份、旧键、运行时态）；
5. 预计空间/时间；
6. 用户选择：取消 / 接受并导入 / 另行导出修正。**未确认不进入阶段 4。**

### 2.5 阶段 4：字段映射转换（dry-run golden + 实际映射共用同一代码路径）

- 详见 §3 映射表。
- 转换器纯函数式设计：输入 `state.normalized` + `extras` + 原生 JSON → 输出 Stage 16 领域对象（暂不落库）；同时输出 `migration_issues`（来源 legacy_id、规则号、原值摘要、新值、级别、用户是否确认）。
- **转换校验（Back-check）**：对每个实体计算反向摘要（字段级哈希或规范化 JSON），与源可映射字段比对；对金额/时间/引用做强制等式检查；发现不一致进入 F/W 清单。
- 转换不依赖 Stage 15 代码运行；规则版本号写入导入批次（如 `mapperVersion='stage15-to-v1'`）。

### 2.6 阶段 5：导入 Stage 16 原生层（Room）——步骤与事务边界

> 本阶段只描述流程，不写代码。

1. **备份当前 Stage 16 数据**：若目标库非空/替换模式，先导出 Stage 16 当前 Room 快照（数据库检查点/备份文件）+ 媒体清单（路径/SHA-256）至 `migration_backups/<timestamp>/`，完成后才可清理目标业务表。
2. **写入导入日志（import_journal）**：记录 `batch_id/package_hash/mode/phase='preparing'/started_at/source_counts/target_snapshot_path`。
3. **媒体 staging**：流式读取迁移包每个原图/缩略图 → 写 `filesDir/import_staging/media/...` → 边写边算 SHA-256 → 与 manifest/expected 比对 → fsync 文件与目录；失败标记并回滚清理 staging。
4. **构建目标数据（Room 事务）**：
   - 使用单个 Room 事务（或构建临时 DB 文件后原子切换）执行：插入 `preferences`、媒体 `media_assets` 元数据、业务各表、`legacy_id_map`、`migration_imports`、`migration_issues`；
   - 表间外键在 Stage 16 启用并检查；
   - 插入顺序按依赖：preferences → accounts/categories → goals/stages/checkins/history → tasks → records/tags → media_assets（记录最终相对路径）→ focus → life_nodes → ledger → ai → usage → 可选布局/草稿；
   - 每表批处理 insert（Room `@Insert` 列表分批）以控制内存；设置 `PRAGMA defer_foreign_keys` 或依序插入，事务结束前 `PRAGMA foreign_key_check`。
5. **提交前校验**：事务内执行对账查询（数量/合计/引用），全部 pass 才标记 journal `phase='applying'`。
6. **媒体激活**：将 staging 媒体目录原子 rename 到最终 `media/` 目录（若已有媒体则合并到新唯一目录/按包分目录，避免覆盖现有 Stage 16 数据）；DB 中保存相对路径（`media/original/<uuid>.<ext>`）不存绝对路径，避免备份/恢复失效。
7. **提交并收尾**：journal `phase='committed'`；写 `migration_imports` 成功记录（包哈希、时间、计数、报告摘要、mapperVersion、是否加密）；清理 staging；保留目标备份至用户验收/观察期。
8. **失败/中断处理**：
   - 任一步骤异常：回滚 Room 事务；若媒体已激活则删新目录（或恢复备份目录）；未到 committed 的 journal 在下次启动时按 phase 自动回滚（preparing/applying 中未 committed 一律恢复导入前备份）或继续收尾（已 committed 只清 journal）；
   - 用户手动“撤销本次迁移”（验收前）可用目标备份恢复；超过保留期或用户确认后归档备份。
9. **并发与进程**：导入期间阻止普通业务写入（类似 Stage 15 `restoreWriteLock`），前台服务/进度通知；进程被杀后依靠 journal 恢复；禁止与 App 内正常保存并发写同一表。

### 2.7 阶段 6：导入后完整性验证（验收）

#### 2.7.1 自动对账（必须全部通过或 WARN 已解释）

| 验证项 | 规则 | 通过标准 |
|---|---|---|
| 表计数 | 每个实体源（经确认转换/去重后）数量 == 目标表行数 | 全等 |
| 记录分类 | records active/trash 分别源==目标；tags 数量/去重对照 | 全等 |
| 账本金额 | 逐笔交易 legacy_id 映射 → 比较 `amount` 与 `amount_cents`（HALF_UP）；分别汇总收入、支出、转账、各账户净额、各分类支出、各预算金额、周期模板金额 | 逐笔零差异；汇总零差异 |
| 引用完整性 | `PRAGMA foreign_key_check` 为空；应用层 orphans 查询（记录→媒体、任务→目标/阶段、账本→分类/账户、预算→分类、周期→分类/账户、打卡→目标） | 0 个未解释悬空引用 |
| 媒体完整性 | 所有被引用 original 存在、字节数/SHA-256 与包清单一致；每张 original 可打开/解码抽检；背景图存在且可打开；缩略图可缺并可重建；`legacy_id` 唯一；目标媒体总数/字节 == 计划数 | 全等；0 个原图缺失（除非用户确认缺失清单） |
| 目标/任务 | goals/stages/checkins/history 数量；stages 顺序保留；`linkedActions` 有效引用；goal 自动进度抽检与旧版口径一致 | 计数/顺序全等；抽检一致 |
| 专注 | focusSessions 数量、`SUM(sec)`、按 mode 分布、distractions 合计 | 全等 |
| 人生节点 | 数量、字段逐条（title/date/desc/createdAt） | 全等 |
| 每日回顾 | daily_review 数量（含 trash）；每条的 raw_text 与源逐字一致（SHA-256 或字符串等值）；结构化字段解析结果一致 | raw_text 100% 一致 |
| AI 数据 | aiMemory 数量/文本；aiHistory 合并后条数 == 源+overlay-重复-error-截断（报告可解释）；aiCost 条数/金额；pending_usage 补记条数；无 error 混入对话 | 报告等式成立；金额逐条一致 |
| 设置 | 迁移后的 preferences 与源 settings 规范化 JSON 比对（剔除 aiKey/重置项）；`aiReadScopes` 实际语义抽样（用已知 scope 检查开/关） | 差异 0 或逐项用户确认 |
| 使用统计 | `usage_daily` 行数、`SUM(foreground_ms)`、in+转出…、包名/日期集合、`enter_count=-1` 数量一致；最早/最晚 day 一致 | 全等 |
| 提醒计划 | 新计算提醒数量/内容/触发时间与规则对照（非直接比旧 plan_json）；重启/权限流程 checklist | 规则一致 |
| 幂等 | 同一迁移包再次执行导入（Dry-run 或测试库）→ 新增 0 条、无重复 | 通过 |
| 隐私扫描 | 目标 DB/prefs/媒体/日志中无 `aiKey` 明文、无 `cike_secure` 密文、无 `context` 字段内容、迁移报告不泄露密钥 | 通过 |
| 清空测试（Stage 16 自身） | 测试设备验证“清空数据”清空全部 Room 表、媒体、DataStore/prefs、Keystore、journal、staging、提醒 | 通过 |

#### 2.7.2 用户抽样验收（人）

- 首页时间层/今日行动/背景显示正常；
- 清单：查看若干长期/短期目标、阶段、习惯打卡、任务顺延；
- 专注：历史列表、总时长显示；
- 记账：账户余额、交易流水、预算、周期模板；随机 3–5 笔金额核对；
- 记录：随机 3–5 条含照片记录，点开原图清晰度正确；回收站可恢复/永久删除；每日回顾历史与旧版对照；
- 人生节点列表；
- AI：记忆条数、历史最近对话可读、成本统计、Key 重输后发一条测试消息；权限默认（读取关）；
- 设置：主题/动效/生日/提醒时间/每日回顾/背景/宠物参数；
- 手机使用（若迁移）：今日/最近应用时长与旧版差异说明（系统数据随时间自然变化，仅对静态迁移日核对）；
- 桌面伙伴（Stage 16 实现后）：宠物设置生效、悬浮窗位置可拖动不越界。

### 2.8 阶段 7：切换与收尾

1. 验收通过后向用户展示“迁移完成报告”（含全部 I/W 与用户确认项、空间/媒体/各项计数、后续注意事项）。
2. **不自动卸载/清空 Stage 15**；提示用户继续保留旧应用与原导出包至少观察期（建议 7 天）；
3. 关闭旧 Stage 15 提醒（用户自行在旧应用关闭或卸载后由其消失），避免双提醒；
4. 提醒用户删除外部迁移包/旧导出文件（尤其明文包）；对旧 `protection_backups` 清理由用户自行决定；
5. 记录 `migration_imports` 批次；若用户发现异常，在保留期内可用备份或旧 Stage 15 重新导出重试。

---

## 3. 字段映射转换表（Stage 15 → Stage 16 Room）

### 3.0 通用转换规则

| 类别 | Stage 15 形式 | Stage 16 目标 | 规则/陷阱 |
|---|---|---|---|
| 实体主键 | `uid()` 字符串（`[A-Za-z0-9_\-:.]` ≤120） | 各表 `id TEXT PRIMARY KEY`（新 UUID/ULID）+ `legacy_source TEXT DEFAULT 'stage15'`、`legacy_id TEXT`（唯一索引 `(legacy_source, legacy_id)`） | 跨实体 `id_map(source_type, legacy_id, new_id, entity_type)`；共享媒体按 `legacy_id` 唯一映射；无 id 对象用稳定内容指纹（sha256 规范化 JSON）作 `legacy_id` |
| 毫秒时间戳 | JS number ms | `Long` epochMs（或 Room TypeConverter 转 `Instant`） | 保留原值；不乘/除 1000；对异常（0/负数/超范围）报 W；新增 `created_at/updated_at` 按源字段缺失语义保留（不要 indiscriminately 用当前时间覆盖，缺失记录在报告） |
| 本地日期 | 字符串 `YYYY-MM-DD` | `String`（推荐保留原字符串 + 可选 epochDay 列索引/展示） | 不按新设备时区重解析重算；`eventAt`/`at` 需要派生本地日时使用 `exportedTimezone`；非法日期清洗前后差值报告 |
| 本地时间 | `HH:mm` | `String`（或 `LocalTime` 字段） | 原样保留；不转 UTC |
| 月份 | `YYYY-MM` | `String`（YearMonth） | 原样；周期记账仅 1–28 日 |
| 金额 | JS Number 元（浮点） | `amount_cents INTEGER NOT NULL` + `currency TEXT NOT NULL DEFAULT 'CNY'` | `cents = BigDecimal.valueOf(double).setScale(2, HALF_UP).movePointRight(2).longValueExact()` 级别精度（具体实现待编码阶段定）；逐笔 diff 记录；禁止直接 `(long)(amount*100)` 截断 |
| 枚举 | 字符串（大小写固定） | enum / 受约束 TEXT + CHECK | 未知值不静默降级：进 issues，由用户决定映射或默认；默认值规则与 Stage 15 一致并记录 |
| 布尔 | JS bool | Bool（SQLite INTEGER 0/1） | 缺失时按清洗默认并记 W |
| 未知/多余字段 | `settings` 或实体对象内 | `legacy_extra_json TEXT`（实体级）+ preferences 的 `legacy_settings_json` | 不丢弃未知 JSON 字段；报告清单；后续版本可解析 |
| 软删除 | `records.deletedAt` | `records.deleted_at INTEGER NULL`（非 0 转值，0/null→NULL） | 仅 records；Stage 16 保留回收站语义；统计过滤 `deleted_at IS NULL` |
| 共享媒体 | `photoId` 多记录/背景引用同一原图 ID | `media_assets(id, legacy_id, role, path, mime, bytes, sha256, width, height, created_at)`；引用保留共享 | 一 legacy 原图只建一条 `role='original'`；缩略图单独资产或同表 `role='thumbnail', parent_id`；不重复复制文件 |

### 3.1 `settings` → `preferences`（或 typed Settings 表）

| 源字段 | 目标 | 值/约束 | 说明 |
|---|---|---|---|
| `birthDate` | `pref.birth_date` | `YYYY-MM-DD` 本地日期 | 保留；校验合法 |
| `lifeExpectancy` | `pref.life_expectancy` | Int 1–150 | clamp 差异报告 |
| `theme` | `pref.theme` | `system|light|dark` | 未知→`system` 并 W |
| `bgId` | `pref.bg_media_id` | 映射到 media_assets.id（role=background/original） | 缺失→null 并 W；背景图存在性验证 |
| `aiKey` | **不迁移** | — | 强制剥离；Key 由用户重输至 Stage 16 Keystore |
| `aiBaseUrl`、`aiModel`、`aiModelStrong`、`aiProxy` | `pref.ai_base_url/ai_model/ai_model_strong/ai_proxy` | 字符串/URL 校验（仅 http/https） | 保留；视为敏感配置可清除 |
| `favoriteQuotes` | 独立表 `favorite_quotes(position, text)` 或 JSON 列 | ≤200，单条≤500 | 保留顺序（若有语义） |
| `splashFrequency` | `pref.splash_frequency` | daily/always/6h/off | 未知→daily W |
| `showRemaining`、`showUsefulRatio`、`awayReminder` | 同名 bool prefs | bool | 直接 |
| `dailyReviewTime`、`dailyReviewEnabled` | `pref.daily_review_time/enabled` | `HH:mm` / bool | 提醒重建源 |
| `lastReviewPromptDate` | `pref.last_review_prompt_date` | 日期/空 | 建议策略：保留值并说明，或按用户选择清零；不能导致漏提醒无感知 |
| `autoPauseFocus`、`ambientType`、`fxFocusAmbient` | prefs | 原值/枚举校验 | 直接 |
| `timeGranularity`、`motionLevel`、`fxBackground`、`fxGlass`、`fxHaptic`、`fxDataAnim`、`fxOverlayAnim` | prefs | 枚举/bool | 直接；差异报告 |
| `pet.*`（8 字段） | `pref.pet_*` 或 `whale_settings` 表列（autoCollapse, collapseSeconds, hidePercent, defaultDock, opacity, size, animStrength, animMode） | 范围校验与原默认 | 直接；保留约束 |
| `nativeReminders.*`（4 项） | `pref.reminder_tasks/goals/life/focus` | bool | 提醒重建源；不搬旧 plan |
| `aiReadScopes` | 独立表 `ai_permissions(scope_type='read', scope_id, granted)` | 逐项显式化：**只把值为 `true` 的项标 granted=true；空对象=全关**（以 `aiScopeOn` 代码为准，非注释） | 隐私关键；报告生效权限项 |
| `aiWriteScopes` | 同表 `scope_type='write'` | 值 `false` 为拒绝；缺失/空=全开（按旧语义）；迁移时全部显式列出（默认开/关按旧值） | 建议 Stage 16 文案明确 |
| `aiRequireConfirm`、`aiAllowHistory` | prefs bool | 保留；`aiRequireConfirm` 建议默认 true | `aiAllowHistory` 默认 false 保持不变 |
| `aiRemoteNoticeAccepted` | `pref.ai_remote_notice_accepted`（Stage 16 自己的版本字段） | **建议重置为 false**，让用户对新应用重新确认远程传输说明；旧值记录到报告 | 隐私合规优先；不直接沿用旧同意 |
| `usdToCny` | `pref.usd_to_cny` | Double 0.01–99 | 用于 pending_usage 折算（用旧值）与后续 |
| `aiPriceTable` | `pref.ai_price_table_json` | 原对象 JSON | 无 UI 的隐藏配置；保留并报告 |
| 未知/其他旧设置 | `pref.legacy_settings_json` + 报告 | JSON | 不丢 |

### 3.2 `records` → `records` + `record_tags`

| 源字段 | 目标表.列 | 转换规则 | 备注 |
|---|---|---|---|
| `id` | `records.id`(新) + `legacy_id='rec:'+id` | id_map | 保留原值到 legacy_id |
| `text` | `records.text` | 原文保留（UTF-8 完整；不截断；若超 Stage 16 限制需先扩限/确认，不可静默截） | 每日回顾也存 raw_text |
| `eventAt` | `records.event_at_ms` | Long 原值 | 排序/年份/回顾日期依据 |
| `createdAt` | `records.created_at_ms` | Long | 缺失报 W |
| `tags[]` | `record_tags(record_id, tag, position?)` | 去空、去重（保留首次顺序可选）；每标签原字符串保留（大小写不强行改） | 报告去重数 |
| `fav` | `records.is_fav` | Bool | — |
| `photoId` | `records.photo_media_id` | 通过 media map 解析为 `media_assets.id`；null→null | 原图存在性校验；共享保留 |
| `kind` | `records.kind` | `quick` / `daily_review`；未知→quick + W | CHECK 约束 |
| `deletedAt` | `records.deleted_at_ms` | 0/null→NULL，其余 Long | 回收站保留 |
| （新增派生） | `records.source` | `'stage15'`；`created_by` 可选 `'user'/'ai'`（旧无来源证据则 null，不臆测） | 便于溯源 |
| （每日回顾） | `daily_reviews`（可选独立表/1:1 扩展） | `record_id`, `review_date`(LocalDate from eventAt/exportedTimezone), `thing`, `feel`, `change`, `parse_ok` bool | **`records.text` 永远保留 raw_text**；解析失败字段 null + issues |
| 无 `updatedAt` | — | 不伪造；`updated_at_ms NULL` 或等于 created 需在规范中明确（建议 NULL 表示未知） | 避免误导 |

`record_draft`（`extras.recordDraft`）：可选迁入 `drafts(kind='record', text, updated_at=exportedAt)`；默认不自动恢复为输入框内容，仅在记录页显示“检测到旧版草稿”；若为空/空白不迁。

### 3.3 `goals` → `goals` + `goal_stages` + `goal_checkins` + `goal_history`

| 源字段 | 目标 | 规则 |
|---|---|---|
| `id,title,kind,horizon,status,commitment,progress,progressManual,note,dueDate,recurrence,createdAt,updatedAt` | `goals` 同义列 | `kind:'daily'` 旧值：Stage 16 建议按旧版语义确认/转 `habit`（与 Stage 15 清洗一致）并在报告列原值；`status` 枚举校验；`dueDate` 可空字符串→NULL；`recurrence` NULL/字符串；`progress 0–100`；`note` 原样；`created_at_ms/updated_at_ms` |
| `stages[]`（含顺序） | `goal_stages(goal_id, legacy_stage_id, title, is_done, position, created?)` | 新主键 + `legacy_stage_id`；**`position` 保留数组顺序**；`linkedActions` 经 id_map 解析为 `stage_linked_actions(stage_id, task_id)`，不存在/重复的清理并 W |
| `checkins[].date` | `goal_checkins(goal_id, date)` UNIQUE(goal_id,date) | 按日期去重（保留一条）并报告重复数；非法日期过滤并 W |
| `history[{at,text}]` | `goal_history(goal_id, at_ms, text, position)` | 保留原顺序（数组通常新→旧；`position` 记录数组索引）；不截断已有条数 |
| `stages[].linkedActions[]` | `stage_linked_actions` | 引用存在性过滤；与 `actions.stageId` 若不一致列 W 供审计，不互相改写源事实（可选以 actions 为准报 diff） |

### 3.4 `actions` → `tasks`

| 源字段 | 目标列 | 规则/备注 |
|---|---|---|
| `id` | `tasks.id` 新 + `legacy_id='act:'+id` | id_map |
| `title` | `tasks.title` | 原文（不截断；超长按 Stage 16 新限制确认） |
| `date` | `tasks.date` | 本地日期字符串；合法原样；非法日期保留原值到 `legacy_extra_json` 并 W（不静默改成今天） |
| `status` | `tasks.status` | `pending/done/dropped` CHECK |
| `postponedTo` | `tasks.postponed_to` | 日期/空→NULL |
| `goalId` | `tasks.goal_id`（FK→goals.id） | 经 id_map；不存在→NULL + W |
| `stageId` | `tasks.stage_id`（FK→goal_stages.id） | 经 id_map；若不属于该 goal 或不存在→NULL + W |
| `commitment` | `tasks.is_commitment` | Bool |
| `createdAt` | `tasks.created_at_ms` | Long；无 updated → NULL |
| `stage_linked_actions` | 反向关系 | 见 §3.3；不做破坏性覆盖 |

### 3.5 `focusSessions` + `cike_focus_state` → `focus_sessions` + `focus_draft`

| 源 | 目标 | 规则 |
|---|---|---|
| `focusSessions[].id/at/mode/sec/distractions/feeling` | `focus_sessions(id, legacy_id, at_ms, mode, actual_sec, distractions, feeling, created?)` | `sec` 直接迁为 `actual_sec`（语义为实际用时）；mode 枚举；feeling 可空；`at` 结束时间；无 start_at 不臆造（可由 at - sec*1000 作为可选派生，但不作为事实列或标 estimated） |
| `cike_focus_state` / extras.focus | `focus_draft`（单行）或丢弃 | 默认**不自动续跑**：若存在 `running/paused`，Dry-run 提示用户选择：① 丢弃（默认）；② 转一条未结束草稿（Stage 16 需支持）；③ 按原 `remainingSec/durationSec/mode` 重新开始（`endsAt` 必须重置为当前时间+remaining）。`endsAt` 旧绝对值**绝不直接写入活跃计时**。distractions 仅随选项②保留（迁移报告记录） |

### 3.6 `lifeNodes` → `life_nodes`

| 源 | 目标 | 规则 |
|---|---|---|
| `id,title,date,desc,createdAt` | `life_nodes(id, legacy_id, title, date, description, created_at_ms)` | `date` 原样；非法日期保留 raw + W；`desc` 可空字符串；无 updated |

### 3.7 `ledger.*` → 5 张账本表

| 源 | 目标表.列 | 规则/约束 |
|---|---|---|
| accounts `{id,name,type,initialBalance,archived}` | `ledger_accounts(id, legacy_id, name, type, initial_balance_cents, archived, created?)` | type 8 枚举校验（未知→other+W）；金额→分；name 原文；archived bool |
| categories `{id,name,type,icon}` | `ledger_categories(id, legacy_id, name, type, icon)` | type income/expense；同名保留（不同 id）；icon 原字符串 |
| transactions `{id,type,amount,categoryId,accountId,toAccountId,date,time,note,createdAt,updatedAt}` | `ledger_transactions(id, legacy_id, type, amount_cents, currency='CNY', category_id nullable FK, account_id FK, to_account_id nullable FK, date, time, note, created_at_ms, updated_at_ms)` | ① type 枚举；② amount>0 且转分逐笔校验；③ **转账**：to_account_id 必填、≠account_id、category_id 置 NULL（若旧有值报告）；**非转账**：to_account_id 强制 NULL（旧有值报告）；④ 分类/账户按 id_map 解析（缺失策略见下）；⑤ `date` 合法原样，非法 W；`time` HH:mm |
| budgets `{id,categoryId,amount}` | `ledger_budgets(id, legacy_id, category_id nullable, amount_cents)` | 唯一约束：`category_id` 唯一（NULL 总预算仅允许 1 条，可用部分唯一索引 `WHERE category_id IS NOT NULL` + `budgets_scope` 列或应用层+部分唯一索引 `CREATE UNIQUE INDEX ... ON ledger_budgets((category_id IS NULL)) WHERE ...` 设计，具体采用 `scope TEXT ('total'|'category')` + UNIQUE(scope, category_id) 最清晰）；金额分；缺失分类按策略 |
| recurring `{id,title,amount,dayOfMonth,categoryId,accountId,lastExecutedMonth}` | `ledger_recurring(id, legacy_id, title, amount_cents, day_of_month CHECK 1..28, category_id FK, account_id FK, last_executed_month nullable)` | 保留 `last_executed_month` 防同月重复；校验分类 type=expense（不符 W，保留原值/阻断？建议保留并不让 Stage 16 自动执行，提示修复）；账户可归档则 Stage 16 执行时按旧规则阻止并提示；越界 day 列 F/W |

**引用缺失策略（需用户确认后执行）**：  
- `categoryId` 不存在或为 `''`：视为未分类 NULL 并 W；`accountId`/`toAccountId` 不存在：建议创建 `legacy_unknown_account`（name “旧版未知账户（待核对）”，type `other`）关联并在报告列出受影响交易，避免重建“假余额”；用户也可选择放弃这些交易（不推荐）。`budgets` 引用缺失 → 丢弃预算项并 W；`recurring` 引用缺失 → 保留模板但禁用/标记 `needs_repair=1` 并提示用户修复（不自动执行）。

### 3.8 AI 数据 → `ai_*` 表

| 源 | 目标 | 规则 |
|---|---|---|
| `aiMemory[{id,text,createdAt}]` | `ai_memories(id, legacy_id, text, created_at_ms)` | 原文；顺序可按 createdAt 或保留数组顺序 position；不静默截断 |
| `state.aiHistory[{role,content,at}]` | `ai_messages`（Stage 16 建议表）`id, legacy_id/hash, role, content, at_ms, source, thread_id='default'` | role `user`/`bot` → `user`/`assistant`；按 at 升序入库/展示降序；**合并** `ai_overlay.messages`：role assistant→assistant、user→user、error 隔离到 `ai_overlay_errors` 或丢弃并计数；去重键 `(at_ms, normalized_role, content)`（content 保持原文，不截 4000；注意旧 `pullAiOverlayHistory` 曾截 4000 只影响已同步进 state 的内容，原始 overlay 消息可达 12000——合并优先保留更长原文并对同 at/role 前缀相同者人工报告）；`config.recentHistory` 不导入。**不应用 100 条截断**（Stage 16 自行设计上限/归档）；报告各来源数量/去重/冲突/最终数 |
| `aiCost[{at,model,inputTokens,outputTokens,costUsd,cost,usdRate,priceInput,priceOutput,estimated,unknown,source?}]` | `ai_cost_entries(id, legacy_id/hash, at_ms, model, input_tokens, output_tokens, cost_usd, cost_cny, usd_rate, price_input, price_output, estimated, unknown, source)` | 无 id：指纹 `sha256(at|model|inputTokens|outputTokens|costUsd|cost|source|...)` 作 legacy 指纹；可空金额保持 NULL（不填 0 伪造）；保留 `estimated/unknown` 双标记；`cost` 命名映射 `cost_cny`；不改旧数值；若 `pending_usage` 有记录：按旧 `modelPrice` 表 + 迁移时 settings `usdToCny/aiPriceTable` 计算，写入 source=`overlay_recovered`（或 `overlay`），去重键 `(source='overlay', at, model, inputTokens, outputTokens)` 与旧 `pullAiOverlayUsage` 一致；报告每条补记/跳过 |
| `settings.ai*` | preferences / `ai_permissions` | 见 §3.1；`aiKey` 不迁；不迁 `context`；不迁 `recentHistory` |
| `cike_ai_overlay.config` | 仅 `overlayAnim` 可映射到偏好（可选）；baseUrl/model/strong/proxy 以 settings 为准（config 为镜像，若两者不一致以 settings 为准并报告） | pet 参数以 settings.pet 为准；context/recentHistory 丢弃 |
| `cike_ai_overlay_window` | `overlay_layout`（可选）或丢弃 | 建议默认丢弃屏幕相关坐标，保留 `defaultDock`（已在 settings.pet）；如迁移需按新屏幕尺寸/密度夹紧到可见安全区；报告 |
| `cike_ai_overlay_runtime` | 不迁移 | 诊断/运行意图丢弃 |
| `cike_overlay_account_draft_v1` | 不迁移 | 10 分钟临时草稿，过期无意义 |

### 3.9 手机使用 → `usage_daily` + `usage_sync_state`

| 源 | 目标表.列 | 规则 |
|---|---|---|
| `usage_daily(package_name, day, foreground_ms, enter_count, last_time_used, updated_at)` | `usage_daily(package_name, day, foreground_ms, enter_count, last_time_used, updated_at, PRIMARY KEY(package_name, day))` | 逐列原样类型；`enter_count=-1` 保留为“未知”；`day` 原字符串不重算；`last_time_used` 可空；`updated_at` Long；upsert 幂等；报告行数/合计/包数/日期范围；不在此表存应用显示名（运行时 PackageManager 解析） |
| `cike_usage_prefs.last_refresh/last_range` | `usage_sync_state`（可选） | 非核心；迁移可为 Stage 16 首次增量刷新提供边界，或重置为新权限授予后首次采集（推荐重置并说明；避免把旧 refresh 当新应用已刷新导致不采集）——策略在实施前确认 |
| `cike_root_read` | 不迁移（默认）；或 `root_snapshots` 仅作只读诊断单条（需用户勾选） | 默认丢弃；若保留需告警敏感并允许单独清除 |
| `cike_native_reminders` | 不迁移原始值 | 只读参考；提醒重建（见 §3.10） |

### 3.10 提醒/设置类原生 → Stage 16 新机制

| 源 | 目标 | 规则 |
|---|---|---|
| `settings.nativeReminders{tasks,goals,life,focus}` + `dailyReviewEnabled/Time` + 业务日期 | Stage 16 统一 `ReminderScheduler`/WorkManager/AlarmManager（按平台规范） | **从迁移后数据重建**，不恢复旧 `plan_json/plan_ids/focus_at`；计划生成规则需逐项对照旧 `ReminderScheduler.kt`（如任务/目标在到期日的提醒时刻、人生节点提前/当天、专注结束时间、每日回顾每日 HH:mm）；报告预览生成数量与下一触发时间；迁移后首次启动引导 `POST_NOTIFICATIONS` 权限；`RECEIVE_BOOT_COMPLETED` 重建；不在导入后台偷偷排大量闹钟需用户确认 |
| `cike_root_read.enabled/state/...` | 不迁移；Stage 16 重新检测能力 | 不保留旧 root 状态；重新引导（若该功能仍存在） |
| `settings.errorLog`（extras） | 默认不迁；可选 `diagnostics_log`（脱敏） | 默认不迁并提示旧错误日志可留在旧应用；用户坚持则仅脱敏摘要（URL/路径/Key 清洗），不入业务库 |

### 3.11 鲸鱼娘桌面伙伴

| 源 | 目标 | 规则 |
|---|---|---|
| `settings.pet.*`（8 参数） | `whale_preferences`（或 Room preferences 列） | 直接迁移+范围校验；`defaultDock` 保留 |
| `cike_ai_overlay_window`（dock/collapsed/bubble_x/bubble_y/pet_dock） | 可选 `overlay_layout` | **默认不迁移坐标**（跨机构/分辨率可能越界）；若迁移需按当前屏幕宽高/密度 clamp 并默认收起/collapsed=true；`pet_dock` 以 settings.pet.defaultDock 为准忽略旧副本不一致 |
| `cike_ai_overlay.config.pet` | 忽略（派生副本） | 以 settings.pet 迁移结果同步写入新应用配置 |
| 资源 `whale_*.png`、`whale_idle_preview.png`、`WhaleCharacterView` 映射 | Stage 16 打包同名/等价资源与新 View | 非用户数据；迁移清单列为“资源复刻任务”，验收比对表情映射（idle/happy/shy/angry/aggrieved/working/thinking/peek/peek_left 等） |
| 运行时 `setPetAiState` | 不迁 | 进程启动默认 idle |

### 3.12 精确映射表（source → target）汇总一览

| 源容器/集合 | 目标 Room 表（建议） | 备注 |
|---|---|---|
| `state.settings`（36 字段候选） | `preferences` + `favorite_quotes` + `ai_permissions` | 剔除 `aiKey`；重置 `aiRemoteNoticeAccepted`；保留 `aiPriceTable` 到 JSON |
| `state.records` | `records` + `record_tags` + `daily_reviews`（可选） | 保留 trash + raw_text |
| `state.goals` | `goals` + `goal_stages` + `goal_checkins` + `goal_history` + `stage_linked_actions` | stages position 保留 |
| `state.actions` | `tasks` | 引用清洗报告 |
| `state.focusSessions` | `focus_sessions` | `sec`→actual_sec |
| `cike_focus_state` | `focus_drafts`（可选/默认丢弃） | 不自动续跑 |
| `state.lifeNodes` | `life_nodes` | — |
| `state.ledger.*` | `ledger_accounts` / `ledger_categories` / `ledger_transactions` / `ledger_budgets` / `ledger_recurring` | 元→分；唯一/外键 |
| `state.aiMemory` | `ai_memories` | — |
| `state.aiHistory` + `cike_ai_overlay.messages` | `ai_messages` (+`ai_overlay_errors` 可选) | 合并去重、保留原文、不截 100 |
| `state.aiCost` + `cike_ai_overlay.pending_usage` | `ai_cost_entries` | 无 id 用指纹；补记 source=overlay |
| `cike_overlay_account_draft_v1` | 不迁移 | 临时草稿 |
| `cike_usage.db:usage_daily` | `usage_daily` | 可选；包名高敏 |
| `cike_usage_prefs` | 不迁/可重置（`usage_sync_state`） | 避免阻断新采集 |
| `cike_root_read` | 不迁移（默认） | 动态、高敏 |
| `cike_native_reminders` | 不直接迁；`reminder_plans` 重建 | 重新计算 |
| `cike_ai_overlay.config.context/recentHistory` | 不迁移 | 可重建/含敏感 |
| `cike_ai_overlay_window` | 不迁移（默认）/ clamp 后 `overlay_layout` | 屏幕相关 |
| `cike_ai_overlay_runtime` | 不迁移 | 运行态 |
| `cike_secure` + Keystore | **绝不迁移** | 用户重输 Key |
| `files` 原图 | `media_assets` + `files/media/original/` | 预留原始字节；sha256；role |
| `files` 缩略图 | `media_assets(role='thumbnail')` 或重建 | 派生缓存 |
| `restoreJournal` | 不迁移 | 仅报告残留 |
| `protection_backups/*.zip` | 不导入业务库 | 旧快照；清单仅参考 |
| `cike_web_v1/v2`、`cike_record_draft`、`cike_error_log`、`cike_last_splash`、`cike_onboarded_v1` | 不直接作为业务表；draft/onboard 可选 `app_misc_state` | 旧键仅报告；draft 可选；errorLog 默认不迁 |

---

## 4. Stage 16 Room 数据层建议（仅结构设计，不写代码）

### 4.1 数据库与存储布局

| 组件 | 建议 | 理由 |
|---|---|---|
| 数据库 | Room + SQLite（单个 `cike.db`，schema 版本从 1 起，使用 Room Migration 管理） | 原生查询/事务/外键；替换 WebView localStorage+IndexedDB |
| 媒体目录 | `filesDir/media/original/<uuid>.<ext>`、`filesDir/media/thumbnails/<uuid>.jpg`（相对路径入库） | 避免缓存被清；备份/迁移路径稳定 |
| 偏好 | Room `preferences` 表或 DataStore（若需要异步键值）；建议 **Room preferences 表 + 可选 DataStore 仅放非业务小标志**，保持一库可事务备份/校验 | 迁移/清空/校验集中；是否需要 DataStore 由实施决定，但审计报告需如实描述 |
| 导入/映射元数据 | `migration_imports`、`migration_id_map`、`migration_issues`、`legacy_extra` 列 | 幂等/追溯/重放 |
| 事务日志/回退 | app 私有 `import_journal`（Room 表或文件）+ `migration_backups/<ts>/` 快照 | 进程被杀可恢复；不依赖 Xposed/云 |
| 敏感 Key | Android Keystore（新别名，如 `cike.stage16.ai.key`）+ 加密存储密文；不存 Room 明文 | 与旧 Key 隔离；符合安全预期 |
| 数据库备份策略 | 遵循 `allowBackup=false` / 数据提取规则排除；用户主动导出用显式加密迁移包 | 延续 Stage 15 隐私基线，不把云备份变成盲区 |

### 4.2 表结构草案（列语义，不含 DDL 代码）

| 表 | 主键 | 关键列 | 唯一/索引/外键 | 迁移要点 |
|---|---|---|---|---|
| `preferences` | `key TEXT PK` | `value TEXT`（JSON/原始标量）、`updated_at_ms` | — | 存设置；`legacy_settings_json` 单独 key 或表 |
| `favorite_quotes` | `id INTEGER PK AUTOINCREMENT` | `position INT, text TEXT` | UNIQUE(position) | 保留收藏顺序 |
| `ai_permissions` | `(scope_type, scope_id)` | `granted INT` | PK | 显式读写权限 |
| `media_assets` | `id TEXT PK`（新 UUID） | `legacy_source, legacy_id, role, relative_path, mime, bytes, sha256, width, height, parent_id, created_at_ms` | UNIQUE(legacy_source, legacy_id)+索引(path)/sha256 | 原图/缩略图；不存 thumb 作 original |
| `records` | `id TEXT PK` | `legacy_source, legacy_id, text, event_at_ms, created_at_ms, is_fav, kind, photo_media_id, deleted_at_ms, created_by` | UNIQUE(legacy_source, legacy_id)；索引(deleted_at_ms),(event_at_ms),(kind)；FK photo_media_id→media_assets | raw_text 永远保留 |
| `record_tags` | `(record_id, tag)` | `position INT` | PK(record_id, tag)；FK record_id CASCADE | 去重 |
| `daily_reviews` | `record_id TEXT PK`（1:1） | `review_date, thing, feel, change, parse_ok, parser_version` | 索引(review_date) | 解析失败 null+issues；可多条同日不设唯一（或另设 active 唯一由应用保证） |
| `goals` | `id TEXT PK` | `legacy_id, title, kind, horizon, status, commitment, progress, progress_manual, note, due_date, recurrence, created_at_ms, updated_at_ms` | UNIQUE(legacy_source, legacy_id)；索引(status),(kind) | 旧 daily 报告 |
| `goal_stages` | `id TEXT PK` | `goal_id, legacy_id, title, is_done, position` | FK goal_id CASCADE；UNIQUE(goal_id,position)? | 保留数组顺序 |
| `stage_linked_actions` | `(stage_id, task_id)` | — | PK；FK stage_id CASCADE, task_id 置空/级联删除策略应用层 | 清理悬空 |
| `goal_checkins` | `(goal_id, date)` | — | PK；FK goal_id CASCADE | 去重 |
| `goal_history` | `id INTEGER PK` | `goal_id, at_ms, text, position` | FK goal_id CASCADE；索引(goal_id, at_ms) | 保留旧顺序；不截 |
| `tasks` | `id TEXT PK` | `legacy_id, title, date, status, postponed_to, goal_id, stage_id, commitment, created_at_ms` | UNIQUE(legacy_source, legacy_id)；FK goal/stage NULL on delete set null（确保 stage 属于 goal 的应用校验）；索引(date),(status) | 引用修复报告 |
| `focus_sessions` | `id TEXT PK` | `legacy_id, at_ms, mode, actual_sec, distractions, feeling` | UNIQUE(legacy_source, legacy_id)；索引(at_ms) | sec 实际用时；<60 历史不补造 |
| `focus_drafts` | `id INTEGER PK CHECK(id=1)` | `mode,duration_sec,remaining_sec,distractions,updated_at_ms` | 单行 | 默认丢弃；仅用户选择保留时写入且不活跃 |
| `life_nodes` | `id TEXT PK` | `legacy_id,title,date,description,created_at_ms` | UNIQUE(legacy_source, legacy_id)；索引(date) | — |
| `ledger_accounts` | `id TEXT PK` | `legacy_id,name,type,initial_balance_cents,currency,archived` | UNIQUE(legacy_source, legacy_id) | 金额分；初始余额分 |
| `ledger_categories` | `id TEXT PK` | `legacy_id,name,type,icon` | UNIQUE(legacy_source, legacy_id)；索引(type) | 同名允许 |
| `ledger_transactions` | `id TEXT PK` | `legacy_id,type,amount_cents,currency,category_id,account_id,to_account_id,date,time,note,created_at_ms,updated_at_ms` | UNIQUE(legacy_source, legacy_id)；FK→category/account（restrict/set null 策略明确定义：建议 category ON DELETE SET NULL、account RESTRICT）、索引(date),(account_id),(category_id) | 逐笔金额转换校验 |
| `ledger_budgets` | `id TEXT PK` | `legacy_id,scope('total'|'category'),category_id,amount_cents` | UNIQUE(scope, category_id)（含 total 时 category_id=NULL 的多条 NULL 需用 scope 唯一约束或应用层；推荐 `UNIQUE(scope, category_id)` 对 total 使用固定 sentinel `category_id=''` 或存 `total` 行单独表，设计需实现时冻结）；FK category | 唯一约束明确 |
| `ledger_recurring` | `id TEXT PK` | `legacy_id,title,amount_cents,day_of_month,category_id,account_id,last_executed_month,needs_repair` | UNIQUE(legacy_source, legacy_id)；CHECK day 1–28；FK | 保留 lastExecutedMonth；失效模板标记需修复不自动执行 |
| `ai_memories` | `id TEXT PK` | `legacy_id,text,created_at_ms,position` | UNIQUE(legacy_source, legacy_id) | — |
| `ai_messages` | `id TEXT PK` | `legacy_fingerprint,role,content,at_ms,source,thread_id` | UNIQUE(legacy_source, legacy_fingerprint)；索引(at_ms) | 合并 state+overlay；error 分离；不截 100 |
| `ai_cost_entries` | `id TEXT PK` | `legacy_fingerprint,at_ms,model,input_tokens,output_tokens,cost_usd,cost_cny,usd_rate,price_input,price_output,estimated,unknown,source` | UNIQUE(legacy_source, legacy_fingerprint)；索引(at_ms) | 无 id 用指纹；NULL 保持 NULL |
| `usage_daily` | `(package_name, day)` | `foreground_ms,enter_count,last_time_used,updated_at` | PK(package_name,day)；索引(day) | 原样；-1 保留 |
| `usage_sync_state` | `id INTEGER PK CHECK(id=1)` | `last_refresh_ms,last_range,updated_at_ms` | 单行 | 可重置以触发首次采集 |
| `overlay_layout`（可选） | `id INTEGER PK CHECK(id=1)` | `dock,collapsed,bubble_x,bubble_y`（按当前屏幕 clamp） | 单行 | 默认不迁 |
| `app_drafts`（可选） | `id TEXT PK` | `kind,text,updated_at_ms` | — | `cike_record_draft` 可选映射；过期草稿不自动回填 |
| `migration_imports` | `id INTEGER PK` | `package_id,package_sha256,mode,status,started_at,finished_at,source_version,mapper_version,report_json` | UNIQUE(package_sha256, mode, status success?) | 幂等防重复；审计留痕 |
| `migration_id_map` | `(source_type, legacy_id)` PK | `entity_type,new_id,import_id` | UNIQUE(source_type, legacy_id) | 实体/媒体旧 ID 映射 |
| `migration_issues` | `id INTEGER PK` | `import_id,severity,rule_code,source_type,legacy_id,field,old_summary,new_summary,user_confirmed` | 索引(import_id,severity) | 迁移报告明细持久化 |

> 注：`goals.horizon`、`kind`、`status` 等建议保留原始字段值并从清洗层升级约束；Stage 16 新增字段以 nullable 或默认值增量添加，不修改旧迁移语义。

---

## 5. 导入算法（逻辑步骤，不含代码）

### 5.1 幂等与去重策略

| 实体 | 幂等键 | 冲突处理（重复导入） |
|---|---|---|
| 所有有 id 实体 | `(legacy_source='stage15', entity_type, legacy_id)` | 已存在则默认跳过（不覆盖）；同一 `package_sha256` 且上次 success → Dry-run 直接提示“该包已导入（批次号/时间）”，默认不重复；用户显式“重新导入（替换模式）”需先确认备份与覆盖范围 |
| checkins | `(goal_id, date)` | 去重保留一条 |
| budgets | `(scope, category)` | 去重/冲突校验（Stage 15 校验已阻止重复，异常源按报告） |
| 无 id 对象（aiCost、aiHistory、pending_usage、checkins） | `sha256(规范化字段)` 指纹 | 已存在跳过，报告重复数 |
| 媒体 | `legacy_id`（原图/缩略图分别）+ `sha256` | 同 legacy_id 存在则跳过并比对 sha256；不同 legacy_id 同 sha256 视为重复内容但保留独立引用（或可选去重需产品决策；建议保留原资产记录避免引用重写风险） |
| drafts/misc | 无 | 不自动回填；可选存为 drafts 后去重 |

### 5.2 替换 vs 合并

- **首版强约束：仅支持“首次迁移（目标业务库为空）”与“整体替换（先自动生成 Stage 16 当前数据备份，并校验通过才继续）”**；与 Stage 15 `restoreBackup` 一致采用替换语义便于回退。
- 合并导入作为后续增强：需先完成逐实体冲突策略与 UI 预览；在未定义前不得开放开放式合并。
- 替换流程：自动备份 Stage 16 当前 Room 数据库 + 媒体清单哈希到 `migration_backups/<ts>/`；import_journal；事务内清空业务表并导入（或导入到新 DB 文件后原子替换，参考 Room 备份恢复模式）；成功后保留备份到用户验收结束。

### 5.3 导入伪流程（逻辑，不落代码）

1. 用户选择迁移包（或者从应用私有 staging 自动发现）→ 计算包哈希 → 若为加密包，验证口令/解密到临时流（内存/临时文件不落明文长存）。
2. 执行 V0–V8 F 级检查（哈希/结构/安全）→ 失败即停止、不写任何目标数据、报告原因。
3. 解包到 `import_staging/`（路径校验；媒体/JSON 分离）→ 执行 V9–V16 全部校验 → 生成 Dry-run 报告与用户确认页 → 用户确认（含 WARN 清单、放弃项、空间、模式）。
4. 写 `import_journal(preparing)`；自动备份 Stage 16 当前数据（若需替换/备份）；再次检查空间。
5. 流式复制并校验媒体到 `import_staging/media/`（记录每文件哈希/字节/尺寸）→ 全部匹配才进入下一步。
6. 映射转换（纯函数）→ 生成内存/暂存表记录 + `migration_issues`；Back-check（逐笔金额/计数/引用）→ 若有新的 F 级问题（映射后才发现）则回滚 staging，不写 live。
7. 开启 Room 事务（或构建临时 DB）→ 插入所有表与映射 → `foreign_key_check` + 事务内计数/金额对账 → 通过后提交；失败回滚并清理 staging。
8. 激活媒体目录（原子 rename 或按 batch 目录写入后切换 DB 引用）→ 更新 journal `committed` → 写 `migration_imports` 成功 + 报告 → 清理 staging/解密临时文件 → 保留包内 raw 解析副本于 `raw/`（应用私有）或按用户选择是否保留。
9. 启动阶段 6 自动验证 + 用户抽样页；任何自动验证失败 → 提示并允许一键回滚到目标备份（同时提示 Stage 15 原数据未动）。
10. 成功页：显示“保留旧 Stage 15 应用与原包直至观察期”“重输 API Key”“重新授权通知/使用统计权限”“旧提醒关闭”等提醒。

### 5.4 回滚矩阵

| 失败时机 | 回滚动作 | 用户可见 |
|---|---|---|
| 校验阶段（任何 F） | 无写入；删临时 staging；保留报告 | “未开始导入，原数据未变” |
| 媒体复制阶段 | 清理 staging 媒体；删除 journal 或标记 failed | 同上；原数据未变 |
| 映射/Back-check | 清理 staging/临时映射 | 同上 |
| Room 事务阶段 | Room 自动回滚事务；删 staging 媒体；目标库仍为导入前 | 同上 |
| 媒体激活后/提交前崩溃 | 启动时读 journal（未 committed）→ 用目标备份恢复 DB + 清理/恢复媒体目录 | 重启提示“上次导入中断，已恢复导入前状态” |
| 提交后自检失败 | 保留 committed 但提示可回滚 → 使用 `migration_backups/<ts>` 恢复数据库与媒体 | 用户确认恢复原 Stage 16 数据 |
| 用户验收前主观不满意 | 同上（用户手动回滚）；Stage 15 始终未动 | 可选恢复并保留迁移报告供排查 |

---

## 6. 验收标准（迁移完成定义 DoD）

1. **Dry-run 无未处理 F**；所有 W/I 已写入迁移报告并经用户确认；用户签署/确认放弃项（原生项、Key、context 等）。
2. **自动对账全部通过**：§2.7.1 表中除“人工抽样/可解释截断”外全部等式成立；计数、金额、媒体哈希、引用完整性的最终报告随应用保存可查。
3. **业务可用性**：12 模块（除明确不迁项）在 Stage 16 均可打开、展示、检索；新增/编辑/删除/回收站/统计正常；应用重启后持久化保持。
4. **媒体**：每条记录/背景引用的原图可读且清晰度正确；缩略图可重建；无照片指向不存在文件；`legacy_id` 无重复。
5. **安全**：迁移包/数据库/日志/prefs 无 API Key 明文或 `cike_secure` 密文；`context`/`errorLog` 不在迁移包；Stage 16 `allowBackup=false` / 数据提取规则通过安全检查；日志脱敏。
6. **幂等**：重复导入测试无重复数据（或按策略跳过并报告）；重复包哈希被识别。
7. **回滚**：各阶段故障注入后能恢复原 Stage 16 数据；Stage 15 全程未被修改（只读基线哈希一致）。
8. **资源**：满上限夹具（5 万 records、10 万 transactions、100k aiCost、>120MB 媒体）在目标设备不 OOM/ANR，空间预留提示准确。
9. **旧应用保留**：验收前未卸载/清空 Stage 15；验收完成页提供旧应用保留与旧提醒关闭指引；用户确认后收尾。
10. **文档与用户沟通**：提供迁移完成报告（含未迁移/重置/需重输项：API Key、`aiRemoteNoticeAccepted`、提醒重建、usage 是否迁移、布局重置、旧历史已截断说明）。

---

## 7. 安全与隐私设计要点（汇总）

1. **API Key 永不进入迁移包/日志/DB 明文**；`cike_secure`/Keystore 不读取不导出；Stage 16 新 alias 独立存储；用户输入时使用安全键盘/不回显，禁止剪贴板自动读取；报告/错误提示不含 Key 片段。
2. **`context` / `recentHistory` 不进包**（可由迁移后数据重新按新授权范围生成）；**Root snapshot 默认不迁**；`errorLog` 默认不迁或脱敏摘要。
3. **迁移包默认视为高敏文件**：优先写应用私有目录/通过加密包交换；若导出到 SAF，UI 显著警告“此包包含全部个人记录/账本/照片，请勿上传公共云或发给他人”；导入后提供删除包指引；Stage 16 保持加密（可选）与 `allowBackup=false`/排除规则。
4. **最小数据收集/网络**：Stage 16 不因迁移引入分析 SDK/云日志；AI 请求仅按用户授权范围、`aiAllowHistory=false` 默认携带无历史；`aiRemoteNoticeAccepted` 重置为 false 重新确认。
5. **权限透明**：使用统计需 `PACKAGE_USAGE_STATS` 重新引导并说明用途/仅本地；通知权限重新申请；悬浮窗权限重新申请（`SYSTEM_ALERT_WINDOW`）；不自动打开旧版 `desired=true` 的悬浮窗。
6. **清空与删除**：Stage 16 实现真正的全量清除（Room 业务表 + 媒体目录 + preferences/DataStore + Keystore 新别名 + import maps/backups/staging + 提醒取消），并把“清空”视为一等测试项（避免复制 Stage 15 的残留缺陷）。
7. **数据最小保留**：迁移包内 `raw/` 仅用于故障重放，验收后可让用户一键删除应用内 raw 副本；旧保护备份/旧导出文件由用户决定清理。
8. **敏感数据分类**：对账/报告/日志中账本、记录正文、AI 对话、应用使用包名摘要脱敏（ID/长度/哈希），完整正文只留在导入后的加密/本地库中。

---

## 8. 测试与演练计划（方案验收用，当前不写实现）

### 8.1 测试数据夹具（构造的合成数据，非真实用户）

| 夹具 | 目的 |
|---|---|
| F-EMPTY：空 state/空媒体 | 空数据迁移不报错；计数为 0 |
| F-BASIC：12 模块少量标准数据（含 3 张照片/1 背景/1 回收站记录/1 每日回顾/账本多类型） | 端到端正常路径 + 用户抽样 |
| F-LEGACY：含 v1/v2 残留键、`goals.kind='daily'`、缺 `horizon`、旧无 `aiRemoteNoticeAccepted`、有 `aiPriceTable`、`aiReadScopes` 各种组合 | 旧字段/权限语义/差异报告 |
| F-TRASH：records 含 active + 多条 trash（含共享 photoId、永久删后留孤立） | 软删除/共享/孤立统计 |
| F-DAILY：每日回顾含正常三段式、含多行输入、含前缀缺失、同日多条 active、含已删多条 | 原文保留/解析失败报告 |
| F-MONEY：0.1/0.29/19.99/0.005/大额/负数/NaN/超长小数/转账缺 toAccount/非转账带 toAccount | 元→分精度/异常报告/对账 |
| F-TIME：跨时区导出（如 Asia/Shanghai 与 America/New_York）、跨月/闰年/23:59/负数/超范围时间戳 | 日期/时区/统计边界 |
| F-MEDIA-EDGE：仅 thumb 无 original；original 无 thumb；非图片 Blob 伪装 photo；损坏 PHP/PNG；动图 GIF；透明 PNG；HEIC（若可）；超大图；孤立键；`restoreJournal` 残留 | 媒体校验/degraded/隔离/残留报告 |
| F-LARGE：5 万 records、10 万 transactions、100k aiCost、2000 aiMemory、大量 goals/actions、>120MB 媒体（合成重复图/大图） | 性能/内存/流式/超 120MB 路径 |
| F-OVERLAY：state.aiHistory 与 overlay.messages 重复/冲突/error/超长/超 30/超 100；pending_usage 多条含 usageKnown=false | 合并去重与成本补记 |
| F-USAGE：usage_daily 多包多天、enter_count=-1、最大日期边界、空表、大量行 | 原生补充导入/统计 |
| F-LEGACY-BACKUP：v4 JSON 备份、旧 v5 完整/不完整（failedMedia）、损坏 CRC/哈希、缺 media、重复 ID 冲突、非法路径条目 | 兼容与拒绝用例 |
| F-SECURITY：含明文 `aiKey`、含 `cike_secure` 字段、含 `context`、疑似 Key 长串在 errorLog、含路径穿越 ZIP | 安全扫描/拦截/脱敏 |
| F-CORRUPT：截断 ZIP、JSON 坏、manifest 计数不符、超大 JSON/zip bomb、重复 media legacy_id | 鲁棒性拒绝用例 |
| F-IDEMPOTENT：同一包导入两次、不同包含同 legacy_id | 幂等/冲突跳过 |

### 8.2 测试类型

- **Unit**：转换纯函数（金额/日期/映射/去重/合并/引用修复/报告生成）。
- **DB/Room**：Room migration、事务原子性、外键/唯一约束、批量插入性能。
- **Integration**：导入全流程 + 校验器 + journal 恢复（在 Room 测试/仪器测试中注入杀进程/磁盘满/异常）。
- **Golden 对照**：Stage 15 JS 计算口径（金额汇总/统计）预生成 golden 表，与 Stage 16 对账逐项比对。
- **安全测试**：包扫描、日志扫描（logcat/文件）、备份规则检查、不写外部存储检查、Key 不落盘检查。
- **性能**：F-LARGE 冷启动/导入耗时/峰值内存/低端机（minSdk 29）验证/电量。
- **用户验收**：真机（或与用户约定的设备）抽样核对；隐私与清空复测；旧应用保留/通知双发检查。

### 8.3 故障注入矩阵

| 注入点 | 期望 |
|---|---|
| 校验中随机失败 | 无写入，报告清晰 |
| 媒体写到一半磁盘满 | staging 清理/可重试；目标库未变 |
| DB 事务中杀进程 | 事务回滚；journal 恢复；重启后原 Stage 16 数据完整 |
| 媒体激活后/写 import 记录前杀进程 | 启动依据 journal 回滚或完成，保持一致 |
| 二次导入同一包 | 跳过/幂等，无重复 |
| 设备旋转/低内存杀后台 | 迁移任务状态可恢复或安全重来；无半数据 |
| 加密包错误口令/篡改 | 明确拒绝，不泄漏内部信息，不写盘 |

---

## 9. 分阶段实施路线（供后续任务，不在本轮执行）

| 步骤 | 内容 | 产出 | 前置授权/注意 |
|---|---|---|---|
| 16.0 | 本审计 + 方案评审（本轮） | 5 份交付物 | 只读；不写代码 |
| 16.1 | 真机只读盘点脚本/流程（或用户按指引只读查看） | `device-inventory.json` / 盘点报告 | 需用户授权访问设备/root 或应用内只读入口 |
| 16.2 | 迁移包规范冻结（`cike-migration` v1，含是否加密包格式） | 规范文档/验收用例 | 用户确认加密/范围/模式 |
| 16.3 | （可选）Stage 15 只读迁移导出入口 | 新 Stage 15 导出功能/说明 | **需用户明确授权**；不改业务数据、不删原文件；仅新增只读导出 |
| 16.4 | Stage 16 数据层（Room schema、媒体目录、新 Keystore、备份策略） | 空工程基础模块 | 创建 Stage 16 工程需另立任务；本轮不做 |
| 16.5 | 迁移器（校验器/映射转换/导入事务/报告） | 迁移模块 + 完整测试 | 只读 Stage 15 数据；先建空库/替换模式 |
| 16.6 | 故障注入/大夹具/安全/清空/提醒/悬浮窗回归 | 测试报告 | — |
| 16.7 | 真机迁移演练（保留旧数据）与用户验收 | 迁移报告 + 用户签字 | 验收通过后才可裁撤旧应用 |
| 16.8 | 发布与观察期（保留旧 Stage 15 与迁移包 ≥7 天） | 观察期问题清单/回滚预案 | 观察期结束用户确认清理 |

---

## 10. 必须由用户确认的决策（与总报告 8 点对应）

1. **原生数据范围**：`usage_daily`（手机使用统计）、`cike_ai_overlay.messages`、`pending_usage`、`cike_root_read`（snapshot）、`cike_ai_overlay_window`、`cike_native_reminders` 原始计划——每项选择迁移/重建/放弃；是否接受后续在 Stage 15 新增“只读迁移导出入口”（或采用 root 只读）来取这些数据。
2. **API Key**：确认不迁移、Stage 16 重输；确认不导出 Keystore 密文/明文。
3. **迁移排除项**：`restoreJournal`、`protection_backups`、`cike_web_v1/v2`、旧 `cike_overlay_account_draft_v1`、运行时瞬态、`cike_ai_overlay.config.context`、errorLog 默认不迁——确认/例外。
4. **媒体**：是否确认媒体总量可能 >120MB 并允许流式原生导出方案；是否有视频/音频/PDF/Word/TXT 等非受支持内容需要另处理；是否接受原文件名无法恢复/缩略图为派生。
5. **模式**：首版是否仅做“空库首次导入 / 整体替换（先备份）”，不做自动合并；重复导入默认跳过同包。
6. **隐私/加密**：迁移包是否要口令加密；是否保持 Stage 16 `allowBackup=false`、无第三方日志/分析；`aiRemoteNoticeAccepted` 是否重置为 false；`errorLog`/Root/使用统计默认隐私策略。
7. **提醒与桌面伙伴**：重新计算提醒的计划规则（任务/目标/人生节点/专注的提醒时刻）需与用户确认；旧 `bubble_x/y` 等窗口布局默认不迁、`settings.pet` 迁移是否接受；`pet_dock` 以 `defaultDock` 为准。
8. **验收与保留**：Dry-run 是否必须人工确认；采用哪些对账指标与抽样量；导入后保留 Stage 15 旧应用/原包多久；何时允许关闭旧提醒/卸载旧应用；验收失败的回滚接受标准。

---

## 11. 方案不做什么（边界声明）

- **本方案不包含、不生成任何代码/脚本/SQL 文件/工程文件**；仅设计说明与表结构草案。
- **不修改 Stage 15 源码、资源、Gradle、数据或任何文件**；不删除/移动原文件；不读取真机实际数据。
- **不创建 Stage 16 工程**、不安装依赖、不执行迁移；所有实施动作留待用户明确确认后的后续任务。
- **不虚构未知数据**：源码未发现的视频/音频/PDF/Word/TXT 附件不为其设计虚假迁移路径；真机待验证项在实施前通过只读盘点补齐。
- **不弱化安全**：不导出 API Key/Keystore 密文、不把 `context`/高敏数据默认放入迁移包、不绕过 Android 权限。

---

# 第五部分｜Stage16-数据结构审计总表（CSV）

> 原独立文件：`Stage16-数据结构审计总表.csv`（UTF-8 带 BOM；共 50 行数据 × 22 列）。下方先给 12 个一级模块速览，再附完整 CSV 原表。

## 5.1 12 个一级模块速览

| 序号 | 一级模块 | 数据对象 / 存储项 | 主要存储容器 | v5 备份 | 清空是否清除 | 迁移可行性 | 风险等级 | 审计状态 |
|---|---|---|---|---|---|---|---|---|
| M01 | 1 此刻首页 | 首页聚合视图（无独立表） | cike_web_v3 聚合读取 + IndexedDB files[bgId] | 是（设置/源集合/媒体） | 是（随源数据与媒体清空） | 随源迁移，首页重算并验收指标 | 中 | 已确认（源码静态）；真机待验证 |
| M02 | 2 清单与任务 | 任务与目标/习惯数据 | cike_web_v3（localStorage） | 是（state.json） | 是（localStorage） | 可迁移；需引用清理/去重/报告，提醒重建 | 中 | 已确认（源码静态）；悬空数量待真机验证 |
| M03 | 3 专注 | 专注历史 + 运行时计时 | cike_web_v3 + localStorage cike_focus_state | 是（focusSessions 在 state.json；focus_state 在 extras.focus） | 是（键含 cike 前缀） | 可迁移；进行中状态不自动续跑（默认丢弃/用户选择） | 中 | 已确认（源码静态）；真机待验证 |
| M04 | 4 记账 | 账本（账户/分类/交易/预算/周期） | cike_web_v3.ledger（localStorage） | 是（state.json） | 是（localStorage） | 可迁移；元→分精确转换并逐笔对账；引用修复报告 | 中高（金额对账） | 已确认（源码静态）；真机样例待验证 |
| M05 | 5 统计 | 统计视图（无独立存储） | 无独立容器；实时读取 cike_web_v3、cike_usage.db 等 | 无独立数据（随源数据） | 随源数据清除 | 不迁表；迁移后重算并做 golden 对照 | 低（依赖源数据） | 已确认（源码静态） |
| M06 | 6 手机使用 | 应用使用统计 + 刷新元数据 + Root 快照 | 原生 SQLite /data/data/com.cike.app/databases/cike_usage.db；SharedPreferences cike_usage_prefs / cike_root_read | 否 | 否（包名/快照/元数据残留） | 仅能原生补充只读导出；否则放弃；导入后需重授权 | 高（丢失+隐私） | 已确认（源码静态）；真机行数/范围/权限待验证 |
| M07 | 7 人生记录 | 人生记录（含回收站、草稿、照片） | cike_web_v3.records + localStorage cike_record_draft + IndexedDB cike_media.files | 是（records 在 state.json；草稿在 extras.recordDraft；媒体在 media/*.bin） | 是（localStorage + IndexedDB） | 可迁移（≤120MB 或原生流式导出）；回收站保留；媒体校验/孤立报告 | 高（媒体丢失/容量） | 已确认（源码静态）；真机媒体统计待验证 |
| M08 | 8 人生节点 | 人生节点列表 | cike_web_v3（localStorage） | 是（state.json） | 是（localStorage） | 可直接迁移；日期原样保留+报告 | 低 | 已确认（源码静态） |
| M09 | 9 每日回顾 | 每日回顾记录 + 提醒设置 | cike_web_v3.records(kind=daily_review) + state.settings + 原生 cike_native_reminders(review_*) | 是（records/settings 在 state.json） | 是（localStorage）；原生 prefs 不清 | 可迁移；保留 raw_text + 解析字段；解析失败报告；提醒重建 | 中 | 已确认（源码静态）；历史解析异常待真机验证 |
| M10 | 10 AI 助手 | AI 记忆/对话/成本/配置/Key/悬浮窗状态 | cike_web_v3(state.aiMemory/aiHistory/aiCost, settings.ai*) + SharedPreferences cike_ai_overlay / cike_ai_overlay_runtime / cike_secure + Keystore alias cike.ai.key.v1 + localStorage cike_overlay_account_draft_v1 | 部分：state AI 集合与 settings(去 Key) 是；cike_secure/cike_ai_overlay/cike_ai_overlay_window/runtime/悬浮窗草稿 否 | 部分：localStorage 与 cike_secure(Key) 清；cike_ai_overlay.config(含 context) / cike_ai_overlay_window / runtime 不清 | Key 必须重输；state 可迁；悬浮窗 messages/pending_usage 需原生补充；context/recentHistory 不迁；合并去重报告 | 高（安全+丢失+截断） | 已确认（源码静态）；明文 aiKey/未拉取消息与成本待真机验证 |
| M11 | 11 系统设置 | 全局设置 + 提醒/背景/错误日志等辅助状态 | cike_web_v3.settings + localStorage(其他 cike* 键) + SharedPreferences cike_native_reminders / cike_ai_overlay_window / cike_root_read + IndexedDB files[bgId] | 是（settings 去 aiKey；extras 含 draft/errorLog/splash/onboarded；背景媒体在 media） | 是（localStorage/IDB/Key/保护备份/提醒调度）；原生 cike_native_reminders/window/runtime 键值未清 | settings/背景可迁；差异报告；提醒重建；原生 window/runtime/root 不迁；errorLog 默认不迁/脱敏 | 中 | 已确认（源码静态）；真机设置偏差/权限状态待验证 |
| M12 | 12 鲸鱼娘桌面伙伴 | 角色/动画设置、悬浮窗布局偏好、内置资源与运行态 | cike_web_v3.settings.pet + SharedPreferences cike_ai_overlay(config.pet 副本) / cike_ai_overlay_window / cike_ai_overlay_runtime + APK res/drawable-nodpi/whale_*.png + assets/web/whale_idle_preview.png | settings.pet 是；config.pet 派生否；window/runtime prefs 否；资源非用户数据 | settings.pet 是；window/runtime 否；资源随 APK 卸载 | pet 参数可迁；布局可选（默认重置）；runtime/动作状态丢弃；资源由 Stage16 复刻 | 低中（布局残留/资源复刻） | 已确认（源码静态）；用户是否改过位置/自定义素材待真机确认 |

## 5.2 完整总表（CSV 原表，50 行 × 22 列）

```csv
Stage16-数据结构审计总表.csv 原表如下（含序号 E01–E38 的实体级明细）：

"序号","一级模块","数据对象/存储项","存储容器与位置","格式/键/表","关键字段","主键/唯一键","关联/外键","创建/更新时间字段","软删除/归档","版本号","重复/完整性风险","多媒体依赖","敏感性","数量线索/上限","Stage15内置v5备份","Stage15清空是否清除","迁移可行性","Stage16目标(Room建议)","风险等级","审计状态","源码证据"
"M01","1 此刻首页","首页聚合视图（无独立表）","cike_web_v3 聚合读取 + IndexedDB files[bgId]","JSON（state.settings/actions/records/lifeNodes/focusSessions 等）","birthDate/lifeExpectancy/theme/bgId/showRemaining/timeGranularity/favoriteQuotes 等设置；今日行动/最近记录/节点/专注统计、每日一句","无独立主键","引用 actions/records/lifeNodes/focusSessions + media bg_*","设置内 lastReviewPromptDate 等；派生实时计算","无（随源 records 软删过滤）","无 state schema 版本","派生值依赖源数据与本地时区；bgId 失效会裂图","背景图 bg_*","中（含生日/背景/记录摘要）","无独立上限；收藏≤200 条","是（设置/源集合/媒体）","是（随源数据与媒体清空）","随源迁移，首页重算并验收指标","不建独立表；读取各业务表 + preferences + media_assets","中","已确认（源码静态）；真机待验证","renderHome 3564–3690；lifeStats 3240–3350；applyBackground 3175–3231"
"M02","2 清单与任务","任务与目标/习惯数据","cike_web_v3（localStorage）","state.actions[]、state.goals[]","actions:id/title/date/status/postponedTo/goalId/stageId/commitment/createdAt；goals:id/title/kind/status/commitment/progress/progressManual/note/horizon/recurring/dueDate/stages/checkins/history","actions.id；goals.id；stage.id；checkin(goalId,date) 语义唯一","actions.goalId→goals.id；actions.stageId→goals.stages.id；stages.linkedActions→actions.id","actions.createdAt（无 updatedAt）；goals.createdAt/updatedAt；history.at","goals.status 含 abandoned/archived；actions.status 含 dropped；无 deletedAt","无","悬空 goalId/stageId 与 linkedActions 冗余；checkins 去重仅在运行时；旧 kind=daily 兼容","无（可挂提醒 plan_json 原生镜像）","中（目标/习惯反映个人生活）","actions≤10000；goals≤5000；stages≤200/目标；checkins≤5000；history 运行 50/导入≤100","是（state.json）","是（localStorage）","可迁移；需引用清理/去重/报告，提醒重建","tasks、goals、goal_stages、goal_checkins、goal_history、stage_linked_actions","中","已确认（源码静态）；悬空数量待真机验证","addActionItem 3487–3503；7050–7255；sanitizeImportedState；migrateState 2805–2920"
"M03","3 专注","专注历史 + 运行时计时","cike_web_v3 + localStorage cike_focus_state","state.focusSessions[]；cike_focus_state JSON","focusSessions:id/at/mode/sec/distractions/feeling；focus_state:running/paused/mode/durationSec/remainingSec/distractions/endsAt","focusSessions.id；focus_state 单例键","无外键；关联 settings.autoPauseFocus/ambientType/fxFocusAmbient；原生 cike_native_reminders.focus_at","focusSessions.at=结束时刻(ms)；focus_state.endsAt(ms)；无 createdAt/updatedAt","无","无","sec 为实际用时且 <60 秒不落盘；进行中状态跨机 endsAt 漂移；cike_focus_state 可被备份恢复询问","无（白噪音为设置枚举）","中（专注时段/习惯）","focusSessions≤50000；sec 0–86400 校验","是（focusSessions 在 state.json；focus_state 在 extras.focus）","是（键含 cike 前缀）","可迁移；进行中状态不自动续跑（默认丢弃/用户选择）","focus_sessions + 可选 focus_drafts（单行）","中","已确认（源码静态）；真机待验证","专注段 3980–4290；finishFocus 4192–4212；focusSnapshot 1924–1936；restoreBackup 2229–2255"
"M04","4 记账","账本（账户/分类/交易/预算/周期）","cike_web_v3.ledger（localStorage）","state.ledger.{accounts,categories,transactions,budgets,recurring} 5 数组","accounts:id/name/type/initialBalance/archived；categories:id/name/type/icon；transactions:id/type/amount/categoryId/accountId/toAccountId/date/time/note/createdAt/updatedAt；budgets:id/categoryId(null=总预算)/amount；recurring:id/title/amount/dayOfMonth(1-28)/categoryId/accountId/lastExecutedMonth","各数组 id；budgets(categoryId) 唯一（含 null 总预算唯一）","transactions.categoryId/accountId/toAccountId→categories/accounts；budgets.categoryId→categories；recurring.categoryId/accountId→categories/accounts","transactions.createdAt/updatedAt；无其它实体时间","accounts.archived 归档；其余硬删无软删","无","金额以元 Number 浮点存（到分舍入）；引用弱约束；分类可同名；周期执行靠 lastExecutedMonth 幂等；无 currency 字段","无","高（财务流水/余额）","accounts≤500；categories≤500；transactions≤100000；budgets≤1000；recurring≤1000","是（state.json）","是（localStorage）","可迁移；元→分精确转换并逐笔对账；引用修复报告","ledger_accounts/categories/transactions/budgets/recurring（Long 分 + CNY）","中高（金额对账）","已确认（源码静态）；真机样例待验证","save-ledger 7288–7326；execute-recurring 7455–7505；del-category 7415–7432；DEFAULT_LEDGER 2796+"
"M05","5 统计","统计视图（无独立存储）","无独立容器；实时读取 cike_web_v3、cike_usage.db 等","—","派生指标：专注时长/次数、记录数、行动完成率、目标进度、收支/预算、人生时间层、使用比例等","无","依赖 focusSessions/records/actions/goals/ledger/settings 等","派生当前时间","records 过滤 deletedAt","无","源数据删除/清洗/统计口径改变会导致数值变化；迁移后须重算对比","若使用统计页则依赖 usage_daily","中（聚合结果可反推行为）","无独立上限","无独立数据（随源数据）","随源数据清除","不迁表；迁移后重算并做 golden 对照","无独立表；查询业务表（或只读统计视图）","低（依赖源数据）","已确认（源码静态）","renderStats 4509–4675；renderUsagePage 4677–4745"
"M06","6 手机使用","应用使用统计 + 刷新元数据 + Root 快照","原生 SQLite /data/data/com.cike.app/databases/cike_usage.db；SharedPreferences cike_usage_prefs / cike_root_read","表 usage_daily；prefs 键 last_refresh/last_range；enabled/state/last_checked/last_collected/snapshot(JSON)","usage_daily: package_name, day, foreground_ms, enter_count(-1=未知), last_time_used, updated_at；root snapshot: collectedAt/uid/processCount/processSample[{pid,name}]/foregroundServices[{packageName,component}]/source/confidence/warnings[]","usage_daily 主键(package_name,day)；prefs 键","无外键；包名由系统 PackageManager 动态解析；root snapshot 独立","usage_daily.updated_at/last_time_used(ms)；day=本地日期字符串；last_refresh(ms)","无软删除；usage 按天物理删除滚动约 90 天","SQLite DB version=1（无 onUpgrade 逻辑）","不在 v5 备份；hardReset 不清；90 天滚动截断；权限不随迁移；高敏感","无","高（应用使用画像 + 进程/服务信息）","每包最多约 90 天；包数×90 行（无硬上限）；prefs 另计","否","否（包名/快照/元数据残留）","仅能原生补充只读导出；否则放弃；导入后需重授权","usage_daily Room 表（复合主键）；usage_sync_state 可选；root 不迁","高（丢失+隐私）","已确认（源码静态）；真机行数/范围/权限待验证","UsageStatsRepository.kt（建表263–279、采集/清理）；RootReadGateway.kt；renderUsagePage 4677–4745"
"M07","7 人生记录","人生记录（含回收站、草稿、照片）","cike_web_v3.records + localStorage cike_record_draft + IndexedDB cike_media.files","JSON 数组；草稿纯文本；IDB Blob","records:id/text/eventAt/createdAt/tags[]/fav/photoId/kind/deletedAt；draft:string；photo: photo_<uid> 原图 + thumb_photo_<uid> 缩略图","records.id；files 键 photo_<uid>/thumb_photo_<uid>","records.photoId→IDB files[photoId]（+thumb 派生）；无标签字典表","createdAt/eventAt/deletedAt(ms)；无 updatedAt","deletedAt 非0→回收站；永久删除硬删；撤销8秒","无","照片总量>120MB 内置备份失败；孤立媒体/仅缩略图/草稿仅文本；选择无 MIME/大小强校验；8 秒延迟清理可漏","记录照片原图(photo_*)+缩略图(thumb_photo_*)","高（日记/照片/生活轨迹）","records≤50000；单条 text≤20000；tags≤50；媒体总量备份≤120MB","是（records 在 state.json；草稿在 extras.recordDraft；媒体在 media/*.bin）","是（localStorage + IndexedDB）","可迁移（≤120MB 或原生流式导出）；回收站保留；媒体校验/孤立报告","records + record_tags；media_assets + files/media/original|thumbnails","高（媒体丢失/容量）","已确认（源码静态）；真机媒体统计待验证","5246–5420；6935–7015；7700–7830；2995–3173；2614–2626"
"M08","8 人生节点","人生节点列表","cike_web_v3（localStorage）","state.lifeNodes[]","id/title/date/desc/createdAt","id","无外键；部分统计/首页按年展示","createdAt(ms)；date=YYYY-MM-DD 本地日；无 updatedAt","无（硬删除）","无","旧非法日期可能被清洗回落；同日期顺序依赖数组；createdAt 缺失会填充当前时间","无","中（个人生活里程碑）","≤10000","是（state.json）","是（localStorage）","可直接迁移；日期原样保留+报告","life_nodes","低","已确认（源码静态）","renderNodesOverlay 5352–5395；add/edit/del node 7740–7800；sanitizeImportedState"
"M09","9 每日回顾","每日回顾记录 + 提醒设置","cike_web_v3.records(kind=daily_review) + state.settings + 原生 cike_native_reminders(review_*)","records JSON；settings 字段；prefs review_enabled/review_time","records: kind='daily_review', text='今天值得记住：...\n感受：...\n变化：...', eventAt(当天), createdAt, deletedAt；settings:dailyReviewTime/dailyReviewEnabled/lastReviewPromptDate；prefs:review_enabled/review_time","records.id；同天未删除回顾语义唯一（无DB约束）","按 eventAt 本地日匹配当日；settings→提醒计划","createdAt/eventAt(ms)；lastReviewPromptDate=YYYY-MM-DD；无 updatedAt","进入回收站 deletedAt；同日可多条已删回顾","无","文本非结构化三段式前缀解析易丢段；无唯一约束；提醒镜像不在备份需重建；跨时区归属变化","无","高（每日感受/私密回顾）","记录上限同 records；每日最多1条活跃回顾语义","是（records/settings 在 state.json）","是（localStorage）；原生 prefs 不清","可迁移；保留 raw_text + 解析字段；解析失败报告；提醒重建","records(kind=daily_review) + daily_reviews 1:1 扩展；提醒由新调度器生成","中","已确认（源码静态）；历史解析异常待真机验证","renderReviewOverlay/extractReview 5395–5420；checkDailyReview 6645–6675；ReminderScheduler.kt"
"M10","10 AI 助手","AI 记忆/对话/成本/配置/Key/悬浮窗状态","cike_web_v3(state.aiMemory/aiHistory/aiCost, settings.ai*) + SharedPreferences cike_ai_overlay / cike_ai_overlay_runtime / cike_secure + Keystore alias cike.ai.key.v1 + localStorage cike_overlay_account_draft_v1","JSON 数组；prefs config/messages/pending_usage；prefs desired/last_error；prefs iv/ciphertext/version；临时草稿 JSON","aiMemory:id/text/createdAt；aiHistory:role(user/bot)/content/at；aiCost:at/model/inputTokens/outputTokens/costUsd/cost/usdRate/priceInput/priceOutput/estimated/unknown/source?；overlay messages:role(user/assistant/error)/content/at；pending_usage:at/model/usageKnown/inputTokens/outputTokens；config:baseUrl/model/strongModel/proxy/context/recentHistory/pet/historyAllowed/overlayAnim；settings.aiBaseUrl/aiModel/aiModelStrong/aiProxy/aiReadScopes/aiWriteScopes/aiRequireConfirm/aiAllowHistory/usdToCny/aiPriceTable/aiRemoteNoticeAccepted","aiMemory.id；aiHistory 无 id（合并去重）；aiCost 无 id；overlay messages 无 id；cike_secure 3 键","aiHistory↔overlay messages 双写合并；aiCost↔pending_usage 补记；aiRead/WriteScopes 控制读取/写入业务表；cike_secure→Keystore","aiMemory.createdAt；aiHistory.at；aiCost.at；messages.at；pending_usage.at；无 updatedAt","aiMemory 硬删除；aiHistory 滚动 slice(0,100)；无回收站","无 state schema 版本；cike_secure.version=1","API Key 不可导出（Keystore 不可解密）；旧明文 aiKey 残留风险；历史截断 100/悬浮窗 30/pending 50；context 明文敏感；aiReadScopes 注释与实现矛盾（实际空=全关）；无 id 需指纹去重","无（无语音附件；AI 仅文本）","极高（API Key、AI 对话/记忆、账本/记录上下文）","aiMemory≤2000；aiHistory 运行≤100/导入≤500；aiCost≤100000；messages≤30；pending_usage≤50；context≤120000 字符","部分：state AI 集合与 settings(去 Key) 是；cike_secure/cike_ai_overlay/cike_ai_overlay_window/runtime/悬浮窗草稿 否","部分：localStorage 与 cike_secure(Key) 清；cike_ai_overlay.config(含 context) / cike_ai_overlay_window / runtime 不清","Key 必须重输；state 可迁；悬浮窗 messages/pending_usage 需原生补充；context/recentHistory 不迁；合并去重报告","ai_memories、ai_messages、ai_cost_entries、ai_permissions；preferences(ai_*)；Stage16 新 Keystore","高（安全+丢失+截断）","已确认（源码静态）；明文 aiKey/未拉取消息与成本待真机验证","MODEL_PRICING 5690–5705；callRemoteAI 5750–5850；aiPush 5855–5870；pull 4890–4955；AiOverlayStore.kt；SecureSecretStore.kt；migrateLegacyAiKey 4766–4780/8285"
"M11","11 系统设置","全局设置 + 提醒/背景/错误日志等辅助状态","cike_web_v3.settings + localStorage(其他 cike* 键) + SharedPreferences cike_native_reminders / cike_ai_overlay_window / cike_root_read + IndexedDB files[bgId]","settings JSON（34 默认+2 清洗字段）；prefs plan_json/plan_ids/focus_at/review_enabled/review_time；window:dock/collapsed/bubble_x/bubble_y/pet_dock","birthDate/lifeExpectancy/theme/bgId/aiKey/aiBaseUrl/aiModel/aiModelStrong/favoriteQuotes/splashFrequency/showRemaining/dailyReviewTime/dailyReviewEnabled/lastReviewPromptDate/autoPauseFocus/ambientType/timeGranularity/awayReminder/showUsefulRatio/aiProxy/motionLevel/fxBackground/fxGlass/fxHaptic/fxDataAnim/fxOverlayAnim/fxFocusAmbient/pet/nativeReminders/aiReadScopes/aiWriteScopes/aiRequireConfirm/aiAllowHistory/usdToCny(+aiRemoteNoticeAccepted/aiPriceTable)；misc:cike_error_log/cike_last_splash/cike_onboarded_v1","settings 无主键（对象键）；prefs 键","bgId→media_assets(背景图)；nativeReminders/dailyReview→原生提醒计划；pet→悬浮窗同步副本","settings 无 createdAt/updatedAt；提醒计划条目含 triggerAt；prefs 时间戳","无；清空数据不完全清原生 prefs","无 state schema 版本；SQLite/IDB 各有版本","枚举非法回落默认；未知字段丢弃；旧 v1/v2 残留；errorLog 可能含敏感；提醒 plan_json 不能直接迁（需重建）；清空后原生残留","背景图 bg_* + thumb_bg_*","高（AI 配置/代理、生日、偏好、错误日志）","设置字段最多约 36；favoriteQuotes≤200；scopes≤60 项；errorLog 无硬上限（待确认）","是（settings 去 aiKey；extras 含 draft/errorLog/splash/onboarded；背景媒体在 media）","是（localStorage/IDB/Key/保护备份/提醒调度）；原生 cike_native_reminders/window/runtime 键值未清","settings/背景可迁；差异报告；提醒重建；原生 window/runtime/root 不迁；errorLog 默认不迁/脱敏","preferences + favorite_quotes + ai_permissions + 新提醒调度器 + media_assets(背景)","中","已确认（源码静态）；真机设置偏差/权限状态待验证","DEFAULT_STATE 2744–2796；sanitizeImportedState 1675–1810；renderSettingsPage 4980–5245；事件委托 7920–8070；ReminderScheduler.kt"
"M12","12 鲸鱼娘桌面伙伴","角色/动画设置、悬浮窗布局偏好、内置资源与运行态","cike_web_v3.settings.pet + SharedPreferences cike_ai_overlay(config.pet 副本) / cike_ai_overlay_window / cike_ai_overlay_runtime + APK res/drawable-nodpi/whale_*.png + assets/web/whale_idle_preview.png","settings.pet 对象（8字段）；prefs dock/collapsed/bubble_x/bubble_y/pet_dock；runtime desired/last_error；资源 PNG 14 个；WhaleCharacterView 表达式映射","pet:autoCollapse/collapseSeconds/hidePercent/defaultDock/opacity/size/animStrength/animMode；window:dock/collapsed/bubble_x/bubble_y/pet_dock；runtime:desired/last_error；动作状态 thinking/working/happy/aggrieved/idle 等仅内存","pet 无主键；window prefs 键；单值","pet.defaultDock↔window.pet_dock；settings.pet→config.pet 同步副本；资源映射→View","无独立时间字段；runtime 无；动作有 revertMs 定时","无","无","旧 bubble_x/y 跨屏可能越界；window/runtime 不被清空；pet_dock 与 defaultDock 可能不一致；运行态不落盘","内置 PNG 资源（非用户数据）；无常驻用户自定义素材发现","低-中（桌面位置习惯）","pet 8 参数（范围约束）；window 5 键；资源 14 个 PNG（约 2.2MB）","settings.pet 是；config.pet 派生否；window/runtime prefs 否；资源非用户数据","settings.pet 是；window/runtime 否；资源随 APK 卸载","pet 参数可迁；布局可选（默认重置）；runtime/动作状态丢弃；资源由 Stage16 复刻","whale_preferences（或 preferences）+ 可选 overlay_layout(clamped)；新悬浮窗/资源资产","低中（布局残留/资源复刻）","已确认（源码静态）；用户是否改过位置/自定义素材待真机确认","WhaleCharacterView.kt；AiOverlayService.kt(WINDOW_PREFS/RUNTIME_PREFS/setPetAiState)；syncAiOverlayState 4845–4900；settings 宠物项"
"E01","11 系统设置","state.settings 全字段","cike_web_v3.settings（localStorage）","JSON 对象","36 个候选字段（34 默认 + aiRemoteNoticeAccepted/aiPriceTable）；含嵌套 pet(8)/nativeReminders(4)/scopes 对象","无主键；对象键","bgId→files；pet→overlay config；nativeReminders→prefs；aiKey 例外不落本地","无时间字段","无","无 schema 版本","清洗静默回落/clamp/截断；未知字段丢弃；读权限注释矛盾；aiKey 可能被清；重置后 aiRemoteNoticeAccepted 建议重建","bgId 依赖媒体","极高（含 aiKey 历史残留可能/代理/生日）","最多约 36 顶层字段；favoriteQuotes≤200；scopes≤60 项","是（state.json，删 aiKey）","是","可迁；生成逐字段差异报告；aiKey 不迁；context 不迁","preferences + favorite_quotes + ai_permissions","高","已确认（源码静态）","DEFAULT_STATE 2744–2796；sanitizeImportedState 1675–1810"
"E02","7 人生记录","records 数组","cike_web_v3.records（localStorage）","JSON 数组","id,text,eventAt,createdAt,tags[],fav,photoId,kind,duration?,deletedAt","id","photoId→media_assets(photo_*)","eventAt/createdAt/deletedAt(ms)；无 updatedAt","deletedAt 软删除（回收站）","无","无 updatedAt；同一天多条回顾；photoId 缺失/共享；文本截断风险","photo_* + thumb_photo_*","高","≤50000；text≤20000；tags≤50","是（state.json）","是","可迁；保留 trash/raw_text；media 校验","records + record_tags + daily_reviews","中高（媒体+回收站）","已确认（源码静态）","5246–5420；7700–7830；sanitizeImportedState 1770 附近"
"E03","7 人生记录","记录草稿 cike_record_draft","localStorage（WebView LevelDB）","字符串纯文本","草稿文本（不含已选照片/时间/标签）","单键","无","无时间戳","保存/丢弃即删除","无","仅文本；关页/清空丢失；含敏感文本可能残留","无（待保存照片另存 IDB 且不随草稿）","中","单条受 localStorage 配额","是（extras.recordDraft；空则 includes=false）","是","可选迁移至草稿表或只做提示；默认不自动回填","drafts(kind='record') 可选","低","已确认（源码静态）","1929–1936；5340–5350；6950–7000"
"E04","7 人生记录","记录照片原图 photo_* / 背景原图 bg_*","IndexedDB cike_media(version 2) objectStore files","Blob（out-of-line key）","键 photo_<uid> / bg_<uid>；值原始文件 Blob（原字节/原 MIME/EXIF；原始文件名不保存）","键唯一；字符串 safeId","records.photoId / settings.bgId 引用；无外键约束","无时间字段（可读 Blob lastModified 不保证保留）/浏览顺序","无（删除/孤立）","IDB version=2","孤立对象无 GC；仅缩略图无原图；>120MB 备份失败；无大小/MIME 强校验；共享引用","自身即媒体","高（私人照片/背景）","总媒体（含缩略图/孤立）≤120MB 才能内置备份；单文件无上限","是（media/NNNNNN.bin，全部 files 键）","是（整库删除）","可迁：≤120MB 走 v5 ZIP 或原生流式导出；保留原字节 + SHA-256","media_assets + files/media/original/<uuid>.<ext>","高","已确认（源码静态）；真机键数/字节/格式待验证","3158–3170；1950–1995；2045–2055；2995–3173；applyBackground 3175–3231"
"E05","7 人生记录","缩略图 thumb_photo_* / thumb_bg_*","IndexedDB cike_media objectStore files","Blob（image/jpeg）","键 thumb_<原图id>；值 JPEG 最长边≤480px quality 0.82；非原图","键唯一","原图 id 派生（thumb_ 前缀）","无","无","IDB version=2","生成失败仅记日志；thumb 与 original 可单边缺失；备份计入 120MB 且条目翻倍；不可当原图","自身即派生媒体","中","每原图最多 1 个","是（全部 files 键均打包）","是","可迁移或 Stage16 由原图重建","media_assets(role='thumbnail', parent_id) 或重建缓存","低-中","已确认（源码静态）","makeThumb 3138–3154；saveMediaWithThumb 3158–3170；loadPhoto 3505–3520"
"E06","7 人生记录 / 媒体","restoreJournal（恢复日志）","IndexedDB cike_media objectStore restoreJournal","key='current' → 快照 JSON+Blob 副本","localSnapshot（全量 cike* localStorage）+ mediaSnapshot（全量 files Blob）+ phase 等","单一 key","复制全部 localStorage 键与 files 对象","写入时开始/阶段时间（以实际结构为准）","提交/回滚后删除；异常残留","IDB version=2 新增","残留占空间≈2倍媒体；含旧已删数据（隐私）；v5 备份不包含也不检测","包含全量媒体副本","高","1 条；大小≈当前 localStorage+全部媒体","否","是（整库删除）","不迁移；仅只读报告存在/大小/隐私残留","不建表；忽略","中（隐私/空间）","已确认（源码静态）；是否残留/大小待真机验证","3050–3075；2211–2410"
"E07","11 系统设置","状态保护备份目录 protection_backups","/data/data/com.cike.app/files/protection_backups/*.zip","v5 ZIP（store），临时 .name.tmp","cike-protect-<日期时间>-<rand>.zip；每次恢复前自动生成当前数据完整 v5 快照（state+extras+全部 files 媒体）","文件名唯一（重名 -2 后缀）","每次恢复前由当前数据生成；不隶属业务表","文件名时间 + 文件 mtime；列表实时算 SHA-256","最多保留 20 份，超限自动删最旧；可删除/清空；崩溃可留 .tmp","ZIP 内 manifest.version=5","明文 ZIP 含全部敏感数据；最多 20 份可能占数 GB；旧快照易误当最新；单文件 base64≤180M 字符","含全量媒体副本","极高（历史完整快照）","≤20 个；单个理论上限约 135MB 二进制；目录总量待真机验证","否（为旧快照本身）","是（clearProtectionBackups；失败则中止清空）","不导入业务库；保留至验收后由用户决定清理；若选旧快照按 v5 ZIP 解析并警告","不建表；仅清单报告/忽略","中高","已确认（源码静态）；实际数量/大小/时间待真机验证","BackupVault.kt；restoreBackup 2230–2243；7593–7618；2416–2478"
"E08","2 清单与任务","actions 任务","cike_web_v3.actions","JSON 数组","id,title,date,status,postponedTo,goalId,stageId,commitment,createdAt","id","goalId→goals.id；stageId→goals.stages.id","createdAt(ms)；无 updatedAt","status=dropped 为放弃状态非删除；硬删可 undo","无","引用悬空；日期非法清洗回今天；今日行动>3 仅提示确认；重复 ID 导入重分配","无","中","≤10000","是（state.json）","是","可迁；引用修复+日期原样保留/报告","tasks","中","已确认（源码静态）","3487–3503；7050–7255；sanitizeImportedState 1750 附近"
"E09","2 清单与任务","goals 目标/习惯 + stages/checkins/history","cike_web_v3.goals","JSON 数组（嵌套对象数组）","id,title,kind(long/habit),status,commitment,progress,progressManual,note,stages[{id,title,done,linkedActions[]}],horizon,dueDate,recurrence,checkins[{date}],createdAt,updatedAt,history[{at,text}]","goal.id；stage.id；checkin 语义 (goalId,date)","stages.linkedActions→actions.id（冗余反向）；行动.goalId/stageId 正向引用","createdAt/updatedAt(ms)；history.at；checkins.date 本地日","status=abandoned/archived 状态；无 deletedAt","无","kind=daily 旧值兼容；stages.linkedActions 悬空/重复；checkins 重复日期；history 运行截 50/导入≤100；无 schema 版本","无","中","goals≤5000；stages≤200；checkins≤5000；history≤100(运行 50)；linkedActions≤200","是（state.json）","是","可迁；阶段顺序保留；去重/引用清理/差异报告","goals + goal_stages + goal_checkins + goal_history + stage_linked_actions","中","已确认（源码静态）；脏数据数量待真机验证","3453–3486；7050–7255；sanitizeImportedState 1500–1690"
"E10","3 专注","focusSessions 历史","cike_web_v3.focusSessions","JSON 数组","id,at,mode(quiet/music/free),sec,distractions,feeling","id","无","at=结束时间(ms)；无 createdAt/updatedAt","无","无","sec 实际用时；used<60 不落盘；无开始时间字段；mode/feeling 缺省清洗默认","无","中","≤50000；sec≤86400 校验","是（state.json）","是","可迁；逐字段保留，sec→actual_sec","focus_sessions","低-中","已确认（源码静态）","4192–4212；sanitizeImportedState 1784 附近"
"E11","3 专注","cike_focus_state 运行时专注状态","localStorage cike_focus_state","JSON 对象","running,paused,mode,durationSec,remainingSec,distractions,endsAt","单键","与 extras.focus 同步备份；原生 cike_native_reminders.focus_at 镜像提醒","endsAt(ms)；无 createdAt/updatedAt","结束/重置清空状态","无","进行中跨设备 endsAt 漂移；只导 state 不含运行态；备份恢复会询问是否继续；60 秒以下未完成无历史","无","中","单条","是（extras.focus）","是","不自动续跑；默认丢弃/用户选择转草稿或重启（重置 endsAt）","可选 focus_drafts（默认不建）","中","已确认（源码静态）","1924–1936；2216–2255；saveFocusState/restoreFocusRuntime"
"E12","4 记账","ledger.accounts 账户","cike_web_v3.ledger.accounts","JSON 数组","id,name,type(cash/debit/credit/bank/alipay/wechat/invest/other),initialBalance,archived","id","被 transactions/budgets?/recurring 引用","无时间字段","archived=true 归档（保留历史可恢复）；无删除","无","同名允许；删除=归档不清引用；初始余额浮点元","无","高","≤500","是（state.json）","是","可迁；金额元→分；引用校验","ledger_accounts","中","已确认（源码静态）","DEFAULT_LEDGER；add-account/edit-account/del-account 7350–7395；sanitizeImportedState 1707–1720"
"E13","4 记账","ledger.categories 分类","cike_web_v3.ledger.categories","JSON 数组","id,name,type(income/expense),icon","id","被 transactions.categoryId、budgets.categoryId、recurring.categoryId 引用","无时间字段","硬删（删除时交易分类置空、删相关预算，可 undo）；无软删","无","同名可存在（UI 新增内联时复用同名）；type 缺失回落 expense","无","中","≤500","是（state.json）","是","可迁；同名保留、引用校验","ledger_categories","中","已确认（源码静态）","add-category-inline 7365–7395；del-category 7415–7432；sanitizeImportedState 1720 附近"
"E14","4 记账","ledger.transactions 交易","cike_web_v3.ledger.transactions","JSON 数组","id,type(expense/income/transfer),amount(元 Number),categoryId,accountId,toAccountId,date(YYYY-MM-DD),time(HH:mm),note,createdAt,updatedAt","id","categoryId→categories；accountId/toAccountId→accounts；转账需不同账户","createdAt/updatedAt(ms)；date/time 本地","硬删除（undo 内存快照）；无软删","无","金额浮点精度/到分舍入差异；无 currency 字段；引用弱约束；可引用已归档账户","无","高（财务）","≤100000","是（state.json）","是","可迁；必须 Long 分转换并逐笔对账；异常金额/引用报告","ledger_transactions","高（金额）","已确认（源码静态）；真机样例待验证","save-ledger 7288–7326；edit/del-bill 7328–7350；sanitizeImportedState 1725–1745"
"E15","4 记账","ledger.budgets 预算","cike_web_v3.ledger.budgets","JSON 数组","id,categoryId(null=总预算),amount(元)","id；categoryId 唯一（null 总预算仅一条）语义唯一","categoryId→categories（null 为总预算）","无时间字段","硬删；删除分类时相关预算删除；无软删","无","唯一性仅 UI/导入校验；amount 浮点；categoryId 缺失/重复导入拒绝","无","中","≤1000","是（state.json）","是","可迁；唯一约束建模与重复处理报告","ledger_budgets（scope+category 唯一）","中","已确认（源码静态）","set-total-budget/add-budget/edit-budget/del-budget 7322–7350；importLimitViolations 1699–1706"
"E16","4 记账","ledger.recurring 周期记账模板","cike_web_v3.ledger.recurring","JSON 数组","id,title,amount(元),dayOfMonth(1-28),categoryId,accountId,lastExecutedMonth(YYYY-MM/'')","id；每月 (id,lastExecutedMonth) 语义幂等","categoryId→categories(type=expense)；accountId→accounts(未归档)","无 createdAt/updatedAt；lastExecutedMonth 月份字符串","硬删除；无软删","无","手动执行非自动；分类/账户失效阻止执行；lastExecutedMonth 迁移当天可能造成“本月已执行”语义；day 越界需报告","无","中","≤1000","是（state.json）","是","可迁；保留 lastExecutedMonth 防重复；失效模板标记待修","ledger_recurring","中","已确认（源码静态）","add/edit-execute/del-recurring 7433–7505"
"E17","10 AI 助手","aiMemory 长期记忆","cike_web_v3.aiMemory","JSON 数组","id,text,createdAt","id","AI 上下文读取（需 scope=memory 授权）","createdAt(ms)","硬删（del-ai-memory）；无软删","无","超 2000 可能运行截断；敏感个人记忆；无 updatedAt","无","高","≤2000","是（state.json）","是","可迁；原文保留；报告超限/截断","ai_memories","中高","已确认（源码静态）","sanitizeImportedState 1790 附近；del-ai-memory 7620–7625；aiMemory 上限校验 1675–1685"
"E18","10 AI 助手","aiHistory 对话历史","cike_web_v3.aiHistory","JSON 数组","role(user/bot),content,at","无 id；去重键 (at,role,content)","与 overlay messages/recentHistory 存在双写派生关系","at(ms)","aiPush 每次 slice(0,100)；无删除 UI（清空/重置除外）；无软删","无","只存最近 100（已截断历史不可恢复）；overlay 消息合并时截 content 4000；重复/排序风险；无 thread 概念","无","高（AI 对话）","运行≤100；导入上限≤500","是（state.json）","是","可迁：合并 overlay messages 去重、保留原文、不应用 100 截断；报告丢弃数","ai_messages","高（丢失/重复）","已确认（源码静态）；真机源数量/截断待验证","5855–5870；4890–4915；sanitizeImportedState 1795 附近"
"E19","10 AI 助手","aiCost 成本记录","cike_web_v3.aiCost","JSON 数组","at,model,inputTokens,outputTokens,costUsd,cost,usdRate,priceInput,priceOutput,estimated,unknown,source?","无 id；指纹 sha256(字段规范化) 去重","与 pending_usage 补记对接；由模型单价/汇率估算","at(ms)","无删除 UI；导入上限≤100000；无软删","无","无 id 重复风险；浮点估算非真实账单；cost/costUsd 可 null；pending_usage 未拉取会缺失","无","中（模型/用量/费用）","≤100000","是（state.json）","是","可迁；指纹幂等；补记 pending_usage（折算规则明确）；NULL 不填 0","ai_cost_entries","中","已确认（源码静态）","5790–5845；4917–4955；sanitizeImportedState 1790–1810"
"E20","10 AI 助手","cike_ai_overlay.messages 悬浮窗独立消息","SharedPreferences /data/data/com.cike.app/shared_prefs/cike_ai_overlay.xml → 键 messages","JSON 字符串（数组）","role(user/assistant/error),content(≤12000),at(ms)","无 id；数组≤30 条","与 state.aiHistory 周期性合并（pullAiOverlayHistory）；error 不合并","at(ms)","环形保留最近 30 条；clearHistoryAndUsage 删除；无软删","prefs 无版本","不在 v5 备份；超 30 截断；error 不进 state 历史；明文敏感；未同步即迁移会丢失","无","高（AI 对话）","≤30 条，单条≤12000 字符","否","是（clearHistoryAndUsage；硬重置时删除）","原生补充只读导出后与 state 合并去重（error 隔离）；否则明确放弃","ai_messages（合并）+ 可选 ai_overlay_errors","高","已确认（源码静态）；条数待真机验证","AiOverlayStore.kt(appendMessage/messages)；AiOverlayService.kt 1133–1236；4890–4915"
"E21","10 AI 助手","cike_ai_overlay.pending_usage 待结算用量","SharedPreferences cike_ai_overlay.xml → 键 pending_usage","JSON 字符串（数组）","at,model,usageKnown(bool),inputTokens,outputTokens","无 id；≤50 条","被 Web pullAiOverlayUsage 拉取并折算 aiCost 后清空","at(ms)","拉取后置 []；清历史时清空；无软删","prefs 无版本","不在 v5 备份；不拉取即丢失；按旧单价表+汇率折算，usageKnown=false 标未知；明文","无","中","≤50 条","否","是（clearHistoryAndUsage/硬重置清除）","原生补充只读导出并 dry-run 折算补记；报告新增/跳过/未知","ai_cost_entries(source='overlay')","中","已确认（源码静态）；条数待真机验证","AiOverlayStore.kt(appendUsage/pullUsage)；4917–4955"
"E22","10 AI 助手","cike_ai_overlay.config 悬浮窗配置/上下文","SharedPreferences cike_ai_overlay.xml → 键 config","JSON 字符串","baseUrl,model,strongModel,proxy,context(≤120000 字符),historyAllowed,overlayAnim,pet(8),recentHistory(≤30 条,content≤2000)","无主键","recentHistory↔aiHistory 派生；pet↔settings.pet 镜像；context 由 Web 授权范围生成","recentHistory.at(ms)；无其他时间","硬重置仅清 recentHistory，其余保留；clearHistoryAndUsage 同","prefs 无版本","明文且含 context 个人上下文与聊天摘要；派生副本不同步风险；清空数据残留隐私；不单独导出","无","高（context 可能含多模块个人摘要）","context≤120000 字符；recentHistory≤30；pet 8 参数","否","仅 recentHistory 清；config 其余不清","不迁移 context/recentHistory；仅可选映射 overlayAnim；pet/baseUrl/model 以 settings 为准重新生成","不直接入表；Stage16 配置由 preferences 生成","高（隐私残留）","已确认（源码静态）；context 实际长度/内容待真机只读确认（不打印正文）","AiOverlayStore.kt；syncAiOverlayState 4845–4900；clearHistoryAndUsage"
"E23","10 AI 助手","cike_secure API Key 密文 + Keystore 别名","SharedPreferences cike_secure.xml（iv/ciphertext/version）+ Android Keystore alias cike.ai.key.v1","Base64 密文 + Keystore AES/GCM 密钥","iv(Base64), ciphertext(Base64, AES/GCM/NoPadding), version(int=1)；密钥材料在系统 Keystore","prefs 3 键；Keystore alias","被 HostBridge.getAiKey/setAiKey/hasAiKey/clearAiKey 使用；备份/恢复不覆盖本机 Key","无时间字段","clearAiKey 删除；硬重置失败则中止；无软删","version=1（密文格式版本）","不可导出跨机解密；旧明文 aiKey 可能在 localStorage 残留；若错误导出密文到迁移包属于无效敏感数据","无","极高（API 凭据）","1 个 Key","否（备份显式删除 aiKey）","是（clearAiKey）","绝不迁移；Stage16 用户重输并存新 Keystore 别名","不建表；Stage16 Keystore + 加密偏好","高","已确认（源码静态）；是否存在明文残留待真机验证","SecureSecretStore.kt；migrateLegacyAiKey 4766–4780；buildBackup 1946–1948；hardReset 2438–2449"
"E24","10 AI 助手","cike_ai_overlay_runtime 运行态","SharedPreferences cike_ai_overlay_runtime.xml（desired/last_error）","SharedPreferences 键值","desired(bool 期望开启), last_error(string 诊断)","prefs 键","悬浮窗服务启动恢复读取；与 settings/window 独立","无时间字段","硬重置不清；不迁移","无","清空残留；诊断字符串可能含路径/错误细节；瞬态不宜迁移","无","低-中","2 键","否","否","不迁移；Stage16 默认关闭悬浮窗由用户主动开启","不建表","低","已确认（源码静态）","AiOverlayService.kt（RUNTIME_PREFS）；HostBridge/AiOverlayService 相关读取"
"E25","6 手机使用","SQLite usage_daily 表","/data/data/com.cike.app/databases/cike_usage.db","SQLite 表 usage_daily（DB version 1）","package_name(TEXT), day(TEXT YYYY-MM-DD), foreground_ms(INTEGER), enter_count(INTEGER default -1), last_time_used(INTEGER nullable), updated_at(INTEGER)","PRIMARY KEY(package_name, day)","无外键；包名与系统 PackageManager 动态对应；usage_prefs 仅元数据","updated_at/last_time_used(ms)；day 本地日；无 created_at","无软删；采集时删除 >约90天旧行","SQLite DB version=1；无 onUpgrade 迁移","不在 v5 备份；hardReset 不清；90天滚动截断；权限不随迁移；高敏感","无","高（应用使用画像）","每包最多约 90 天；包数×90 行；真机实际量待验证","否","否（残留）","仅能原生补充只读导出；否则放弃；重新授予 PACKAGE_USAGE_STATS","usage_daily（复合主键 Room Entity）","高","已确认（源码静态）；真机行数/日期范围/权限待验证","UsageStatsRepository.kt（建表 263–279、采集/清理、DB version）"
"E26","6 手机使用","cike_usage_prefs 刷新元数据","SharedPreferences cike_usage_prefs.xml","SharedPreferences 键值","last_refresh(long ms), last_range(string)","prefs 键","供 UsageStatsRepository 节流/增量（非业务历史）","last_refresh(ms)","无；硬重置不清","无","不在备份；不重置可能影响 Stage16 首次刷新的增量范围","无","低-中","2 键","否","否（残留）","可选；建议 Stage16 重置为新应用首次采集或迁移初值但触发全量刷新","usage_sync_state（可选，默认重置）","低","已确认（源码静态）；last_range 具体格式待复核/真机","UsageStatsRepository.kt（PREFS 键）"
"E27","6 手机使用","cike_root_read Root 快照","SharedPreferences cike_root_read.xml","SharedPreferences 键值（snapshot 为 JSON 字符串）","enabled(bool), state(string), last_checked(ms), last_collected(ms), snapshot{collectedAt,uid,processCount,processSample[{pid,name}],foregroundServices[{packageName,component}],source,confidence,warnings[]}","prefs 键；snapshot 单快照","不与其他业务表关联（独立诊断）","last_checked/last_collected/collectedAt(ms)","无历史快照（仅当前）；硬重置不清","无","高敏感（进程/服务/UID）；不在备份；清空残留；动态快照无需迁移","无","高（系统进程/服务信息）","单份快照；进程样本大小以代码上限为准（待复核）","否","否（残留）","默认不迁移；需用户明确要求才只读导出为孤立审计文件","不建表（或可选只读诊断表）","中（默认不迁则低）","已确认（源码静态）；真机内容/敏感待确认","RootReadGateway.kt；RootOutputParser.kt"
"E28","11 系统设置","cike_native_reminders 提醒计划镜像","SharedPreferences cike_native_reminders.xml","SharedPreferences（plan_json/plan_ids/focus_at/review_enabled/review_time）","plan_json(JSON 数组条目 id/triggerAt/title/body)、plan_ids(集合)、focus_at(long ms)、review_enabled(bool)、review_time(HH:mm)","prefs 键","由 settings.nativeReminders/dailyReviewEnabled/Time + 任务/目标/人生节点/专注派生；由 ReminderScheduler 读取排 Alarms","plan_json.triggerAt(ms)","取消/替换计划即更新；硬重置仅清调度留下键值","无","派生计划不能直接迁（PendingIntent/requestCode/绝对时间失效）；不在备份；硬重置残留；旧应用与16双提醒风险；条目标题/正文含敏感摘要","无","中（提醒内容可含任务/节点标题）","plan_json 条目数按业务日期计划（无硬上限说明）；1 focus_at；review_time","否","设置为空计划但 prefs 键残留","不搬旧计划；由迁移后数据重建并预览；引导通知权限；关闭旧提醒","reminder_plans / 新调度器（WorkManager/AlarmManager）","中","已确认（源码静态）；真机计划条数/内容待验证","ReminderScheduler.kt；ReminderReceiver.kt；BootReceiver.kt；hardReset 2444–2453"
"E29","11 系统设置","cike_error_log 错误日志","localStorage cike_error_log","JSON 字符串数组","客户端错误条目（错误消息/堆栈片段/上下文，具体字段以 logError 实现为准）","单键","无；诊断用","条目可能含时间字段（待复核）","有清空入口；硬重置/清空数据删除","无","可能含记录文本/请求错误/路径等敏感片段；不在业务集合；默认不迁移","无","中-高","增长上限逻辑待复核（可能累积）","是（extras.errorLog）","是","默认不迁移；如用户要求仅脱敏摘要到诊断表","不建表/可选 diagnostics（脱敏）","中","已确认键存在；内容敏感/上限待复核","logError 及 1929–1936；清理入口 7500–7565"
"E30","11 系统设置","cike_last_splash / cike_onboarded_v1","localStorage","字符串键","cike_last_splash: 上次开屏日期/时间戳字符串（按 splashFrequency 逻辑）；cike_onboarded_v1: 首开完成标记","单键","开屏/引导流程","cike_last_splash 日期相关","可被清空数据/重置删除","无","低价值状态；可重置；不迁移不影响业务","无","低","各 1 键","是（extras.splash / extras.onboarded）","是","可重置为未开屏/未引导；或迁移以保持体验","preferences（可选）","低","已确认（源码静态）","1929–1936；splash 3351–3452；maybeOnboard"
"E31","10 AI 助手","cike_overlay_account_draft_v1 悬浮窗记账草稿","localStorage","JSON 字符串","actions:[...], reply:string, at:number(ms)","单键","悬浮窗确认卡恢复；overlayDraftRestore 仅接受 10 分钟内，过期删除","at(ms)","过期自动删除；保存/取消清；硬重置清","无","临时状态；不在备份；含金额草稿；迁移不保留","无","中（财务草稿）","1 条，有效期 10 分钟","否","是（清空时 cike* 前缀删除）","不迁移（过期临时草稿）","不建表","低","已确认（源码静态）","6433–6460；overlayDraftRestore 6441–6452"
"E32","11 系统设置","legacy cike_web_v1 / cike_web_v2 旧版主数据副本","localStorage（WebView LevelDB）","JSON 字符串（旧结构）","旧版 state（结构随版本，可能缺新字段）","单键","仅当 cike_web_v3 缺失时被 loadState 读取迁移；读取后不删除","旧字段时间格式同源","无；硬重置/清空删除","旧版本号隐含在键名","长期残留形成幽灵副本；可能含旧明文 aiKey（安全）；不进入 v5 备份；误合并会回退数据","旧版可能引用旧媒体键","高（旧数据副本可能含明文 Key 与敏感历史）","最多 2 键；大小视旧数据","否（state.json 只含当前 state；extras 不含）","是（startsWith('cike')）","不读取合并；只读检测报告存在/大小；扫描是否含 aiKey；迁移前建议用户备份后不自动删除","不建表；列残留报告","中高","已确认（源码静态）；是否存在/大小待真机验证","1365–1369；loadState 2922–2945；clearAllAppData 2410–2416"
"E33","11 系统设置","cike_native_reminders / cike_ai_overlay_window 等原生偏好（概述）","SharedPreferences 多文件（详见各独立行）","SharedPreferences XML","共 7 个文件 25 键；cike_ai_overlay(3)/cike_ai_overlay_window(5)/cike_ai_overlay_runtime(2)/cike_secure(3)/cike_usage_prefs(2)/cike_root_read(5)/cike_native_reminders(5)","prefs 键","见各对象行","见各对象行","见各对象行","无（prefs 无版本）","不在 v5 备份；硬重置仅清 cike_secure 与部分 overlay 键；高敏项需默认不迁/脱敏","无（window 仅坐标）","高（cike_secure/context/root 等）","7 文件/25 键","否","仅 cike_secure(Key) 与 overlay messages/pending_usage/config.recentHistory；其余残留","按对象分别处理（见 E20–E23/E26–E28/E34/E35）","不建单一表；按 §映射分表/不迁","中高","已确认（源码静态）；实际文件/大小待真机验证","各 Kotlin 存储类；hardResetAppData 2416–2478"
"E34","12 鲸鱼娘桌面伙伴","settings.pet 角色设置","cike_web_v3.settings.pet（localStorage）","JSON 对象（8 字段）","autoCollapse,collapseSeconds(10-300),hidePercent(40-85),defaultDock(left/right),opacity(30-100),size(80-220),animStrength(40-150),animMode(full/soft/off,默认 soft)","对象键","syncAiOverlayState 同步到 cike_ai_overlay.config.pet；pet_dock 联动 window","无时间字段","无；可重置默认","无","非法值 clamp/回落默认；window.pet_dock 与 defaultDock 可能不一致；以 settings 为准","无","低","8 字段","是（state.json）","是","可迁；范围校验 + 报告差异","whale_preferences / preferences + 可选 overlay_layout","低","已确认（源码静态）","DEFAULT_STATE 2744–2796；normalizePetSettings 2782–2796；4845–4900"
"E35","12 鲸鱼娘桌面伙伴","悬浮窗窗口布局 prefs","SharedPreferences cike_ai_overlay_window.xml","SharedPreferences 键值","dock(string), collapsed(bool), bubble_x(int px), bubble_y(int px), pet_dock(string)","prefs 键","docking 与 settings.pet.defaultDock/pet_dock 联动；悬浮窗服务启动读取","无时间字段","硬重置不清；清空数据残留","无","跨设备/DPI 坐标越界不可见；不在 v5 备份；残留隐私（位置习惯）","无","低-中","5 键","否","否（残留）","默认不迁（重置安全位置/收起）；可选按新屏 clamp 后迁移并报告","overlay_layout（可选，默认不建）","低-中","已确认（源码静态）；实际坐标待真机验证","AiOverlayService.kt（WINDOW_PREFS）；HostBridge/getOverlayWindow 相关；syncAiOverlayState"
"E36","12 鲸鱼娘桌面伙伴","内置鲸鱼娘资源与角色映射","APK 资源 res/drawable-nodpi/whale_*.png（14 个）+ assets/web/whale_idle_preview.png + WhaleCharacterView.kt","PNG 图片资源；Kotlin 表情映射逻辑","14 个表情：aggrieved/angry/curious/happy/idle/jump/peek_left/peek/shy/sleep/surprised/thinking/wink/working；预览图约 203KB；View 内含更多状态别名映射（wave/stretch/ai_complete/sleepy 等）","资源文件名固定","WhaleCharacterView 根据状态选图；悬浮窗与设置页复用","无","无（运行态内存）","随 APK 版本","非用户数据；无用户自定义素材证据；需复刻映射一致性/版权自持","内置 PNG","无","14 PNG 约 2.2MB + 1 预览 PNG","非用户数据，不涉及备份","随卸载移除","不需迁移；Stage16 重新打包资产并复刻表情映射；动作状态不迁","Stage16 资源目录 + 新鲸鱼娘 View/状态映射","低","已确认（源码静态）；是否自定义素材待用户确认","WhaleCharacterView.kt”；drawable-nodpi 目录；assets/web/whale_idle_preview.png"
"E37","跨模块（多媒体）","非图片附件：视频/音频/语音/PDF/Word/TXT/其他","源码未发现任何存储/入口/权限","—","无对应选择器/表/键/权限；仅有 records 文本、账单 CSV 导出、备份 ZIP 导出、单张照片导出","—","—","—","—","—","源码无支持；如真机实际存在，属外部应用/用户另存文件，Stage15 不管理、不能迁移","无","—","无","不适用（不在 v5）","不适用","不可迁移；需用户确认真机是否存在并另行处理","不建表","待确认（高影响若存在）","未发现（源码检索）/待真机确认","AndroidManifest 权限列表；index.html 文件输入/Media/Record 检索；导出函数 6906–6950"
"E38","跨模块（备份/导出）","手动导出备份 ZIP（cike-backup v5 / 兼容 v4 JSON）","SAF 用户选择位置（应用私有目录之外，非应用数据源）","ZIP store（manifest.json/state.json/extras.json/media/NNNNNN.bin）或旧 v4 JSON","manifest: format/version=5/app/createdAt/counts/includes/media[{id,file,size,type,checksum,algo}]/failedMedia/warnings/complete；state 删 aiKey；extras: focus/recordDraft/errorLog/splash/onboarded；media 全部 files 键","非应用内主键；manifest 清单","state 内引用 photoId/bgId 校验对应 media 项","createdAt=ms","不适用","manifest.version=5；兼容 v4","120MB 媒体上限导致失败；不含原生层；媒体 base64 桥/OOM 边界；v4 无 checksum；明文敏感；文件位于外部不受控","全部 files Blob（含缩略图/孤立）","极高（完整个人数据包）","单次媒体≤120MB；v4 仅 JSON+DataURL","是（本身为备份）","非应用内文件；无自动清理","可作为迁移输入（v5；v4 降级需确认）；推荐结合原生补充导出与加密","迁移包 raw/source-backup.zip 保留/流式解析","中（完整性边界）","已确认（源码静态）；真机外部文件存在/份数待验证","exportBackup 6906–6934；buildBackup 1945–2000；1851–1886；parseBackup 2028–2145；saveBlobToDevice"
```
