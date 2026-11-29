# NotePad 记事本应用

基于 Android 官方早期 NotePad 示例（`com.example.android.notepad`）改造的记事本应用，《移动软件开发》期中实验的提交内容

原始工程来自 [fjnu-cse/NotePad](https://github.com/fjnu-cse/NotePad)，原理解析参考 [Android Sample--NotePad解析](https://blog.csdn.net/llfjfz/article/details/67638499)。

在保留原示例「内容提供者 + 列表 + 编辑器」骨架的前提下，完成了实验要求的**时间戳显示**与**按标题/内容查询**两项基本功能，并额外完成**界面美化**与**笔记分类**两项附加功能。

**功能速览**

- 列表同时显示标题与修改时间，按修改时间倒序，编辑后自动跳首
- 顶栏搜索框，边输入边过滤，标题或正文任一命中
- 白卡片 + 圆角 + 蓝色主题的界面美化，全部使用原生 shape 资源
- 五个固定分类，编辑页以按钮选择，列表显示分类色条与标签，支持按分类筛选
- 新建笔记标题只取正文第一行

---

## 1 实验要求

### 1.1 基本要求

实验文档规定的基本要求有两项：一是在 NoteList 界面中为每条笔记增加时间戳显示，二是添加笔记查询功能，且查询需要同时支持按标题与按内容匹配。这两项要求都落在列表界面上，因此实现时必须同时处理列表布局、数据投影与列表刷新三条链路。

### 1.2 附加功能

附加功能要求至少完成两项。本次选择「UI 美化」与「笔记分类」两项：前者重做列表卡片、主题配色与编辑页排版，后者为笔记增加固定分类并支持按分类筛选。在此基础上还附带修正了一处影响体验的原有行为——新建笔记时标题取整段正文导致换行内容混入标题，改为只取正文第一行。分类方案参考实验示意图中的笔记分类界面，采用「未分类、工作、生活、学习、其他」五个固定分类并各配一种颜色，既避免自由输入分类带来的输入成本，也便于在列表中以色条快速区分。

---

## 2 实验环境

开发与调试在 Windows 主机上完成，构建使用工程自带的 Gradle Wrapper，运行验证使用 Android Studio 自带的模拟器。具体配置见表 1。

**表 1 实验环境与工具配置**

| 项目 | 配置 |
|---|---|
| 操作系统 | Windows（64 位） |
| 开发工具 | Android Studio 2026.1.3 |
| 构建工具 | Gradle Wrapper 8.13，Android Gradle Plugin 8.12.2 |
| 构建 JDK | OpenJDK 17 |
| 编译 SDK / 最低 SDK / 目标 SDK | 23 / 11 / 24 |
| 测试设备 | Pixel_9a 模拟器，Android 17（API 37），1080×2424，420 dpi |
| 应用包名 | `com.example.android.notepad` |

---

## 3 需求分析

### 3.1 时间戳显示

原始列表条目只有一行标题，用户无法判断笔记的新旧。需求是在标题下方显示该条笔记的修改时间，并且列表继续按修改时间倒序排列。数据库中 `modified` 列以毫秒时间戳存储，若直接绑定会显示成一串数字，因此需要在适配器绑定时将其格式化为可读的日期时间。格式选定为 `yyyy-MM-dd HH:mm`，既能区分同一天内的先后，又不至于让条目过高。

### 3.2 标题与内容查询

查询要求「根据标题或内容查询」，即输入一个关键字后，标题命中或正文命中的笔记都应出现在结果中。考虑使用场景，采用边输入边过滤的即时查询，而不是输入完成后按回车才执行，这样在笔记较多时能快速缩小范围。同时需要保证清空关键字后列表完整恢复，以及在编辑、删除笔记后搜索结果能自动跟随数据变化。

### 3.3 界面美化

原始界面为系统默认的灰底列表与 Holo 风格编辑页，视觉上比较粗糙。美化目标有三点：列表改为白底卡片并留出间距，用颜色区分品牌主色；编辑页降低正文密度的压迫感，加大内边距与行距；标题栏使用统一的主色，图标保持白色以保证对比度。由于工程 `compileSdkVersion` 为 23，引入 AndroidX 或 Material 组件会与现有构建体系冲突，因此全部效果使用原生 shape drawable、颜色资源与主题样式实现，不新增任何第三方依赖。

### 3.4 笔记分类

分类需求包含三部分：编辑笔记时可以选择分类并持久保存；列表条目上能看到所属分类；列表可以按分类筛选，并且筛选能与关键字搜索同时生效。分类值需要在数据库层有稳定表示，界面上再映射为中文名称与颜色，避免中文直接入库带来的编码与迁移风险。

---

## 4 系统设计

### 4.1 总体架构

工程沿用示例原有的三层结构，未做架构重构。界面层由 `NotesList` 与 `NoteEditor` 两个 Activity 组成；数据访问层通过 `ContentResolver` 访问自定义 Authority 为 `com.google.provider.NotePad` 的 ContentProvider；存储层由 `NotePadProvider` 管理 SQLite 数据库 `note_pad.db`。

`NotesList` 继承 `ListActivity`，使用系统约定的 `@android:id/list` 作为列表容器，因此适配器可以直接使用 `SimpleCursorAdapter` 并把数据库列绑定到 `android.R.id.text1`、`text2` 等系统控件 id 上。新增的分类字段沿同一条链路传递：常量定义在契约类 `NotePad` 中，Provider 负责建表与升级，编辑页写入，列表页读取并渲染。

### 4.2 数据模型

数据库版本升级，`notes` 表在原有五列基础上增加 `category` 列，结构见表 2。`category` 使用 TEXT 类型并以空串作为默认值，空串即代表「未分类」，这样旧数据升级后无需回填即可直接使用。

**表 2 notes 表结构**

| 列名 | 类型 | 说明 |
|---|---|---|
| `_id` | INTEGER | 主键，自增 |
| `title` | TEXT | 标题，新建时取正文第一行 |
| `note` | TEXT | 正文内容 |
| `created` | INTEGER | 创建时间（毫秒） |
| `modified` | INTEGER | 修改时间（毫秒），列表按其倒序排列 |
| `category` | TEXT | 分类码，默认空串表示未分类 |

数据库文件：`note_pad.db`，`user_version = 3`；访问地址 `content://com.google.provider.NotePad/notes`，单条为 `.../notes/<id>`。

### 4.3 分类编码

分类在数据库中以英文码保存，在界面上映射为中文名称与固定颜色，对应关系见表 3。颜色同时用于列表左侧色条、分类标签文字与编辑页分类按钮的选中态，保证同一分类在各处观感一致。

**表 3 分类码、显示名与配色**

| 分类 | 常量 | 存储值 | 颜色 |
|---|---|---|---|
| 未分类 | `CATEGORY_NONE` | 空串 | `#C9CDD4` |
| 工作 | `CATEGORY_WORK` | `work` | `#4A7DFF` |
| 生活 | `CATEGORY_LIFE` | `life` | `#34C759` |
| 学习 | `CATEGORY_STUDY` | `study` | `#FF9500` |
| 其他 | `CATEGORY_OTHER` | `other` | `#AF52DE` |

### 4.4 主要文件与职责

本次改动涉及四个 Java 文件、三个布局文件、三个 drawable 资源与三个 values 资源，职责划分见表 4。

**表 4 主要文件与职责**

| 文件 | 职责 | 本次改动 |
|---|---|---|
| `NotesList.java` | 列表页：查询、绑定、筛选、刷新 | 增加时间绑定、搜索、分类筛选与列表样式 |
| `NoteEditor.java` | 编辑页：读写单条笔记 | 增加分类读写与按钮状态，标题改取第一行 |
| `NotePad.java` | 契约类：表名、列名与常量 | 新增 `category` 列名与五个分类常量 |
| `NotePadProvider.java` | 数据库创建、升级与增删改查 | 版本升级，新增列并改为增量升级 |
| `notes_list.xml` | 列表页顶层布局 | 新增筛选条与列表容器 |
| `noteslist_item.xml` | 列表条目布局 | 改为卡片、色条、标签与时间行 |
| `note_editor.xml` | 编辑页布局 | 新增分类按钮行与分隔线 |
| `colors.xml`、`styles.xml`、drawable 资源 | 配色、主题与圆角背景 | 新增 |

### 4.5 项目结构

```
NotePad/
├─ app/
│  ├─ build.gradle
│  └─ src/main/
│     ├─ AndroidManifest.xml
│     ├─ java/com/example/android/notepad/
│     │  ├─ NotesList.java          列表页：查询、搜索、分类筛选、列表刷新
│     │  ├─ NoteEditor.java         编辑页：正文编辑、分类选择、标题生成、保存
│     │  ├─ NotePad.java            Provider 契约：URI、表名、列名、分类码常量
│     │  ├─ NotePadProvider.java    内容提供者：数据库建表 / 升级 / 增删改查
│     │  ├─ TitleEditor.java        原示例的标题编辑对话框（未改动）
│     │  └─ NotesLiveFolder.java    原示例的动态文件夹（未改动）
│     └─ res/
│        ├─ layout/
│        │  ├─ notes_list.xml       列表页顶层布局（筛选条 + ListView）
│        │  ├─ noteslist_item.xml   单条笔记卡片
│        │  ├─ note_editor.xml      编辑页（分类 chip + 正文）
│        │  └─ title_editor.xml     标题编辑对话框
│        ├─ drawable/
│        │  ├─ note_card_bg.xml     白卡片 12dp 圆角 + 1dp 描边
│        │  ├─ note_label_bg.xml    分类标签圆角底
│        │  └─ chip_bg.xml          分类 / 筛选 chip 底色
│        ├─ menu/
│        │  ├─ list_options_menu.xml    列表菜单（新建、粘贴、搜索）
│        │  ├─ list_context_menu.xml    长按菜单（打开、复制、删除）
│        │  └─ editor_options_menu.xml  编辑页菜单
│        └─ values/
│           ├─ colors.xml           配色
│           ├─ styles.xml           主题（蓝色顶栏）
│           └─ strings.xml          文案（含分类中文名）
├─ docs/screenshots/                实验报告使用的运行截图
└─ build.gradle  settings.gradle  gradle.properties  gradlew.bat
```

---

## 5 基本功能的实现

### 5.1 列表条目布局改造

原始 `noteslist_item.xml` 只有一个 TextView，其 id 为 `@android:id/text1`。改为卡片式结构后，标题仍使用该 id，并在标题下方新增一行：id 为 `@android:id/text2` 的 TextView 显示时间，字号 12sp、颜色为次要文字灰，同一行右侧放置分类标签（卡片外观见 6.1 节，标签见 6.4 节）。这样做的原因是 `SimpleCursorAdapter` 默认会把 dataColumns 的第一列绑定到 text1、第二列绑定到 text2，复用系统 id 可以继续使用原有适配器构造方式，不必自定义 Adapter。

### 5.2 修改时间的格式化显示

在 `NotesList` 中把投影由原来的 `_id`、`title` 两列扩展为 `_id`、`title`、`modified`、`category` 四列，其中 `category` 列是在分类功能中追加的。定义常量 `COLUMN_INDEX_MODIFIED = 2` 指向 `modified` 列。随后通过 `SimpleCursorAdapter.ViewBinder` 拦截 text2 的绑定：读取该列的长整型值，用 `SimpleDateFormat("yyyy-MM-dd HH:mm")` 格式化后写入 TextView，并返回 `true` 表示已自行处理，避免适配器再用原始数字覆盖。由于 Provider 的默认排序为 `modified DESC`，列表天然按最近修改排序，编辑任意一条后返回列表，该条会自动跳到首位且时间刷新。

### 5.3 搜索入口

在 `list_options_menu.xml` 中新增 `menu_search` 菜单项，设置 `android:actionViewClass` 为 `android.widget.SearchView`、`showAsAction` 为 `always|collapseActionView`，图标使用系统自带的 `ic_menu_search`，快捷键为字母 s。这样搜索框直接嵌入标题栏，点击放大镜后展开为输入框，左侧出现返回箭头，输入框内显示提示语。提示语与菜单标题分别定义在 `strings.xml` 的 `search_hint` 与 `menu_search` 中，便于统一修改。

### 5.4 查询实现与列表刷新

查询逻辑集中在 `doSearch(String keyword)` 方法中。方法根据关键字是否为空拼接 selection：关键字非空时使用 `(title LIKE ? OR note LIKE ?)`，两个参数都为 `%关键字%`，实现标题或内容任一命中；关键字为空时不加该条件，等价于查询全部。cursor 通过 `ContentResolver.query` 获得，结果交给适配器的 `changeCursor` 更新界面。在 SearchView 的 `onQueryTextChange` 回调中直接调用 `doSearch`，实现边输入边过滤；清空输入框时传入空关键字，列表恢复完整。

为使搜索结果在数据变化后保持正确，在 `onResume` 中注册 `ContentObserver` 监听该 Authority 的变更，并在 `onPause` 中注销。观察者收到通知后按当前关键字重新查询，因此编辑正文、修改分类或删除笔记后返回列表，结果会立即按新数据重新计算，不需要手动下拉刷新。

> 条件组合方式：关键字 `(title LIKE ? OR note LIKE ?)`；分类 `category = ?`；两者同时生效时用 `AND` 连接。

### 5.5 崩溃缺陷与修复

第一版查询实现沿用了示例中的 `managedQuery`，并用 `changeCursor` 替换适配器的 cursor，功能测试三项（标题命中、内容命中、清空恢复）均正常，但随后出现致命崩溃：`Activity.performRestart` 抛出 `IllegalStateException`，日志为 `trying to requery an already closed cursor`。原因是 `managedQuery` 返回的是受 Activity 管理的 cursor，被 `changeCursor` 关闭后，Activity 从后台恢复时会再次对同一个 cursor 执行 `requery`，因而必然失败。该问题在「搜索后按 Home 再返回」这一常规操作下即可复现，不属于偶发问题。

修复方式是彻底去掉 `managedQuery`：适配器以 null cursor 创建，首屏数据由 `doSearch(null)` 主动加载；后续所有查询统一走 `ContentResolver.query`，cursor 的生命周期由适配器与 `ContentObserver` 共同管理。修复后重新验证标题搜索、内容搜索、清空、后台往返、编辑后自动刷新五个场景，均正常且日志无异常。

---

## 6 附加功能的实现

### 6.1 界面美化

美化分资源与页面两层。资源层新增 `colors.xml` 统一管理页面底色、卡片底色、描边色、主色、次要文字色与五个分类色；新增 `note_card_bg.xml` 与 `note_label_bg.xml` 两个 shape drawable，前者为白底加 12dp 圆角加 1dp 描边，后者为 4dp 圆角的浅色底，用于分类标签；新增 `chip_bg.xml` 用于编辑页分类按钮。`styles.xml` 中定义 `AppTheme`，继承 `Theme.DeviceDefault.Light.DarkActionBar`，把 ActionBar 背景设为主色、标题文字设为白色 19sp，并通过 `actionBarWidgetTheme` 保证菜单图标为白色；另定义 `AppThemeEditor` 为编辑页单独提供白色窗口背景。

页面层把 `noteslist_item.xml` 的最外层改为 `FrameLayout` 并设置左右 12dp、上下 5dp 的内边距，内部再放白卡片。之所以用外层内边距而不是给卡片加 margin，是因为 ListView 在测量子项时会忽略 margin，直接给卡片设 margin 无法产生间距。列表本身在 `NotesList` 中设置了页面底色、透明缓存色、取消分隔线与分隔高度，避免系统默认的灰线与色块破坏卡片效果。编辑页则把内边距由 5dp 增加到 16dp，正文字号由 22sp 调整为 18sp，并增加 8dp 行间距。

### 6.2 分类数据层

分类的数据链路从契约类开始。`NotePad.java` 中新增 `COLUMN_NAME_CATEGORY = "category"` 以及五个分类常量，常量值使用英文码。`NotePadProvider` 中把 `DATABASE_VERSION` 由 2 改为 3，`onCreate` 的建表语句增加 `category TEXT DEFAULT ''`，投影映射表同步增加该列，`insert` 时若未提供分类则写入空串。

升级策略是本步最关键的一处改动。示例原有的 `onUpgrade` 采用先 DROP TABLE 再重建的方式，一旦版本变化，用户已有笔记会全部丢失。本次改为执行 `ALTER TABLE notes ADD COLUMN category TEXT DEFAULT ''`，只增加列、不动数据。实测升级后原有 5 条笔记全部保留，`category` 均为空串，数据库 `user_version` 为 3，说明升级路径正确。

### 6.3 编辑页的分类选择

`note_editor.xml` 改为竖向 LinearLayout：顶部是横向可滚动的分类按钮行，包含未分类、工作、生活、学习、其他五个按钮，其下是一条 1dp 分隔线，再往下是原有的 `LinedEditText`，并改为 0dp 高、权重 1，使其占满剩余空间。`NoteEditor` 的投影增加 `category` 列，成员变量 `mCategory` 保存当前选中值，默认未分类；打开已有笔记时在 `onResume` 中读回该值并刷新按钮状态。

按钮状态由 `refreshChips()` 统一控制：选中的按钮使用对应分类色作实心底色、文字为白色；未选中的按钮使用浅灰底、灰色文字。背景通过 `GradientDrawable` 在运行期生成圆角矩形并设置填充色，因此不需要为每个分类各写一个 drawable。保存时在 `updateNote` 的 `ContentValues` 中写入 `category`，与标题、正文、修改时间一并提交。

### 6.4 列表的分类展示与筛选

列表页改用新的 `notes_list.xml`：顶部是六个筛选按钮（全部、未分类、工作、生活、学习、其他），下方是 id 为 `@android:id/list` 的 ListView，`NotesList` 在 `onCreate` 中通过 `setContentView` 加载该布局，仍由 `ListActivity` 自动接管列表。

条目布局的卡片内包含左侧 4dp 色条、标题、时间与右侧分类标签。色条与标签都由适配器的 ViewBinder 在绑定时处理：把分类码换算为颜色，用 `GradientDrawable` 给色条上色并设 2dp 圆角；标签显示分类中文名，文字与底色使用同一分类色；分类为空时把标签设为 `GONE`，只留灰色色条。这样同一套绑定逻辑同时解决了色条、标签与未分类三种显示情况。

筛选通过成员变量 `mSelectedCategory` 保存当前分类，六个按钮的点击事件更新该值并调用 `refreshFilters()` 刷新按钮样式，随后重新执行 `doSearch`。`doSearch` 内部把分类条件与关键字条件用 `AND` 组合：选择「全部」时不追加分类条件；选择具体分类时追加 `category = ?`；关键字条件仍为标题或内容匹配。因此「工作 + hello」只会返回同时满足两个条件的笔记，而「生活 + hello」返回空结果，验证了条件的叠加关系。

### 6.5 新建笔记标题取正文第一行

原示例在新建状态下调用 `updateNote(text, text)`，把整段正文当作标题参数传入；由于 `updateNote` 只在 title 为 null 时才自动取前 30 个字符，最终标题实际是整段文本，换行被列表的 `singleLine` 折成空格，于是出现「第一行 + 第二行」混在标题里的现象。修改为调用 `updateNote(text, null)`，并在 `STATE_INSERT` 分支中用 `text.split("\n", 2)[0].trim()` 取第一行，长度判断与截断都基于这一行。

```java
String firstLine = text.split("\n", 2)[0].trim();
int length = firstLine.length();
title = firstLine.substring(0, Math.min(30, length));
```

此后新建笔记的标题只保留第一行，编辑正文也不会再改动标题。

---

## 7 运行结果与功能验证

以下结果均来自模拟器实际运行截图，并与数据库查询结果逐一对照。测试数据为六条笔记，其中两条分别设置为「工作」与「生活」分类，其余四条保持未分类，用于覆盖分类与未分类两种展示状态。

### 7.1 列表时间戳

冷启动后列表按修改时间倒序显示，每条标题下方显示 `yyyy-MM-dd HH:mm` 格式的时间，最近修改的 test 位于首位，时间与其他条目的先后关系与数据库 `modified` 值一致，如图 1 所示。

<p align="center"><img src="docs/screenshots/fig01_list_timestamp.png" width="300"><br><strong>图 1 列表界面的标题与修改时间</strong></p>

### 7.2 按标题查询

在搜索框输入 Shop，列表只剩 ShoppingList 一条，其余条目被过滤；该笔记的正文中并不包含 Shop，说明命中来自标题列，如图 2 所示。

<p align="center"><img src="docs/screenshots/fig02_search_title.png" width="300"><br><strong>图 2 输入 Shop 后仅保留标题命中的笔记</strong></p>

### 7.3 按内容查询

清空后改输 eggs，列表同样只剩 ShoppingList。该笔记标题为 ShoppingList，不含 eggs，而正文为 milk、eggs、bread、tea，说明本次命中来自正文列，证明查询覆盖标题与内容两侧，如图 3 所示。

<p align="center"><img src="docs/screenshots/fig03_search_content.png" width="300"><br><strong>图 3 输入 eggs 后仅保留正文命中的笔记</strong></p>

### 7.4 编辑页的分类选择

进入编辑页，正文上方是五个分类按钮，未分类为默认选中状态，按钮以灰色实心显示；点击「工作」后该按钮变为蓝色实心白字，其余按钮恢复浅灰底，如图 4、图 5 所示。退出后重新打开同一条笔记，「工作」仍保持高亮，说明分类已写入数据库并在打开时正确回显。

<p align="center"><img src="docs/screenshots/fig04_editor_default.png" width="300"><br><strong>图 4 编辑页分类按钮的默认状态</strong></p>

<p align="center"><img src="docs/screenshots/fig05_editor_work.png" width="300"><br><strong>图 5 选择「工作」后的选中状态</strong></p>

### 7.5 新建笔记并指定分类

点击新建进入空白编辑页，输入标题行与正文后选择「生活」，按钮变为绿色实心，返回列表即可看到该条笔记以绿色色条与「生活」标签显示，如图 6、图 7 所示。

<p align="center"><img src="docs/screenshots/fig06_new_life.png" width="300"><br><strong>图 6 新建笔记时选择「生活」分类</strong></p>

<p align="center"><img src="docs/screenshots/fig07_list_categories.png" width="300"><br><strong>图 7 列表中的分类色条与分类标签</strong></p>

图 7 中「全部」筛选处于选中态，列表完整显示六条笔记：test 为蓝色色条与「工作」标签，LifeNote 为绿色色条与「生活」标签，其余未分类条目只显示灰色色条、不显示标签。

### 7.6 按分类筛选

点击「工作」后列表只剩 test 一条，筛选按钮变为蓝色实心，说明分类筛选独立生效，如图 8 所示。

<p align="center"><img src="docs/screenshots/fig08_filter_work.png" width="300"><br><strong>图 8 按「工作」分类筛选后的列表</strong></p>

### 7.7 分类与关键字叠加

在「工作」筛选下输入 hello，结果仍为 test 一条，因为 hello 只出现在该条正文中，两个条件同时满足；改点「生活」后结果为空，因为 LifeNote 的正文为 LifeNote 与 buy 两行，不含 hello，如图 9、图 10 所示。同一关键字在不同分类下得到不同结果，说明分类条件与关键字条件是以 `AND` 关系组合，而不是相互覆盖。

<p align="center"><img src="docs/screenshots/fig09_work_hello.png" width="300"><br><strong>图 9 「工作」分类下搜索 hello 的结果</strong></p>

<p align="center"><img src="docs/screenshots/fig10_life_hello_empty.png" width="300"><br><strong>图 10 「生活」分类下搜索 hello 的结果为空</strong></p>

### 7.8 横竖屏与生命周期

旋转设备后筛选条与卡片按新宽度重新布局，列表内容与筛选状态保持，如图 11 所示；按 Home 退到后台再返回，列表与筛选状态同样保持，未出现重复查询或空白列表。

<p align="center"><img src="docs/screenshots/fig11_landscape.png" width="560"><br><strong>图 11 横屏下的列表布局</strong></p>

### 7.9 功能测试汇总

按功能点整理的主要测试用例与结果见表 5，全部用例均通过。

**表 5 功能测试用例与结果**

| 编号 | 测试项 | 操作与预期 | 结果 |
|---|---|---|---|
| T1 | 时间戳显示 | 冷启动后每条笔记显示 `yyyy-MM-dd HH:mm` 时间，按修改时间倒序 | 通过 |
| T2 | 标题查询 | 输入 Shop，只剩标题含 Shop 的笔记 | 通过 |
| T3 | 内容查询 | 输入 eggs，只剩正文含 eggs 的笔记 | 通过 |
| T4 | 清空恢复 | 点击清除按钮，列表恢复为清空前的全部笔记 | 通过 |
| T5 | 编辑后刷新 | 编辑笔记返回，该条跳至首位且时间刷新 | 通过 |
| T6 | 分类保存 | 新建笔记选「生活」，数据库中 `category` 为 life | 通过 |
| T7 | 分类回显 | 重新打开笔记，原分类按钮保持高亮 | 通过 |
| T8 | 分类筛选 | 点击「工作」，列表只剩该分类笔记 | 通过 |
| T9 | 条件叠加 | 「工作」+hello 为一条，「生活」+hello 为空 | 通过 |
| T10 | 筛选内改分类 | 在「工作」筛选下把笔记改为「生活」，返回后列表变空 | 通过 |
| T11 | 删除 | 长按选择 Delete，列表立即刷新，再按标题搜索为空 | 通过 |
| T12 | 生命周期 | Home 退后台再返回，列表与筛选状态正常 | 通过 |
| T13 | 横竖屏切换 | 旋转后布局自适应，数据不丢失 | 通过 |
| T14 | 运行日志 | 全程查看 AndroidRuntime 错误日志，无异常输出 | 通过 |

上述用例中，T9 与 T10 同时验证了界面状态与数据库状态：修改分类后通过 content query 读取该条记录的 `category` 列，返回值与界面显示一致；T6 的 `category` 为 life，T10 改为 life 后该条立即从「工作」筛选结果中消失。

---

## 8 实验总结

本次实验在 NotePad 示例上完成了两项基本要求与两项附加功能。基本功能部分打通了「数据库列—适配器绑定—界面展示」的链路，理解了 `SimpleCursorAdapter` 依赖系统控件 id 的绑定约定，以及 `ViewBinder` 在自定义格式化中的作用；查询部分则从 `managedQuery` 的失败中认识到受管 cursor 的生命周期边界，改用 `ContentResolver` 加 `ContentObserver` 后，数据变化与界面刷新形成了稳定闭环。

附加功能部分的主要收获在于旧工程的渐进式改造：在不引入新依赖的前提下，用原生 shape 与主题样式完成视觉重构；通过契约类常量、数据库版本升级与列增加，把分类能力接入原有 Provider；再以 `ViewBinder` 与筛选条件组合，让分类在列表上既可见又可筛。其中 `ALTER TABLE` 增量升级与 ListView 忽略 margin 这两处细节，都属于必须结合真实运行才能发现的问题。

当前实现仍有明显限制：查询使用 `LIKE` 做子串匹配，不支持分词与多关键字组合，且 `%` 与 `_` 会被当作通配符；分类固定为五项，不能自定义，分类筛选也不会参与搜索提示；数据仅保存在本地，尚未实现导出、备份与云同步；界面为浅色单一主题，未提供深色模式与背景更换。后续可在现有结构上增加导出为文本或 JSON、分类管理与多条件排序，并考虑把查询改为对标题与正文分别加权，以更接近印象笔记、有道云笔记等成熟产品的检索体验。

---

## 9 构建与运行

```bat
:: 构建 Debug 包
gradlew.bat :app:assembleDebug

:: 安装到已连接设备 / 模拟器
adb install -r app\build\outputs\apk\debug\app-debug.apk

:: 启动
adb shell am start -n com.example.android.notepad/.NotesList
```

产物路径：`app\build\outputs\apk\debug\app-debug.apk`

查看运行异常：

```bat
adb logcat -s AndroidRuntime:E NotePadProvider:W
```

`gradle.properties` 中的 `org.gradle.java.home` 与本机 JDK 路径相关，未纳入版本控制，换机后按本机 JDK 17 的路径自行配置；若省略该行则使用系统默认 JDK。

---

## 10 手动验收

1. **时间戳**：冷启动查看列表，每条下方为 `yyyy-MM-dd HH:mm`；编辑任意一条后返回，该条跳首且时间变化。
2. **搜索标题**：搜索 `Shopping`，只留 `ShoppingList`。
3. **搜索内容**：搜索 `eggs`（仅出现在正文），仍只留 `ShoppingList`。
4. **清空搜索**：点输入框右侧 ✕，列表恢复为全部笔记。
5. **新建带分类**：点 ＋，输入标题与正文，选「工作」，返回后列表中该条显示蓝色色条与「工作」标签。
6. **分类回显**：再次打开该条，编辑页「工作」chip 仍为高亮。
7. **分类筛选**：点「工作」仅显示工作分类；点「未分类」仅显示没有分类的笔记；点「全部」恢复。
8. **组合查询**：选「工作」再搜 `hello` 得到交集；改选「生活」保持 `hello` 应为空，证明是 `AND`。
9. **筛选下改分类**：在「工作」筛选下把某条改成「生活」并返回，该条立即从列表消失。
10. **删除**：长按 → Delete，列表立即刷新；再搜其标题为空且不崩溃。
11. **生命周期**：Home 后切回、横竖屏切换，列表与筛选状态正常，`logcat` 无异常。

配合 adb 对照数据：

```bat
adb shell content query --uri content://com.google.provider.NotePad/notes --projection _id:title:category:modified
adb shell content query --uri content://com.google.provider.NotePad/notes --projection _id:title:category --where "category='work'"
adb shell content update --uri content://com.google.provider.NotePad/notes/5 --bind category:s:life
```

---

## 11 已知限制

1. 搜索基于 `LIKE`：英文大小写不敏感，首尾自动 `trim`，不拆词，`%` 与 `_` 会被当作通配符；搜索不匹配分类名称。
2. 分类固定 5 项，没有自定义分类、重命名或删除分类的入口。
3. 仅支持单设备本地数据库，无云同步与导入导出。
4. 界面为浅色单一主题，未提供深色模式与背景更换。

---

## 12 参考来源

- 原始示例：[fjnu-cse/NotePad](https://github.com/fjnu-cse/NotePad)
- 源码解析：llfjfz，[Android Sample--NotePad解析](https://blog.csdn.net/llfjfz/article/details/67638499)
- 参考应用：[印象笔记](https://www.yinxiang.com/product/main/)、[有道云笔记](https://note.youdao.com/)
- 实验文档：福建师范大学《移动软件开发期中实验 NotePad 记事本应用》
