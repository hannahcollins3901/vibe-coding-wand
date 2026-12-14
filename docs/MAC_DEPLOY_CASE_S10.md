# 糖猫词典笔 S10 魔改实战记录（macOS / M4 Mac mini）

> 本文是「Vibe Coding Wand 魔棒方案」在真实机器上的完整部署记录与踩坑总结。
> 环境：Apple M4 Mac mini（arm64）、macOS 26.5.1、Antigravity 已安装、笔端固件为魔棒版（**已刷好，本次未动笔**）。
> 结论先行：**笔不需要重刷，全部问题在电脑端**。最终可用，但权限必须按「宿主应用」给。

---

## 一、总览：这条链路是什么

```
笔（语音/触控/笔鼠）
   │  WiFi 局域网（同网段 192.168.1.x）
   ▼
Host Bridge（本机 Python 服务，8765 HTTP / 8766 TCP / 8767·8768 UDP）
   │
   ├─ 语音识别：本地 sherpa-onnx SenseVoice（离线，228M 模型）
   ├─ 文字注入：pbcopy + osascript 模拟 Cmd+V（需辅助功能权限）
   ├─ 笔鼠控制：CGEventPost（需辅助功能权限）
   └─ 大脑：Antigravity 语言服务器（LS，用其 CSRF/端口）
```

要点：**识别和注入是两件事**。识别成功 ≠ 文字能进光标；注入失败时笔屏会显示识别结果，但电脑上什么都不出现。

---

## 二、部署六阶段（本次实况）

| 阶段 | 动作 | 本次结果 |
|---|---|---|
| A | `scripts/install_mac.sh` | 依赖 + 模型 + 配置 + 启动器 + 插件全部就位 |
| B | 授辅助功能权限 | **唯一卡点**，见第四节 |
| C | 启动 Host Bridge | 必须由真实宿主启动，工具链里起的会被权限拦 |
| D | `scripts/verify_e2e.sh` | `bridge_online` / `interactive_desktop` 通过 |
| E | 笔端连 WiFi | 笔 IP 192.168.1.142，与电脑 192.168.1.143 同网段 |
| F | 五大功能实测 | 见第五节 |

安装产物：

```
~/vibe-coding-wand/
├── host-bridge/                     # Bridge 主程序
│   ├── models/sensevoice/model.int8.onnx   # 228M 离线 ASR 模型
│   └── config.json                  # 端口、按键绑定、TTS 等全部配置
├── .venv/                           # 本次自建（见坑 1）
└── START_VIBE_WAND.command          # 一键启动器
~/.gemini/config/plugins/vibe-coding-wand/   # Antigravity 插件
```

---

## 三、三个真正的坑

### 坑 1：PEP 668 —— pip 装不进系统 Python

`install_mac.sh` 直接用 pip 装依赖，撞上 uv 托管解释器的 externally-managed 限制，安装中断。

**解法**：不修改脚本逻辑，改用脚本支持的 `VIBEWAND_PYTHON` 变量，指向仓库内的独立虚拟环境。

```bash
/Users/<you>/.local/bin/python3.12 -m venv ~/vibe-coding-wand/.venv
export VIBEWAND_PYTHON=~/vibe-coding-wand/.venv/bin/python
bash ~/vibe-coding-wand/scripts/install_mac.sh
```

> 附带发现：本机所有 Python 都是 **x86_64**（跑在 Rosetta 下），M4 上没有原生 arm64 解释器。功能不受影响，但 ASR 与笔鼠会偏慢。想要更快需另建 arm64 环境，本次未做。

### 坑 2：`ls_stale: true` —— 大脑链路没打通

桥起来了但拿不到 Antigravity 语言服务器的地址和 CSRF token，状态一直是 `ls_stale: true`，额度显示不了、对话不可用。

**凭据真实来源**（不是文档里写的端口）：

```bash
cat ~/.gemini/antigravity/daemon/hub_<httpPort>.json
# 含 pid / httpPort / httpsPort / lsVersion / csrfToken
```

**手动同步**：

```bash
cd ~/vibe-coding-wand
TOKEN=$(python3 -c "import json;print(json.load(open('$HOME/.gemini/antigravity/daemon/hub_56780.json'))['csrfToken'])")
.venv/bin/python -X utf8 -u host-bridge/sync_agy_ls.py \
  --force --ls-address 127.0.0.1:56780 --csrf-token "$TOKEN" \
  --project-id outside-of-project
```

