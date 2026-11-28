# SPARKX i8 侧边冲刷

[English](README.md) · [Hands3DLab 软件](https://hands3dlab.com/soft)

**[v0.2 for Creality Print 7.3.3.6461](https://github.com/Hands3DLab/sparkx-i8-side-purge/releases/download/v0.2-for-CrealityPrint-7.3.3.6461/Hands3DLab-Sparki8-0.4-v0.2-for-CrealityPrint-7.3.3.6461.zip)** · 点击版本号下载 ZIP

下载包分为 `with-tower`（带塔）和 `no-tower`（无塔）。文件名中的 `0.4` 代表喷嘴直径，按自己的擦料塔设置选择对应的一组。

## 1. 为什么做侧边冲刷，有什么效果

SPARKX i8 换料后，热端仍可能残留上一种颜色，深色换浅色时尤其明显。这套方案先在侧刷处冲刷、冷却并擦料，再回到擦料塔或模型，减少混色料和挂料被带回打印区域。

v0.2 对应 **Creality Print 7.3.3.6461**，侧刷默认跟随新版官方代码，分四段送丝 **37 mm（5 + 5 + 24 + 3）**，按所选耗材的最大体积流量限制速度，PLA 风冷 **5 秒**。保留回抽卸压、三次擦料和减速离开；返塔、降 Z 和补回回抽量交给新版切片器，避免重复补料。这里的 37 mm 是耗材送入长度。

> [!WARNING]
> **时间代价。** 每次侧刷仅风冷就有 5 秒，还要加上移动、送丝及塔上的冲刷时间。换色频繁时会明显累积。介意打印时长请勿导入这套参数，具体耗时以自己的切片和实打为准。

<img src="docs/images/result-effect.jpg" alt="旧版默认换料与侧刷试片对照，下方显示各自废料" width="768">

**图 1　旧版试片对照。** 左侧默认换料的黄色网格有粉色残留，右侧使用侧刷后更连续；下方是各自的废料。这是 v0.1 阶段的实物对照，v0.2 已完成切片验证，实机效果还需要试打。

<img src="docs/images/flush.jpg" alt="侧刷废料近照" width="768">

**图 2　侧刷废料示例。** 照片用于说明侧刷排料，不能据此判断新版的实际废料量。侧刷送丝长度与擦料塔上的冲刷体积是两个参数。

## 2. 安装与验证

适用于 **SPARKX i8、0.4 mm 喷嘴、PLA、Creality Print 7.3.3.6461**。其他版本请先核对官方代码；[7.3.2 旧版下载](https://github.com/Hands3DLab/sparkx-i8-side-purge/releases/tag/v0.1-for-CrealityPrint-7.3.2)。

### 方式 A：手动替换（推荐）

**强烈建议从当前官方机型预设另存副本，只替换换料 G-code。** 这样可以保留新版的运动、温控、起止代码和回抽补偿，后续官方升级时也方便跟进。

1. 在 **Prepare** 选择官方 **SPARKX i8 0.4 nozzle**，点击铅笔，打开 **Machine G-code → Change filament G-code**，备份原字段。
2. 按擦料塔开关复制对应文件的全文：[带塔 G-code](gcode/Hands3DLab-Sparki8-0.4-with-tower.txt) · [无塔 G-code](gcode/Hands3DLab-Sparki8-0.4-no-tower.txt)。替换后用 **Save as** 另存。

<img src="docs/images/machine-gcode.png" alt="换料 G-code 粘贴位置和 Time flush interval 设置" width="768">

**图 3　粘贴位置。** 上方红框为 **Change filament G-code**。下方的 **Time flush interval 设为 0 秒**，用于关闭机型的周期性侧刷。截图来自旧版，仅用于说明入口。

**推荐设置。** 擦料塔开关与模板一致，耗材使用自己已经校准的温度和流量。新版 Generic PLA 为 **220°C、12 mm³/s**；Hyper PLA 的流量为 **18 mm³/s**。带塔时先保留新版耗材默认值：**额外预冲刷 18 mm³、塔上最小冲刷 25 mm³、闲置冲刷阈值 20 分钟、最大量 72 mm³**。不要继续套用旧版的 0／12 设置。耗材闲置冲刷会在换料时参与计算，与机型的周期侧刷开关不同。

### 方式 B：一键导入

打开对应文件夹里的 `*-test.3mf`，或通过 **File → Import → Import Configs** 同时导入同组的 `*-printer.json`、`*-process.json` 和 `*-filament.json`。选用名称带 **v0.2** 的预设，核对料槽及擦料塔开关。

<img src="docs/images/import-configs-menu.png" alt="File → Import → Import Configs 菜单" width="768">

**图 4　导入入口。** 文件名保留 `Hands3DLab-Sparki8-0.4`，末尾分别表示机型、工艺、耗材或试片。

两种方式都要**重新切片**。随附试片应有 **5 段**独立的 `; I8_SIDE_PURGE_BEGIN`，每段包含 `G1 E5`、`G1 E5`、`G1 E24`、`G1 E3`，PLA 风冷为 `G4 P5000`。先用小试片观察挂料及返回后第一条线是否正常出料。[图文操作与参数调整](docs/guide.zh-CN.md)

## 3. 风险与注意事项

- **同一实际耗材在切片前统一分配。** 模板按逻辑耗材编号判断换料。只在发送时把多个编号映射到同一物理料槽，不能消除已经生成的侧刷动作。
- **清理擦片和废料区。** 路径会到达 `X266`、`X277`。首印看护，遇到碰撞、异响或换料失败立即停机。更换固件、耗材或切片器后重新验证。
- 当前适配已通过切片检查，尚未完成 v0.2 实机验证。恢复原厂行为时，选回官方机型、工艺和耗材，再重新切片。[完整注意事项](docs/safety.zh-CN.md)

## MIT License

Copyright © 2026 Hands3DLab。原创内容采用 [MIT 许可证](https://opensource.org/license/mit)。随附上游代码沿用原许可。[Creality Print 7.3.3 源码](https://github.com/CrealityOfficial/CrealityPrint/tree/v7.3.3) · [官方更新说明](https://github.com/CrealityOfficial/CrealityPrint/releases/tag/v7.3.3)
