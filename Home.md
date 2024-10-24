# 欢迎访问源码整理器(source-codes-trim) wiki!

源码整理器是一个用于整理源码的工具，可以将源码中的注释、空行等无关内容去除，使源码更加简洁。可用于申请软件著作权、专利等。

该软件完全免费且开源，可以放心使用。

## 使用方法

1. 选择或输入你的项目根目录
![选择根目录](https://github.com/user-attachments/assets/ad3a924a-5afc-4cca-bc90-2477e9fa32b6)
2. 填写包含项，格式类同 `.gitignore` 文件，特别的，允许使用 `|` 分隔。例如： source-codes-trim 使用 ts 和 rust 开发，我需要包含 `.ts`, `.tsx` 和 `.rs` 。
![填写包含项](https://github.com/user-attachments/assets/bc830a97-5d76-42f4-b6ba-4f2c3945c2d0)
3. 填写忽略项，格式同包含项。例如：我需要忽略 `node_modules` 和 `src-tauri\target`。
![填写忽略项](https://github.com/user-attachments/assets/670bb42f-d580-4a91-ad07-ec5fbe357bec)
4. 完成填写后，点击获取文件，会在左侧显示匹配的文件树
![获取文件树](https://github.com/user-attachments/assets/da2a2a6d-4758-4bc8-94b6-19d1a09d7154)
5. 如有需要，可在文件树中继续忽略文件项（将鼠标置于文件项上，点击右侧图标）。例如：我忽略了 `vite.config.js` 文件。
![文件树忽略](https://github.com/user-attachments/assets/0b5ead13-1701-4e71-8ecd-03752fb47b76)
6. 确认无误后，点击整理源码，即可获得处理好的无空行、去注释的连续源码。在源码框右上方显示了总行数和复制按钮。
![源码汇总](https://github.com/user-attachments/assets/f437f78b-08ed-472d-bc2d-ddfc5608833c)




