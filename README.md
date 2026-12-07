# AquaMind 烧录站（site-flash）

AquaMind（灵汐水族箱）的**公开烧录网站**：纯静态单页，浏览器 Web Serial + esptool-js 在线烧录 ESP32-S3 固件。将来部署到 GitHub Pages。

- 风格：Minimalism / Swiss Style（浅色默认 + 深色切换），设计 token 见 `docs/aquamind-contract.md` §2。
- **零运行时 CDN**：CSS 手写内联、系统字体、内联 SVG 图标；唯一外部脚本是本地 vendor 的 esptool-js。
- 简体中文文案，产品名 AquaMind。

## 目录结构

```
site-flash/
  index.html                     # 单文件页面（手写 CSS + 原生 JS ESM）
  .nojekyll                      # GitHub Pages 禁用 Jekyll
  README.md                      # 本文件
  vendor/
    esptool-js-0.7.1.bundle.js   # 从 resources/vendor 原样复制（勿改）
  firmware-dist/
    manifest.json                # 固件清单（当前为占位版，bin 由 lead 填入）
    README.md                    # 固件发布说明
```

## 功能

1. **在线烧录**：fetch manifest → 下载 merged.bin → SHA-256 校验 → `writeFlash@0x0`（921600，压缩传输，写后 MD5 校验）→ 硬复位；进度条 + 等宽日志 + 失败重试。
2. **三段烧录**：bootloader@0x0 / partitions@0x8000 / firmware@0x10000（manifest.parts）。
3. **接线面板**：保留 ESP32-S3（CyberTank v14.2）板子的接线预设和十字段自定义表单（范围校验）。默认生成 CyberTank 的 `pins …` 命令，可切换为 AquaMind 的 `set pins …`。命令可复制，也可在连接设备后通过 115200 波特率的串口发送。
4. **串口监视**：115200 读写面板（发送框 + 快捷命令 get pins / get state / help + 日志）。
5. **本地 bin 高级模式**：文件 + 偏移（默认 0x0）+ 擦除选项（红色按钮 + 二次确认）；覆盖警告醒目展示。
6. **浏览器支持检测**：无 Web Serial / 非安全上下文时禁用主按钮并说明原因；固件未发布时友好提示。
7. **主题切换**：light/dark，存 localStorage（键 `aquamind-theme`）。

## 本地预览

在工作区根目录 `F:\DSH\ESP-32` 任选其一：

```bat
:: 方式一：两站一起起服务（烧录站 :8000，控制台 :8001）
tools\serve_sites.cmd

:: 方式二：只起烧录站
python -m http.server 8000 --directory site-flash --bind 127.0.0.1
```

浏览器打开 <http://localhost:8000/>（localhost 属于安全上下文，Web Serial 可用）。

> 注意：直接双击 `index.html`（file:// 协议）**不能**烧录——Web Serial 要求 HTTPS 或 localhost，且 ESM 模块在 file:// 下会被 CORS 拦截。请务必用本地服务器预览。

## 部署到 GitHub Pages（由 lead 经用户确认后执行）

1. 准备一个 GitHub 仓库（例如 `<user>/aquamind-flash`，或 `<user>.github.io` 的子目录）。
2. 运行同步脚本（只复制文件，**不自动 push**）：

   ```bat
   tools\publish_site.cmd <本地仓库目录>
   ```

   脚本用 `robocopy /E` 把 `site-flash/` 内容同步到目标目录（保留目标 `.git`，不删除多余文件）。
3. 在目标仓库目录中人工执行（需用户确认）：

   ```bat
   git add -A
   git commit -m "发布 AquaMind 烧录站"
   git push
   ```

4. 仓库 Settings → Pages：Source 选部署分支（如 `main`）的根目录 `/ (root)`，保存。
5. 等待 Pages 构建完成，访问 `https://<user>.github.io/<repo>/`。HTTPS 下 Web Serial 正常工作。
6. 固件发布：lead 运行 `tools\make_merged.cmd` 生成 `merged.bin` 与含 SHA-256 的 `manifest.json` 后，再次同步并 push。

`.nojekyll` 已包含，确保 `vendor/` 等目录不被 Jekyll 处理。

## 已知限制

- Web Serial 仅支持桌面 Chrome / Edge 与 Android Chrome（OTG）；Firefox / Safari / iOS 不支持。
- 烧录目标固定为 ESP32-S3 · 16MB flash · DIO · 80MHz（契约 §1 硬件事实）。
- 占位 manifest（sha256 为空）时在线烧录显示「固件尚未发布」，本地 bin 模式不受影响。
- 页面不收集任何数据、无跟踪、无外部请求（除同源固件文件）。