成功后 `ls_stale` 变 `false`，真实额度可拉到（本次 Gemini 4 Neon 余量正常显示）。

> 正常运行时其实不需要手动跑——插件的钩子会自动同步。手动命令只在排查时用。
> 配置文件里若残留 `localhost:59000` 这类旧地址，同步会一直失败。

### 坑 3（最关键）：辅助功能权限必须给「真正启动桥的宿主应用」

这是本次最大的时间损失点，务必照做。

**现象**

- 笔上能显示识别出的文字，电脑上什么都没有
- 笔端提示「需重启桌面桥接以输入光标」
- 桥日志 `type_text_at_cursor` 失败

**真实报错**

```bash
osascript -e 'tell application "System Events" to get UI elements enabled'
# → false

printf 'TESTOK' | pbcopy
osascript -e 'tell application "System Events" to keystroke "v" using {command down}'
# → 36:70: execution error: "System Events"遇到一个错误："osascript"不允许发送按键。(1002)
```

`1002` 就是「没有被允许模拟按键」，而且**不会弹授权窗**。

**根因与规则**

- 权限跟着**启动桥的那个 .app** 走，Python 子进程继承宿主权限。
- 从 **Antigravity 侧边栏**启动 → 只需授权 `/Applications/Antigravity.app`
- 从 **终端**启动 → 才需要授权终端（本次 macOS 26.5.1 上终端路线**完全无效**：不弹窗、不生效）
- **只授权一个**，不要一口气全加；文档明确强调这点
- 从子进程触发 `AXIsProcessTrustedWithOptions` 在 macoS 新版**不会**自动写入权限列表，必须手动点 `+` 添加

**最终生效路径（推荐，照这个做）**

1. 插件管理里确认「Vibe 魔棒」已启用（改了文件就重载插件）
2. Antigravity 左侧栏「Vibe 魔棒」面板 →「**🚀 启动 / 唤醒守护服务**」
3. 系统设置 → 隐私与安全性 → **辅助功能** → `+` → `Cmd+Shift+G` → `/Applications/Antigravity.app` → 打开开关
4. 在 **Antigravity 窗口内**按住「音量+」说话 → 首次弹「Antigravity 想要控制 System Events」→ **允许**

成功判据：`hud focus` 变成 `已输入 (xxx ms)`（本次 477.6ms）。

**排错补充**

- 只要权限变更过，就必须**重启宿主**（`Cmd+Q` 退干净 Antigravity 再开），旧进程不会继承新权限
- 权限改完没重启桥，笔端就会一直提示「需重启桌面桥接」
- 别去自建 .app 包一层（本次试过 `VibeWandBridge.app`，是弯路，已删），按文档走宿主授权即可

---

## 四、可用功能与按键（本次实测）

| 功能 | 操作 | 状态 |
|---|---|---|
| 语音写码 | 按住`音量+` 说话 → 松手贴到光标处 | ✅（任意输入框） |
| 发送/回车 | 短按`电源键` | ✅（本次改绑，`power: enter`） |
| Agent 对话 | 按住`音量-` → 松手直接发出，笔上朗读回复 | ✅ |
| 光学笔鼠 | 压住笔尖贴桌面滑动；双戳=左键；压笔尖+`音量-`=右键；压笔尖时上下滑=滚轮 | ✅ |
| HUD 六页 | 屏幕左右滑：总览 / 桌宠小反 / 实时额度 / 对话切换 / 专注 / 设置 | ✅ |
| 实时额度 | 笔上显示 `Gemini 4 Neon xx% · 重置时间` | ✅ |
| 切回原厂词典 | 设置页点「返回词典笔模式」 | ✅ |
| 切回魔棒 | `音量+``音量-` 交替 4 次 / 按住`音量-` 3 秒 / 笔尖+`音量+` 1.5 秒 | ✅ |
| 配网 / 蓝牙 | 设置页内直接操作 | ✅ |
| 触控审批（批准高危命令） | — | ❌ Windows 专属，macOS 走 Antigravity 原生界面 |
| 搜狗原厂「问百科/翻译」 | — | ❌ 需另起 sogou-revival 网关，本次未启用 |

