# Paragon Clicker

[简体中文](README.md) | [English](README.en.md)

逐板块点击巅峰盘节点的 Windows Python 图形界面工具。

本工具接收 D2Core 巅峰盘规划器链接（例如 `https://www.d2core.com/d4/planner?bd=1Tok`），直接从 D2Core 解析巅峰盘布局，然后在《暗黑破坏神4》（Diablo IV）中逐个板块点击加点。

## 上游来源与说明

- 本仓库迁移自上游仓库 [zfxsquare/paragon-clicker](https://github.com/zfxsquare/paragon-clicker)（原作者：zfxsquare）。
- 软件本体已内置简体中文界面；本次迁移未修改任何程序源码与功能逻辑。
- 本仓库主要对 GitHub 介绍页与相关用户文档进行中文化整理，用于个人自用维护与后续更新。英文原版说明完整保留在 [README.en.md](README.en.md)，便于对照上游变化。
- 原仓库的预构建可执行文件（Release 附件）与历史版本发布记录仍保留在原仓库，本仓库不搬运、不伪造 Release。
- 上游仓库当前未附带 `LICENSE` 文件，GitHub 亦未识别到许可证；本仓库不擅自补充或更改许可条款，相关版权归原作者所有。

## 环境要求

- Windows 10 或 Windows 11
- Python 3.11 及以上
- `uv`
- 以可见窗口运行的《暗黑破坏神4》（Diablo IV）

## 安装 uv

PowerShell：

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

## 安装

```bash
uv sync
```

## 运行

```bash
uv run paragon-clicker
```

## 下载预构建 EXE

- 预构建的 Windows 单文件版本由原作者发布在原仓库的 GitHub Releases 页面：<https://github.com/zfxsquare/paragon-clicker/releases>
- 下载最新的 `paragon-clicker-windows-x64.zip`
- 解压后运行 `paragon-clicker.exe`
- 使用发布版时无需安装 Python

## 软件功能

- 解析 D2Core 规划器 URL 并提取 `bd` 构筑 ID
- 直接调用 D2Core 规划器 API
- 下载巅峰盘数据定义
- 在 Python 中构建逐板块的点击序列
- 支持在屏幕上框选板块矩形区域
- 将板块矩形划分为 `21 x 21` 网格
- 按顺序点击每个目标格子的中心

## CI 与发布

- 每次推送到 `main`，GitHub Actions 都会构建 Windows 单文件可执行程序
- 推送形如 `v0.1.0` 的标签时，还会创建 GitHub Release 并上传构建出的 zip 产物

## 操作步骤

1. 粘贴 D2Core 规划器链接，例如 `https://www.d2core.com/d4/planner?bd=1Tok`
2. 点击「解析链接」（`Parse URL`）
3. 选择一个变体
4. 在「当前巅峰点」（`Current Points`）中输入你当前可用的巅峰点数
5. 点击「应用策略」（`Apply Strategy`）
6. 确认「目标进程」（`Target Process`）为 `Diablo IV.exe`
7. 从下拉列表中选择一个板块
8. 点击「选择区域」（`Select Region`）
9. 观察实时显示的 `21 x 21` 叠加预览，从板块矩形的左上角拖拽到右下角
10. 点击「预览网格」（英文原版 README 中为 `Preview Grid Clicks`），在屏幕上显示 `21 x 21` 叠加层及点击位置
11. 设置开始延迟 / 点击间隔
12. 开始点击

## 加点推进策略

- 程序会先花费最少的必要点数，连通所选的传奇节点与雕文插槽节点
- 之后，剩余点数按稀有度优先级分配给计划中的其余节点
- 稀有度更高的节点优先于稀有度更低的节点
- 为抵达更高优先级的目标，路径上所需的连接节点仍会被一并纳入

## 区域选择规则

- 所选区域必须是完整可见的板块矩形范围
- 从板块矩形左上角开始
- 到板块矩形右下角结束
- 工具会将所选矩形均匀划分为 `21 x 21` 网格
- 每次点击都落在对应网格单元的中心
- 拖拽过程中，选区叠加层会实时显示网格与目标点击点，便于对齐

## 网格叠加预览

- 「预览网格」（`Preview Grid Clicks`）会隐藏主窗口并显示全屏叠加层
- 青色线条表示 `21 x 21` 网格
- 金色圆点表示将要使用的点击中心
- 「起点」（`Start`）与「终点」（`End`）标记会突出显示第一次和最后一次点击
- 点击任意位置或按 `Esc` 可关闭叠加层并返回程序窗口

## 安全说明

- 点击前，程序会尝试激活由「目标进程」（`Target Process`）所拥有的可见窗口
- 窗口激活现在只会将焦点切换到已经可见且未最小化的目标窗口，不会还原或移动其位置
- 默认目标进程为 `Diablo IV.exe`
- 如果找不到该进程的任何可见窗口，程序会中止点击
- 内置故障保护始终启用：将鼠标移到主屏幕左上角应能中断点击
- 框选、预览与实际点击均基于物理屏幕坐标，以减少不同 Windows 设备间的 DPI 偏移问题
- 首次测试时，建议将开始延迟设得大一些，例如 `5s`
- 首次测试时，建议将点击间隔设得大一些，例如 `0.2s`

## 故障排查

### ImportError 或缺少依赖包

运行：

```bash
uv sync
```

### 程序无法激活《暗黑破坏神4》

- 在任务管理器中确认进程名确实是 `Diablo IV.exe`
- 如有需要，在程序中修改「目标进程」（`Target Process`）
- 如果《暗黑破坏神4》以管理员身份运行，请同样以管理员身份启动本工具

### 点击位置不对

- 请重新仔细框选板块区域
- 确保选中的是整个板块矩形，而不只是内部节点区域
- 确保开始点击前板块在屏幕上的位置保持不变
- 先用一个较简单的板块重新测试

### 解析器无法解析规划器链接

- 确认链接中包含 `?bd=`
- 确认该构筑在 D2Core 上仍然可以访问
- 如果是临时网络故障，请稍后重试

## 备注

- 程序会根据规划器链接直接从 D2Core 获取构筑数据与巅峰盘数据。
- 点击前，程序会尝试激活由目标进程名所拥有的可见窗口。
- 所选矩形会被均匀划分为 21x21 的逻辑网格。
- 每次点击都瞄准对应网格单元的中心。
- 点击位置基于 `rotatedCoord` 计算，因此与屏幕上已显示的巅峰盘朝向一致。
- 内置故障保护始终启用。将鼠标移到主屏幕左上角应能中止后续点击。
