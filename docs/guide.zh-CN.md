# 图文操作指南

<img src="images/result-effect.jpg" alt="旧版侧刷试片对照" width="768">

[English](guide.en.md) · [完整安装说明](../README.zh-CN.md) · [注意事项](safety.zh-CN.md)

本指南对应 **v0.2 for Creality Print 7.3.3.6461**。界面截图来自旧版，仅说明操作入口；新版预设名称带 **v0.2**。每次侧刷含 5 秒风冷，以及送丝和移动时间，介意时长请勿使用。

## 1. 安装

优先按 README 的方式 A，从 **7.3.3.6461 官方 SPARKX i8 0.4 nozzle** 另存副本，只替换 **Machine G-code → Change filament G-code**。

<img src="images/machine-gcode.png" alt="换料代码粘贴位置" width="768">

带塔复制 [with-tower TXT](../gcode/Hands3DLab-Sparki8-0.4-with-tower.txt)，无塔复制 [no-tower TXT](../gcode/Hands3DLab-Sparki8-0.4-no-tower.txt)。设置 **Time flush interval = 0 秒**，并让 **Prime tower** 开关与模板一致。该开关关闭机型周期性侧刷，耗材的闲置冲刷参数仍参与换料计算。

方式 B 可直接打开同组 `*-test.3mf`，或通过下面的入口导入同组的机型、工艺和耗材三份 JSON。

<img src="images/import-configs-menu.png" alt="Import Configs 菜单" width="768">

| 文件后缀 | 用途 |
| --- | --- |
| `-printer.json` | 带塔或无塔机型，名称带 v0.2 |
| `-process.json` | 同组工艺，核对擦料塔开关 |
| `-filament.json` | 新版 Generic PLA，220°C、12 mm³/s |
| `-test.3mf` | 可重新切片的小试片 |

耗材先用已校准的温度和流量。带塔基准保留新版 **18 mm³ 预冲刷、25 mm³ 最小塔冲刷、20 分钟闲置阈值、72 mm³ 最大闲置冲刷**；不要套用旧版 0／12 参数。个人的 215°C 耗材配置应按对应耗材选择，不能当作所有 PLA 的通用温度。

## 2. 核对切片结果

重新切片，导出 G-code，找独立成行的 `; I8_SIDE_PURGE_BEGIN`，不要把文件末尾设置区的模板副本计入。两份试片各应有五段，每段送丝为 5 + 5 + 24 + 3 mm，合计 37 mm，PLA 风冷为 `G4 P5000`。

`I8_SIDE_PURGE_END` 后的返回移动与补料由新版切片器生成。带塔版应先返回塔的 XY 位置、再降 Z、再补回回抽量；无塔版保留新版官方补偿。不要手动追加一次补料。实际送丝速度应不超过所选耗材的最大体积流量。

## 3. 调整或恢复

搜索模板中的 `EDIT SIDE_PURGE_MM`，修改 `G1 E{37 - 13}` 中的 `37`，总量必须大于 13 mm。其他三段固定为 5 + 5 + 3 mm。侧刷总长度与塔上的 mm³ 体积参数分别调整。

先观察几次换色，检查是否挂料、回塔或回模型的第一条线是否缺料。v0.2 尚待实机验证。恢复原厂方案时选回官方预设并重新切片。

[7.3.3 官方更新说明](https://github.com/CrealityOfficial/CrealityPrint/releases/tag/v7.3.3) · [本地安装所对应的官方换料代码备份](../gcode/upstream/Hands3DLab-Sparki8-0.4-CrealityPrint-7.3.3.6461-default.txt)
