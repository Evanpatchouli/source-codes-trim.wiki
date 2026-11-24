# 源码整理器使用指南

源码整理器可以把项目中的多个文件按指定顺序拼成一份文本，并清理源码中的普通注释和空行，方便准备软件著作权等所需的源码材料。项目免费开源，采用 MIT 许可证。[项目仓库](https://github.com/Evanpatchouli/source-codes-trim)

## 下载与安装

v1.0.0 提供以下 Windows x64 下载包。先解压 ZIP，再运行其中的程序。

| 下载包 | 用法 |
| --- | --- |
| [便携版 ZIP](https://github.com/Evanpatchouli/source-codes-trim/releases/download/v1.0.0/source-codes-trim_1.0.0_x64_windows_10_portable.zip) | 解压到选定的目录，直接运行 `source-codes-trim.exe`。 |
| [EXE 安装版 ZIP](https://github.com/Evanpatchouli/source-codes-trim/releases/download/v1.0.0/source-codes-trim_1.0.0_x64_windows_10_nsis.zip) | 运行 `source-codes-trim_1.0.0_x64-setup.exe`，按安装向导操作。 |
| [MSI 安装版 ZIP](https://github.com/Evanpatchouli/source-codes-trim/releases/download/v1.0.0/source-codes-trim_1.0.0_x64_windows_10_msi.zip) | 运行 `.msi` 文件，使用 Windows Installer 安装。 |

三个包内的程序均使用项目自签名证书并附有 Sectigo 时间戳。Windows 可能显示“未知发布者”。如需核对下载文件，可在下载目录运行 `Get-FileHash .\文件名.zip -Algorithm SHA256`，将文件名换成实际下载的名称，与发行页上同名 ZIP 的 SHA-256 比较。[v1.0.0 发行说明与校验值](https://github.com/Evanpatchouli/source-codes-trim/releases/tag/v1.0.0)

## 第一次整理源码

1. 点击 **选择目录**，或在 **路径** 框输入项目根目录的绝对路径。
2. 填写 **包含** 和 **排除**，然后点 **获取文件**。两栏都留空会列出所有可扫描文件。勾选 **去除空文件夹** 可隐藏筛选后为空的目录。
3. 在左侧文件树中，用眼睛按钮排除不需要的文件或目录，拖动手柄调整顺序。
4. 点击 **整理源码**。右侧会显示处理的文件数、完整结果的行数和源码正文。确认结果后，点 **复制**，或在大结果预览中点 **导出完整内容**。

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
- 修改根目录或筛选条件后，重新点 **获取文件**。重新获取会恢复默认扫描顺序，并清除文件树中的手动排除。

## 文件树顺序就是拼接顺序

初次扫描时，同级目录在前，文件在后，同类按名称排列。拖动行左侧的手柄，**蓝线**表示插在目标行之前或之后，**目录中央的蓝框**表示追加到该目录的末尾。移动目录时，子项一起移动。也可以用键盘聚焦手柄，按 `Alt + ↑` 或 `Alt + ↓` 调整同级顺序。

下图将根目录的 `main.ts` 拖到 `src` 目录的上方。

![把 main.ts 拖到 src 行上缘，蓝线标出松手后的插入位置](https://raw.githubusercontent.com/wiki/Evanpatchouli/source-codes-trim/images/v1-drag-order.png)

整理时从树顶向下读取文件，遇到目录先处理其子项，再继续下一行。**即使目录已折叠，其中选中的文件也会按序参与拼接。** 拖动调整的是本次输出顺序，文件始终从原磁盘路径读取。

眼睛按钮可排除一个文件或整棵子树。重新包含目录后，子项会恢复各自的选择。调整顺序或选择会清空旧预览，再点 **整理源码** 即可生成新结果。

示例中调整后的拼接顺序为 `main.ts` → `src/message.ts` → `src/print.ts`。右侧正文按这个顺序排列。

![整理结果按 main.ts、src/message.ts、src/print.ts 的顺序拼接](https://raw.githubusercontent.com/wiki/Evanpatchouli/source-codes-trim/images/v1-trim-result.png)

## 清理、复制和导出

整理器识别 JavaScript、JSX、TypeScript、TSX、Rust、Python、C 和 C++。例如，字符串里的 `https://` 和 Python 的整除符 `//` 都会保留。其他格式的有效 UTF-8 文本，以及无法可靠解析的源码，会按原文拼接。

| 完整结果的大小 | 右侧操作 |
| --- | --- |
| 不超过 256 KiB | 显示完整正文，**复制** 会复制全部内容。 |
| 超过 256 KiB | 界面显示开头部分。**复制预览** 复制这段预览的全部文本，**导出完整内容** 将全文保存到所选文件。 |

行数始终按完整结果统计。如需保留大结果，请在调整文件树、重新整理或清除结果前完成导出。

若文件数少于预期，展开 **扫描跳过** 或 **整理跳过** 查看路径和原因。前者列出扫描中遇到的链接、特殊文件或无法读取的条目，后者列出读取失败、编码不是有效 UTF-8 或含有空字节的文件。

日后要检查版本，从标题栏的应用菜单选择 **检查更新**。发现新版后，点击 **前往下载** 可打开项目的 GitHub 发布页。