**默认按键绑定**（`config.json` → `key_bindings.default_mode`）：

```json
{ "vol_up": "ptt_code_input", "vol_down": "ptt_agent_chat",
  "power": "enter", "tip_switch": "mouse_mode", "touch_screen": "approval_ui" }
```

> `auto_enter` 默认为 `false`：音量+ 只贴字不回车。本次改成「电源键=回车」，需要发送时短按一下。
> 注意电源键**长按**仍会触发系统关屏/关机，别长按。

---

## 五、已知限制：朗读只念约 10 秒

现象：音频对话回复念十来秒就停。

不是断线，是**文本被硬截断**，代码里两处：

```python
# host-bridge/tts_engine.py
def sanitize_spoken_text(text, max_chars: int = 160)   # 超 160 字截断
```
```rust
// pen-daemon/src/tts.rs
if out.chars().count() >= 140 { break; }               // 笔端再截到 140 字
```

中文 TTS 约 10–14 字/秒，140 字 ≈ 10–14 秒，与现象吻合。全文仍在笔屏和 Antigravity 里，未丢失。

三个可选方向（**本次决定不改，保持现状**）：

1. 保持摘要朗读（当前状态，够用）
2. 换 Edge-TTS：上限提到 240 字且音质更好，需联网（`ffmpeg` + `edge_tts` 依赖已就绪），断网自动回落到原厂离线音色
3. 真·全文朗读：需改主机 + 重编笔端 Rust 二进制并推回笔上，成本高且动到固件

当前配置：`tts_mode=pen_offline`、`auto_speak_on_stop=false`、`notify_on_complete=chime`、`speaker_volume=80`。

---

## 六、一页复制版（换机照做）

```bash
# 1. 克隆 + 建虚拟环境
git clone https://github.com/DocWorkBox/vibe-coding-wand.git ~/vibe-coding-wand
python3.12 -m venv ~/vibe-coding-wand/.venv
export VIBEWAND_PYTHON=~/vibe-coding-wand/.venv/bin/python

# 2. 安装（下载约 1GB 模型，需要能出网）
bash ~/vibe-coding-wand/scripts/install_mac.sh

# 3. 启动：从 Antigravity 侧边栏点「🚀 启动/唤醒守护服务」（不要用终端）

# 4. 授权：系统设置 → 隐私与安全性 → 辅助功能 → + → /Applications/Antigravity.app

# 5. 笔端：设置 → Wi-Fi 连到与电脑同网段（无 AP 隔离）

# 6. 验真
export VIBEWAND_PYTHON=~/vibe-coding-wand/.venv/bin/python
bash ~/vibe-coding-wand/scripts/verify_e2e.sh
```

**验真该看到的**：`bridge_online: true`、`interactive_desktop: true`、`connected: true`、`ls_stale: false`。

---

## 七、排错速查

| 症状 | 原因 | 处理 |
|---|---|---|
| 笔屏有字，电脑无字 | 宿主没拿到辅助功能权限 | 按坑 3 授权 Antigravity + 重启宿主 |
| 笔提示「需重启桌面桥接」 | 权限改过但桥是旧进程 | 重启宿主 / 重起桥 |
| `UI elements enabled = false` | 启动桥的 App 没被授权 | 只授权真正的宿主，别授权终端 |
| 报 `1002` 不允许发送按键 | 同上（自动化/辅助功能任一缺失） | 授权后 `Cmd+Q` 重开 Antigravity |
| `ls_stale: true` | LS 地址/token 缺失或配置残留旧端口 | 用 `switch_agy_ls.py` 手动同步一次 |
| 额度一直不更新 | 钩子未跑过 | 从侧边栏启动，让插件注入凭据 |
| 笔连不上（connected 恒 false） | 网段不同 / 公司网 AP 隔离 | 同一 WiFi 或改用手机热点 |
| 端口被占，新桥起不来 | 旧 python 子进程残留 | `lsof -nP -iTCP:8765 -sTCP:LISTEN` 找到 PID 再 kill（别只 kill 外壳进程） |
| 笔黑屏/无 HUD | `vibewandd` 没跑或笔关机 | 长按电源键重启笔（不丢固件） |

---

*本文为实际部署记录，非官方文档。笔端固件本次全程未修改。*
