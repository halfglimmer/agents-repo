# 禁用旧版 Postman 的应用更新检查

本说明适用于 Windows 上的 Postman 7.36.7。处理其他版本时，先核对实际运行的版本和更新调用链。以下操作应保留当前汉化包和用户数据。

## 确认安装位置与更新入口

- 安装根目录为 `%LOCALAPPDATA%\Postman`。实际应用位于 `app-<版本>\Postman.exe`，应用包位于同一版本目录下的 `resources\app.asar`。有多个版本目录时，优先通过运行中进程的 `Path` 确认实际用的是哪一个。
- 7.36.7 在 `services/AutoUpdaterService.js` 中导出 `isAppUpdateEnabled()`。启动代码将其返回值写入 `app.isUpdateEnabled`。客户端读取该值，在更新检查初始化时为 `false` 则提前返回。帮助菜单的「检查更新」也受它控制。
- 设置里的「自动下载主要更新」控制下载策略。改名 `Update.exe` 会影响更新程序的调用，应用内检查仍可运行。

## 备份与修改

1. 正常退出 Postman，确认没有 `Postman.exe` 进程。复制当前 `app.asar` 为 `app.asar.before-disable-updates-<yyyyMMdd-HHmmss>`，用 PowerShell 的 `Get-FileHash -Algorithm SHA256` 比较两者。保留已经存在的 `app.asar.bak`。它可能来自汉化工具，与当前包内容不同。
2. 在临时目录中使用可用的 Node.js 和 ASAR 命令行工具，执行 `asar extract <当前包> <解包目录>`。仅修改 `services/AutoUpdaterService.js` 中的 `isAppUpdateEnabled`，把原来的返回语句改为 `return false;`。7.36.7 的原语句为 `return _getInstallationType() !== LINUX_SNAP;`。
3. 执行 `asar pack <解包目录> <新包路径>`，将新包写到单独的临时路径。若原包有 `app.asar.unpacked` 或未打包条目，保留原来的解包布局和对应文件。检查新包可以读取，确认目标函数已修改，再用新包替换安装目录里的 `app.asar`。
4. 可以用 Node.js 对 ASAR 做等长修改，省去整包解压。按包头中目标文件的偏移和长度定位，只修改该文件中的唯一目标语句，用空格补齐原字节长度。如果该条目带有 `integrity`，同步重算文件 SHA-256 和各块的哈希。先在副本中修改并验证，再替换安装包。

## 验证与恢复

- 通过平时的入口启动 Postman，确认主窗口正常、汉化仍在，并检查是否还有启动更新弹窗。可查看 `%APPDATA%\Postman\logs` 中本次启动的记录。7.36.7 可能记录 `Updater bailed! Running on Snap!`，这是该禁用分支写死的日志文案，Windows 下也可能出现。
- 如果仍有弹窗，记录标题和按钮文字，并检查本次启动日志。主进程的更新处理器仍可能初始化，单凭初始化日志无法判断是否执行了检查。
- 恢复时先退出 Postman，再用该次操作对应的 `app.asar.before-disable-updates-*` 覆盖 `resources\app.asar`。保留备份，并核对恢复后的 SHA-256 与备份一致。
- 2026-12-06 的本机备份为 `app-7.36.7\resources\app.asar.before-disable-updates-20261206-191400`。当时已核对备份哈希，修改前后的包均未能从自动化会话打开主窗口，弹窗效果需要在桌面正常启动后确认。
