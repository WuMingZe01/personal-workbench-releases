# 我的工作台 · 安装包发布

本仓库只用于公开发布 Windows 桌面应用「我的工作台」的安装包，不包含源码、构建产物归档或用户数据。

## 下载

- 适用平台：Windows x64。
- 最新版（固定地址，始终指向当前 latest）：https://github.com/WuMingZe01/personal-workbench-releases/releases/latest/download/PersonalWorkbench-Setup.exe
- 历版安装包与发布说明：https://github.com/WuMingZe01/personal-workbench-releases/releases

每个 Release 同时附带 `SHA256SUMS.txt`，记录该版本 `PersonalWorkbench-Setup.exe` 的 SHA256 摘要。

## 安装与升级

1. 升级前先备份：用应用内的备份功能导出备份，并另存一份用户数据目录 `%LOCALAPPDATA%\PersonalWorkbench` 的完整副本。不要删除该目录——程序文件可以覆盖重装，用户数据删掉无法恢复。
2. 从系统托盘图标完全退出正在运行的「我的工作台」，确认进程结束后再安装。
3. 在原来的安装路径上覆盖安装（运行下载的 `PersonalWorkbench-Setup.exe`），不要更换安装目录。

## 降级与数据库 schema

数据库 schema 会随版本变化（0.9.12 为 schema 27，0.9.13 为 schema 28）。跨 schema 降级时，先保留现有数据目录不要删除，再恢复**目标版本对应的**升级前备份。备份是某一时刻的快照，快照之后新增的数据不会出现在恢复出来的库里，请先另行导出需要保留的内容。

## 签名状态与 SHA256 校验

安装包目前**未做数字代码签名**（Authenticode 状态为未签名），Windows 可能提示「未知发布者」或 SmartScreen 警告，请自行确认来源后决定是否继续。下载后务必校验 SHA256：

```powershell
Get-FileHash .\PersonalWorkbench-Setup.exe -Algorithm SHA256
```

将结果与 `SHA256SUMS.txt` 及对应 Release 说明中的 SHA256 比对，一致后再安装。本仓库不提供自动更新，采用固定下载页手动安装。
