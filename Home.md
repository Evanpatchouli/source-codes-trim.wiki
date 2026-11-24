# 源码整理器使用指南

源码整理器可以把项目中的多个文件按指定顺序拼成一份文本，并清理源码中的普通注释和空行，方便准备软件著作权等所需的源码材料。项目免费开源，采用 MIT 许可证。[项目仓库](https://github.com/Evanpatchouli/source-codes-trim)

## 下载与安装

v1.2.2 提供以下 Windows x64 下载包。先解压 ZIP，再运行其中的程序。

| 下载包 | 用法 |
| --- | --- |
| [便携版 ZIP](https://github.com/Evanpatchouli/source-codes-trim/releases/download/v1.2.2/source-codes-trim_1.2.2_x64_windows_10_portable.zip) | 解压到选定的目录，直接运行 `source-codes-trim.exe`。 |
| [EXE 安装版 ZIP](https://github.com/Evanpatchouli/source-codes-trim/releases/download/v1.2.2/source-codes-trim_1.2.2_x64_windows_10_nsis.zip) | 运行 `source-codes-trim_1.2.2_x64-setup.exe`，按安装向导操作。 |
| [MSI 安装版 ZIP](https://github.com/Evanpatchouli/source-codes-trim/releases/download/v1.2.2/source-codes-trim_1.2.2_x64_windows_10_msi.zip) | 运行 `.msi` 文件，使用 Windows Installer 安装。 |

三个包内的程序均使用项目自签名证书并附有 Sectigo 时间戳。Windows 可能显示“未知发布者”。如需核对下载文件，可在下载目录运行 `Get-FileHash .\文件名.zip -Algorithm SHA256`，将文件名换成实际下载的名称，与发行页上同名 ZIP 的 SHA-256 比较。[v1.2.2 发行说明与校验值](https://github.com/Evanpatchouli/source-codes-trim/releases/tag/v1.2.2)

## 第一次整理源码

主窗口打开时为 **1024 × 780 逻辑像素**，这也是可调整到的最小尺寸。需要更多空间查看文件树和源码时，可以拖动窗口边缘放大，或点击标题栏的最大化按钮。

1. 点击 **选择目录**，或在 **路径** 框输入项目根目录的绝对路径。
2. 填写 **包含** 和 **排除**，然后点 **获取文件**。两栏都留空会列出所有可扫描文件。勾选 **去除空文件夹** 可隐藏筛选后为空的目录。
3. 在左侧文件树中，用眼睛按钮排除不需要的文件或目录，拖动手柄调整顺序。
4. 点击 **整理源码**。右侧会显示处理的文件数、完整结果的行数和源码正文。可用 **复制** 取用文本，或用 **导出 TXT** 保存到磁盘。

## 如何填写筛选规则

以 Tauri 项目为例，两栏可以这样填写。

**包含**

```text
*.ts | *.tsx | *.rs
```

**排除**

```text
node_modules/
/src-tauri/target/
```

- 两栏都支持换行或 `|` 分隔规则。上例会选取 TypeScript、TSX 和 Rust 文件，跳过各层的 `node_modules` 目录和项目根目录下的 `src-tauri/target`。
- 如需复用项目 `.gitignore` 中的规则，把相应条目复制到 **排除** 栏。
- **包含** 留空时从全部文件开始筛选。如果只填 `!*.test.ts`，会先去掉文件名以 `.test.ts` 结尾的文件，再应用排除栏。
- 开头的 `/` 以选中的根目录为起点，末尾的 `/` 表示只匹配目录。若选择的根目录已经是 `src-tauri`，排除其构建目录应写 `/target/`。
- 先应用包含栏，再应用排除栏。同一栏按填写顺序匹配。例如在排除栏写 `*.ts | !only.ts`，会排除 `.ts` 文件，再保留其中名为 `only.ts` 的文件。要保留子文件，其父目录须能被扫描。
- 修改筛选条件后，重新点 **获取文件**。同一项目会保留仍匹配文件的排列和手动排除，并列出这次新增和缺失的文件。

## 文件树顺序就是拼接顺序

初次扫描时，同级目录在前，文件在后，同类按名称排列。拖动行左侧的手柄，**蓝线**表示插在目标行之前或之后，**目录中央的蓝框**表示追加到该目录的末尾。移动目录时，子项一起移动。也可以用键盘聚焦手柄，按 `Alt + ↑` 或 `Alt + ↓` 调整同级顺序。

下图将根目录的 `main.ts` 拖到 `src` 目录的上方。

![把 main.ts 拖到 src 行上缘，蓝线标出松手后的插入位置](https://raw.githubusercontent.com/wiki/Evanpatchouli/source-codes-trim/images/v1-drag-order.png)

整理时从树顶向下读取文件，遇到目录先处理其子项，再继续下一行。**即使目录已折叠，其中选中的文件也会按序参与拼接。** 拖动调整的是本次输出顺序，文件始终从原磁盘路径读取。

眼睛按钮可排除一个文件或整棵子树。重新包含目录后，子项会恢复各自的选择。调整顺序或选择会清空旧预览，再点 **整理源码** 即可生成新结果。

示例中调整后的拼接顺序为 `main.ts` → `src/message.ts` → `src/print.ts`。右侧正文按这个顺序排列。

![整理结果按 main.ts、src/message.ts、src/print.ts 的顺序拼接](https://raw.githubusercontent.com/wiki/Evanpatchouli/source-codes-trim/images/v1-trim-result.png)

## 保存和重新应用整理方案

1. 获取文件、调整顺序并排除不需要的项后，点击 **保存方案**，保存为 `.sctplan` 文件。方案记录筛选条件、文件的相对路径、树的层级和排除状态。源码正文由下次整理时重新读取。
2. 下次打开应用，先选择项目当前的根目录，再点击 **打开方案**。例如把项目从 C 盘复制到 D 盘后，选择 D 盘的新目录即可恢复布局。
3. 打开增减明细，核对新增和缺失的文件。已有文件沿用保存的顺序，新文件追加到其所在目录。如果有意调整方案，完成修改后再点击 **保存方案**。方案可以放在项目目录中，扫描时会略过它。

![项目迁移到 D 盘后打开整理方案，界面列出新增的 new.ts 和缺失的 old.ts，并提供导出 TXT](https://raw.githubusercontent.com/wiki/Evanpatchouli/source-codes-trim/images/v1-1-plan.png)

## 清理、复制和导出

整理器识别 JavaScript、JSX、TypeScript、TSX、Rust、Python、C 和 C++。例如，字符串里的 `https://` 和 Python 的整除符 `//` 都会保留。其他格式的有效 UTF-8 文本，以及无法可靠解析的源码，会按原文拼接。

**核对单个文件。** 整理完成后，在左侧文件树查看每个文件对全文贡献的行号范围。点击文件名可以查看该次整理时的内容，包括超出主预览的部分。较长的文件可分段浏览。行号从 1 开始，成功处理但没有新增输出行的文件显示“0 行”。读取失败的文件列入“整理跳过”。

![文件树中 summary.ts 位于全文第 8001–8002 行，点击后可查看整理时的两行源码](https://raw.githubusercontent.com/wiki/Evanpatchouli/source-codes-trim/images/v1-2-file-range.png)

| 完整结果的大小 | 右侧操作 |
| --- | --- |
| 不超过 256 KiB | 显示完整正文，可直接复制或用 **导出 TXT** 保存全文。空结果也可导出为空文件。 |
| 超过 256 KiB | 界面显示开头部分。**复制预览** 复制预览文本，**导出 TXT** 保存完整结果。 |

行数始终按完整结果统计。如需保留大结果，请在调整文件树、重新整理或清除结果前完成导出。

**只保存部分行。** 点击 **按行导出**，选择导出方式并核对实际行数，再选择 TXT 的保存位置。**导出 TXT** 可直接保存全文。

| 方式 | 示例 |
| --- | --- |
| 全文 | 完整保存，也可用来保存零字节结果。 |
| 指定起止行 | 第 3 行至第 6 行包含首尾两行，共导出 4 行。行号必须在全文范围内。 |
| 首尾各取若干行 | 全文 10 行时，取开头 3 行和结尾 2 行，会导出第 1–3、9–10 行。改为开头 7 行、结尾 5 行时，重叠部分只写一次，共 10 行。只需开头或结尾时，另一侧可填 0。 |

导出的行按原顺序排列，保留原有的换行符。即使所选行位于 256 KiB 的预览之外，仍会从完整整理结果中提取。

![全文 10 行，选择开头 7 行和结尾 5 行，导出窗口预告去重后共 10 行](https://raw.githubusercontent.com/wiki/Evanpatchouli/source-codes-trim/images/v1-2-export.png)

## 核对跳过的文件

有跳过项时，界面会显示 **扫描跳过 N 项** 或 **整理跳过 N 项**。点击标题行任意位置即可展开明细，再点一次可收起。使用键盘时，按 `Tab` 聚焦标题，再按 `Enter` 或空格键展开或收起。

![展开跳过明细后，扫描面板列出目录链接，整理面板列出编码无效的文件](https://raw.githubusercontent.com/wiki/Evanpatchouli/source-codes-trim/images/v1-2-1-skipped.png)

- **扫描跳过** 记录获取文件时遇到的链接、特殊文件或无法读取的条目。对照明细中的完整路径，逐项核对是否漏掉了需要纳入的源码。若原因是目录不可读，恢复访问后重新点击 **获取文件**。
- **整理跳过** 记录已进入文件树、但整理时读取失败、编码不是有效 UTF-8 或含有空字节的文件。按明细中的路径找到原文件并核实原因，修正后再次点击 **整理源码**，检查该项是否仍在列表中。

日后要检查版本，从标题栏的应用菜单选择 **检查更新**。发现新版后，点击 **前往下载** 可打开项目的 GitHub 发布页。

此前版本的下载和变更记录见 [v1.2.1 跳过明细](https://github.com/Evanpatchouli/source-codes-trim/releases/tag/v1.2.1)、[v1.2.0 文件行号和按行导出](https://github.com/Evanpatchouli/source-codes-trim/releases/tag/v1.2.0)、[v1.1.0 整理方案和全文导出](https://github.com/Evanpatchouli/source-codes-trim/releases/tag/v1.1.0) 与 [v1.0.0 拖拽排序](https://github.com/Evanpatchouli/source-codes-trim/releases/tag/v1.0.0)。
