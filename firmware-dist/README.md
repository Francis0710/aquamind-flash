# firmware-dist 固件发布目录

本目录存放烧录站（`site-flash/`）在线烧录所需的固件产物，由 **lead 在集成后填入**，worker 阶段只有占位 `manifest.json`。

## 文件清单（发布后）

| 文件 | 说明 | 烧录偏移 |
| --- | --- | --- |
| `manifest.json` | 固件清单（版本、芯片、SHA-256、分段偏移） | — |
| `merged.bin` | 合并镜像（bootloader+分区表+应用，整片 16MB 布局） | `0x0` |
| `bootloader.bin` | 引导加载器 | `0x0` |
| `partitions.bin` | 分区表 | `0x8000`（32768） |
| `firmware.bin` | 应用程序 | `0x10000`（65536） |

## manifest.json 格式（契约 §8）

```json
{
  "project": "AquaMind",
  "version": "1.0.0",
  "chip": "ESP32-S3",
  "flash_size": "16MB",
  "baud": 921600,
  "merged": { "file": "merged.bin", "offset": 0, "sha256": "<64位十六进制>" },
  "parts": [
    { "file": "bootloader.bin", "offset": 0 },
    { "file": "partitions.bin", "offset": 32768 },
    { "file": "firmware.bin", "offset": 65536 }
  ]
}
```

- 当前为**占位版**：`merged.sha256` 为空字符串，bin 文件缺失。页面检测到占位/缺失时显示「固件尚未发布」，在线烧录按钮不可用，但「本地 bin（高级）」模式仍可用。
- 页面烧录前会用 `crypto.subtle.digest('SHA-256')` 校验 `merged.bin` 与 manifest 是否一致，不一致立即中止。

## 如何生成（lead 操作）

在工作区根目录 `F:\DSH\ESP-32` 运行：

```bat
tools\make_merged.cmd
```

该脚本会：
1. 从 `firmware\aquamind\.pio\build\esp32s3\` 取 `bootloader.bin / partitions.bin / firmware.bin`（也可用参数显式指定三个文件路径）；
2. 调用 venv 内 esptool 4.8.1 `merge_bin --chip esp32s3` 生成 `merged.bin`（`--flash_mode dio --flash_freq 80m --flash_size 16MB`）；
3. 把三段 bin 复制到本目录；
4. 用 Python `hashlib` 计算 SHA-256 并覆写 `manifest.json`。

生成后刷新烧录站页面即可在线烧录。
