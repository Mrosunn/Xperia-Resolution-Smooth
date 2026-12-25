# 分辨率平滑切换改造

**Xperia 1 III · Android 13**　1.2-smooth.33　|　MroSung

在 1096×2560 与 1644×3840 之间切换，尽量保持界面、侧感条和键盘大小一致。

适配机型：XQ-BC72 国行，固件 61.2.G.0.72A。组件：`xyz.cirno.pdx234.resolution_sup`。

**[下载本地组装包](https://github.com/Mrosunn/Xperia-Resolution-Smooth/releases/download/v1.2-smooth.33/Xperia-Resolution-Smooth-1.2-smooth.33-kit.zip)** · [所需文件及版本校验](https://github.com/Mrosunn/Xperia-Resolution-Smooth/blob/v1.2-smooth.33/tools/REQUIRED.json)

此附件不能直接安装。下载同一发行页的 `assemble.py`，将自己持有的匹配文件放入 `deps` 目录，使用 Python 3 执行：

```text
python assemble.py Xperia-Resolution-Smooth-1.2-smooth.33-kit.zip deps output
```

组装只在电脑上进行，所有依赖及成品都要通过 SHA-256 校验，成功后安装 `output/XperiaResolution-1.2-smooth.33.apk`。

## 功能

- 分别使用 420 与 630 DPI，保持显示比例，切换时同步状态栏可用高度与布局。
- 此版针对侧感条与百度输入法小米版 5905 修正缩放，其他输入法版本保留原逻辑。

## 使用

1. 先保留原来的高分辨率基础模块与恢复方式。安装补充 APK，启用系统框架和系统设置作用域，需要时再勾选侧感及对应输入法。
2. 正常重启后，到「设置 → 显示 → 屏幕分辨率」选择目标档位。回退前先选择 1096×2560，停用扩展后重启。

应用侧为 smooth.33。此前确认系统过渡和启动脚本沿用 smooth.29，第三方应用所有场景并未逐一实测。

## 实机画面

**显示中的分辨率入口**

<a href="docs/images/resolution-entry.png"><img src="docs/images/resolution-entry.png" alt="显示中的分辨率入口" width="430"></a>

**两个分辨率档位**

<a href="docs/images/resolution-choice.png"><img src="docs/images/resolution-choice.png" alt="两个分辨率档位" width="430"></a>

**平滑切换工具与日志**

<a href="docs/images/resolution-tools.png"><img src="docs/images/resolution-tools.png" alt="平滑切换工具与日志" width="430"></a>
