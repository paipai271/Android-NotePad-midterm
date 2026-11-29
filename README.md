# NotePad

基于 Android 官方早期 NotePad 示例（`com.example.android.notepad`）改造的记事本应用。

项目原始代码来自官方数据库操作教程示例，更多原理解析可参考 [Android Sample--NotePad解析](https://blog.csdn.net/llfjfz/article/details/67638499)。

当前版本在原示例的「内容提供者 + 列表 + 编辑器」骨架上，补齐了实验要求的**时间戳显示**与**按标题/内容查询**，并额外完成**界面美化**与**笔记分类**两项附加功能。

---

## 一、功能清单

### 基本功能

- **列表同时显示标题与时间**：每条笔记显示标题（17sp 加粗）与修改时间（12sp 灰色，格式 `yyyy-MM-dd HH:mm`），按 `modified` 倒序排列，编辑后自动跳首并刷新时间。
- **按标题或内容搜索**：顶栏放大镜展开为 `SearchView`，边输入边过滤，匹配条件为 `title LIKE ? OR note LIKE ?`。
- **列表自动刷新**：注册 `ContentObserver`，新增、编辑、删除后在列表上立即体现，不需要手动重进页面。

### 附加功能

- **UI 美化**：白卡片 + 圆角 + 淡灰页面底，左侧分类色条，蓝色主题顶栏，编辑页留白与行距优化。全部使用原生 `shape` drawable，未引入 AndroidX / CardView。
- **笔记分类**：固定 5 个分类（未分类 / 工作 / 生活 / 学习 / 其他），在编辑页顶部以 chip 形式选择，列表按分类显示色条与彩色标签，顶部可按分类筛选，筛选条件与搜索关键字以 `AND` 叠加。
- **标题取正文第一行**：新建笔记时标题自动取正文第一行，不再把整段文本（含换行）拼进标题。

---

## 二、环境要求

| 项目 | 版本 / 值 |
|---|---|
| 构建工具 | Gradle（工程自带 wrapper `gradlew.bat`） |
| Gradle JDK | 17 |
| Android Gradle Plugin | 8.12.2 |
| compileSdkVersion | 23 |
| minSdkVersion | 11 |
| targetSdkVersion | 24 |
| 应用包名 | `com.example.android.notepad` |

---

## 三、构建与运行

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

---

## 四、项目结构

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
└─ build.gradle  settings.gradle  gradle.properties  gradlew.bat
```

---

## 五、数据模型

数据库文件：`note_pad.db`，版本 `user_version = 3`，由 `NotePadProvider.DatabaseHelper` 管理。

表 `notes`：

| 列名 | 类型 | 说明 |
|---|---|---|
| `_id` | INTEGER PRIMARY KEY | 主键 |
| `title` | TEXT | 标题 |
| `note` | TEXT | 正文 |
| `created` | INTEGER | 创建时间（毫秒） |
| `modified` | INTEGER | 修改时间（毫秒），列表按此倒序 |
| `category` | TEXT DEFAULT '' | 分类码，空串表示「未分类」 |

分类码存英文常量，中文显示名只放在 `strings.xml`：

| 常量 | 值 | 显示名 |
|---|---|---|
| `CATEGORY_NONE` | `""` | 未分类 |
| `CATEGORY_WORK` | `work` | 工作 |
| `CATEGORY_LIFE` | `life` | 生活 |
| `CATEGORY_STUDY` | `study` | 学习 |
| `CATEGORY_OTHER` | `other` | 其他 |

访问地址：`content://com.google.provider.NotePad/notes`，单条为 `.../notes/<id>`。

数据库升级策略：`onUpgrade` 已由原示例的「DROP TABLE 重建」改为 `ALTER TABLE notes ADD COLUMN category TEXT DEFAULT ''`，升级时保留既有笔记。

---

## 六、关键实现说明

### 1. 时间格式化

`NotesList` 的 `PROJECTION` 中包含 `modified`，通过 `SimpleCursorAdapter.ViewBinder` 把 `long` 格式化后写入条目的 `@android:id/text2`，避免在 Java 层拼接字符串。

### 2. 搜索与列表刷新

`NotesList.doSearch(String keyword)` 统一组装查询条件：

```
关键字：    (title LIKE ? OR note LIKE ?)
分类：      category = ?
两者同时：  (title LIKE ? OR note LIKE ?) AND category = ?
```

列表数据变化由 `ContentObserver` 驱动：`onResume` 注册、`onPause` 注销，回调中按当前关键字与当前分类重新查询。

> 原实现用 `managedQuery` + `changeCursor`，Activity 恢复前台时会对已被关闭的 Cursor 再次 `requery`，抛 `IllegalStateException` 崩溃。现改为普通 `query()` + 自建 `ContentObserver`。

### 3. 分类选择与保存

编辑页顶部 5 个 chip，点击更新 `mCategory` 并重绘背景（选中为该分类实心色 + 白字）。`onResume` 从 Cursor 读回 `category` 回显高亮；`updateNote()` 中统一 `values.put(COLUMN_NAME_CATEGORY, mCategory)`，因此「菜单保存」「返回键触发 onPause」两条保存路径行为一致。

### 4. 标题自动生成

`NoteEditor.updateNote()` 的 `STATE_INSERT` 分支：

```java
String firstLine = text.split("\n", 2)[0].trim();
```

仅用正文第一行生成长度不超过 30 字符的标题，超长时按空格截断。

### 5. 卡片间距

`ListView` 会忽略子 View 的 `layout_margin`，因此 `noteslist_item.xml` 最外层使用带 `padding` 的 `FrameLayout`，内层才是白卡片，从而获得真正的卡片间距与左右留白。

---

## 七、手动验收

1. **时间戳**：冷启动查看列表，每条下方为 `yyyy-MM-dd HH:mm`；编辑任意一条后返回，该条跳首且时间变化。
2. **搜索标题**：搜索 `Shopping`，只留 `ShoppingList`。
3. **搜索内容**：搜索 `eggs`（仅出现在正文），仍只留 `ShoppingList`。
4. **新建带分类**：点 ＋，输入标题与正文，选「工作」，返回后列表中该条显示蓝色色条与「工作」标签。
5. **分类回显**：再次打开该条，编辑页「工作」chip 仍为高亮。
6. **分类筛选**：点「工作」仅显示工作分类；点「未分类」仅显示没有分类的笔记；点「全部」恢复。
7. **组合查询**：选「工作」再搜 `hello` 得到交集；改选「生活」保持 `hello` 应为空，证明是 `AND`。
8. **筛选下改分类**：在「工作」筛选下把某条改成「生活」并返回，该条立即从列表消失。
9. **删除**：长按 → Delete，列表立即刷新；再搜其标题为空且不崩溃。
10. **生命周期**：Home 后切回、横竖屏切换，列表与筛选状态正常，`logcat` 无异常。

配合 adb 对照数据：

```bat
adb shell content query --uri content://com.google.provider.NotePad/notes --projection _id:title:category:modified
adb shell content query --uri content://com.google.provider.NotePad/notes --projection _id:title:category --where "category='work'"
adb shell content update --uri content://com.google.provider.NotePad/notes/5 --bind category:s:life
```

---

## 八、已知限制

1. 搜索基于 `LIKE`：英文大小写不敏感，首尾自动 `trim`，不拆词，`%` 与 `_` 会被当作通配符；搜索不匹配分类名称。
2. 分类固定 5 项，没有自定义分类、重命名或删除分类的入口。
4. 仅支持单设备本地数据库，无云同步与导入导出。

---

## 九、来源

- 原始示例：Android Open Source Project — NotePad sample
- 原理解析参考：[Android Sample--NotePad解析](https://blog.csdn.net/llfjfz/article/details/67638499)
