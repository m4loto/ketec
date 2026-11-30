<p align="center">
  <img src="https://ketec.top/assets/img/app-icon.png" width="96" height="96" alt="ketec">
</p>

<h1 align="center">ketec</h1>

<p align="center"><b>iPhone automation, scriptable over HTTP.</b><br>
On-device OCR · image matching · UI nodes · HID &amp; Agent modes · JavaScript / Lua / Python</p>

<p align="center">
  <a href="https://ketec.top">Website</a> ·
  <a href="https://ketec.top/start">Quick start</a> ·
  <a href="https://ketec.top/reference/http">HTTP API</a> ·
  <a href="https://ketec.top/reference/script">Script API</a> ·
  <a href="https://testflight.apple.com/join/5EDDv4vG">TestFlight</a>
</p>

---

ketec is an iPhone automation app distributed through Apple TestFlight (iOS 15+). Scripts run on the phone itself, find things on screen with on-device OCR, image matching and UI nodes, and every phone exposes an HTTP API on the local network (default port `9800`).

## Get started

1. **Install the iPhone app** from TestFlight: https://testflight.apple.com/join/5EDDv4vG
2. **Pick a run mode** in the app:
   - **HID** — an ESP32-S3 USB board acts as a real mouse and keyboard. No computer needed after setup.
   - **Agent** — no extra hardware; uses Apple's on-device test automation service. Needs a one-time activation with **ketec Activator** (below).
3. **Send your first command** from a computer on the same Wi‑Fi:

   ```sh
   curl http://<phone-ip>:9800/api/status
   curl -o screen.jpg http://<phone-ip>:9800/api/screenshot
   ```

Full walkthrough: **https://ketec.top/start**

## ketec Activator (Agent mode)

A small desktop tool that activates Agent mode over a USB cable.

| Platform | Download |
|---|---|
| macOS · Apple silicon | [ketec-activator-mac-arm64.dmg](https://github.com/m4loto/ketec/releases/latest/download/ketec-activator-mac-arm64.dmg) |
| macOS · Intel | [ketec-activator-mac-x64.dmg](https://github.com/m4loto/ketec/releases/latest/download/ketec-activator-mac-x64.dmg) |
| Windows 10/11 · x64 | [ketec-activator-win-x64-setup.exe](https://github.com/m4loto/ketec/releases/latest/download/ketec-activator-win-x64-setup.exe) |

All versions: [Releases](https://github.com/m4loto/ketec/releases). The builds are not notarized / code-signed yet — on macOS right-click → **Open**; on Windows choose **More info → Run anyway**.

## For AI assistants

Point your assistant (ChatGPT, Claude, Cursor, …) at these:

- Overview: https://ketec.top/llms.txt
- Full docs in one file: https://ketec.top/llms-full.txt
- HTTP API (OpenAPI 3.1): https://ketec.top/api/openapi.json
- Script API (JSON): https://ketec.top/api/script-api.json

---

## 中文

ketec 是通过 Apple TestFlight 分发的 iPhone 自动化 App（iOS 15+）：脚本在手机上运行，用本机 OCR、找图、界面节点定位，每台手机在局域网里提供 HTTP 接口（默认端口 9800）。

1. 从 TestFlight 安装：https://testflight.apple.com/join/5EDDv4vG
2. 选择运行模式：**HID**（ESP32-S3 USB 硬件）或 **Agent**（不需要硬件，用上面的「ketec 激活器」一次性激活）。
3. 在同一网络的电脑上执行 `curl http://<手机IP>:9800/api/status`。

快速开始：https://ketec.top/zh/start · HTTP 接口参考：https://ketec.top/reference/http.zh · 脚本 API 参考：https://ketec.top/reference/script.zh
