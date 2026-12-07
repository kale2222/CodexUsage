<img src="screenshots/app-icon.png" width="84" alt="AIUsage App 图标">

# AIUsage（订阅额度 / API 余额）

一个轻量的 macOS 菜单栏工具，抬眼就能看到 **Gemini（Antigravity）**、**Codex** 的订阅余量以及 **DeepSeek** 的 API 余额，支持在弹窗顶部分组切换服务，并随所选服务自动切换官方单色品牌标识。

**[下载 macOS App · v0.1.3 预览版](https://github.com/kale2222/CodexUsage/releases/download/v0.1.3/CodexUsage-0.1.3-macOS-arm64.zip)**

[所有版本](https://github.com/kale2222/CodexUsage/releases) · [问题反馈](https://github.com/kale2222/CodexUsage/issues)

- **DeepSeek（API 余额）**：显示可用总余额（如 `¥110.00` / `$12.50`）、充值与赠送明细及多币种余额；仅调用官方只读余额接口，不消耗模型额度，默认每 5 分钟自动刷新。
- **Gemini（Antigravity 订阅）**：显示五小时与一周余量（如 `5h 75% · 22:29`）及独立额度组（如 Claude 与 GPT 模型）；默认每 15 分钟自动刷新，打开弹窗时按需更新。
- **Codex（ChatGPT 订阅）**：支持五小时限额（`5h 72% · 22:29`）与仅周限额（`7d 86%`）；默认约每 5 分钟自动刷新，支持脱敏账号核验。
- **Claude**：订阅分组下预留入口，当前尚未接入，不会发起后台读取。
- **官方品牌图标**：四个品牌均配备 1x/2x Retina 透明底单色模板标识，自动适配浅/深色菜单栏。
- 仅对当前选中的服务执行刷新与唤醒，支持登录时启动。

订阅制百分比表示**剩余额度**，时间表示本地重置时刻；API 余额保留服务端原始精度。无需 Xcode 或自行编译。

## 界面预览

<img src="screenshots/menu.png" width="180" alt="实际菜单栏中的余量项">

<p><img src="screenshots/deepseek.png" width="310" alt="DeepSeek API 余额、明细与脱敏 Key"><img src="screenshots/gemini.png" width="310" alt="Gemini 五小时、一周与独立额度组"></p>

<p><img src="screenshots/dual.png" width="310" alt="Codex 五小时与一周额度详情"><img src="screenshots/weekly.png" width="310" alt="Codex 仅周限额、版本与脱敏账号"></p>

以上是运行中的原生 App 视图截图，使用离线演示身份与数据；截图采用纯色底方便阅读，实际浮层使用系统材质，不是 HTML 原型。

## 使用要求

- Apple Silicon Mac，macOS 26 或更新版本。
- **使用 DeepSeek API 余额**：准备有效的 DeepSeek API Key，在弹窗内粘贴保存即可（仅调用 `GET https://api.deepseek.com/user/balance`）。
- **使用 Gemini（Antigravity）**：本机已安装并登录 `agy` CLI（要求 `1.1.11` 或更新版本，本机已验证 `1.5.16`）。
- **使用 Codex**：安装官方 ChatGPT / Codex 桌面应用或 Codex CLI，并使用具有 Codex 权限的 **ChatGPT 账号登录**（不是 API Key 登录）。

本机已验证 macOS 26.5.2、官方内附 Codex `0.154.0-alpha.6.2`、`agy 1.5.16` 与 DeepSeek 官方余额接口。其他机器、组件版本及套餐仍需试用反馈。

## 安装与首次连接

1. 下载附件 **`CodexUsage-0.1.3-macOS-arm64.zip`**，解压后将 `CodexUsage.app` 拖入“应用程序”。
2. 打开本 App，点击菜单栏图标，在弹窗顶部**分组切换器**中选择服务：
   - **API 余额 → DeepSeek**：点击“配置 API Key…”，在掩码输入框中粘贴 Key 并点击“保存并检查”，即刻显示余额与明细。
   - **订阅额度 → Gemini**：首次启动默认选中 Gemini。若终端已登录 `agy`，会自动读取余量；否则在终端登录后点击“重新检查”。
   - **订阅额度 → Codex**：已有可用登录时会直接显示额度；否则点击“连接 Codex”，在官方浏览器流程中登录。点击眼睛按钮可核对完整邮箱。

请下载 Release 的 **App ZIP 附件**。`Source code (zip)` 和“Code → Download ZIP”仅包含本仓库的说明与截图，不是安装包。

<details>
<summary><strong>还没有安装官方 Codex 组件？</strong></summary>

**推荐桌面方式：**打开 [OpenAI 官方快速入门](https://developers.openai.com/codex/quickstart/)，选择 Desktop／桌面应用，下载 macOS 版本，安装到“应用程序”，启动后选择 ChatGPT 账号登录。只在浏览器登录 ChatGPT，并不代表本机已有 Codex 组件。

**已有 Homebrew 的用户也可以安装 CLI：**

```sh
brew install --cask codex
codex login
```

按浏览器提示使用 ChatGPT 账号登录，再打开本 App。这里不需要让 Codex 执行编程任务。

如果提示“未找到官方 Codex 程序”，点击“选择 Codex 程序…”，选择已安装的官方 `.app`，或官方 `codex` 可执行文件。若组件版本较旧，先更新官方应用／CLI 再重试。只选择来自官方的程序。

[官方 CLI 安装说明](https://github.com/openai/codex) · [官方登录说明](https://developers.openai.com/codex/auth/)

</details>

## 重要：按住 Command（⌘）拖动菜单栏图标

> **按住 Command（⌘），再用鼠标拖动菜单栏中的图标，就可以调整位置。**

拖到靠近时钟、容易看到的位置后松开鼠标，再松开 Command，应用会记住位置。

**使用 Hidden Bar？** 先点击箭头展开隐藏图标，再按住 **Command（⌘）**，将余量项移到**分隔线右侧的常显区**。找不到入口时，再次打开 App 也能找回详情窗口。

## 首次打开被 macOS 拦截？

当前为本地签名预览版，**尚未完成 Apple 公证**。若提示“无法验证开发者”或“Apple 无法检查此 App 是否包含恶意软件”，确认下载来自本仓库 Releases 后：

1. 尝试打开 App，然后关闭拦截提示。
2. 打开 **系统设置 → 隐私与安全性 → 安全性**。
3. 找到与 CodexUsage / AIUsage 相关的拦截记录，点击 **“仍要打开”**。
4. 按提示验证身份，并确认“打开”。

若没有相应按钮，或提示“App 已损坏”“将损坏你的电脑”，不要一概当作普通未公证提示；请重新下载并反馈具体错误。[Apple 官方说明](https://support.apple.com/zh-cn/102445)

## 账号与隐私

- **DeepSeek 数据路径**：**本 App → `https://api.deepseek.com/user/balance`**。仅调用只读余额接口，绝不调用推理/计费接口。API Key 仅保存在本机 `~/Library/Application Support/AIUsage/secrets.json`（POSIX 权限 `0600`，仅当前系统用户可读），不写入 `UserDefaults`，界面与日志仅显示脱敏前后缀（如 `sk-••••1234`），可随时在弹窗内一键更换或清除。
- **Gemini 数据路径**：**本 App → 本机 `agy` → 官方服务**。仅通过 `agy` 只读报告获取额度，不读取、复制或刷新凭据；报告不包含账号邮箱，因此不显示账号行。
- **Codex 数据路径**：**本 App → 本机官方 Codex 组件 → 官方服务**。详情默认对邮箱脱敏，点击眼睛按钮才显示完整邮箱，关闭详情、切到其他应用、重新连接或读取失败后会恢复脱敏。
- 本 App 没有开发者后端，也没有内置遥测或自动上报。

<details>
<summary><strong>登录失败、Key 无效或数据不一致怎么办？</strong></summary>

**DeepSeek：**
- 若提示“请配置有效的 DeepSeek API Key”，请检查 Key 是否已过期或被吊销，点击“更换 API Key…”更新即可。
- 账户若同时有人民币与美元余额，菜单栏优先展示非零主币种，详情页会完整列出所有币种及充值/赠送明细。

**Gemini：**
- 提示未登录或未找到 `agy` 时，请在终端确认已安装 `agy`（≥ 1.1.11）并完成登录，然后点击弹窗中的“重新检查”。

**Codex：**
- 登录取消、超时或失效时，可以重新点击“连接 Codex”。如果显示的邮箱不符，可在官方应用或通过 `codex logout && codex login` 切换后重启本 App。不要删除或上传 `auth.json` 来排障。

断网时保留上次成功数据并显示异常标记，恢复后可手动刷新。截图分享前请保持账号与 Key 脱敏。

</details>

## 更新与卸载

**更新：**在旧版弹窗中选择退出应用，下载新版 App 并替换“应用程序”中的旧副本，再打开。详情右上角可核对版本与构建号，例如 `v0.1.3 (4)`。保留原安装路径可沿用菜单栏位置、已配置 API Key 与偏好；更新后请检查“登录时启动”。

**回退：**退出当前版本，从 Releases 下载旧版，在同一位置替换后打开。

**卸载：**先关闭“登录时启动”，然后退出 App，将 App 移到废纸篓；如配置过 API Key，可先在弹窗中点击“清除 API Key”或删除 `~/Library/Application Support/AIUsage/`。卸载本工具不需要删除官方 Codex 组件、`agy` 或它们的登录凭据。

## 反馈问题

在 [Issues](https://github.com/kale2222/CodexUsage/issues) 中提供：App 版本、macOS／芯片、相关组件版本、操作步骤、错误提示及脱敏截图。

**不要提交 API Key、密码、token、`auth.json` 或完整授权 URL。**

---

本仓库仅提供 App、使用说明和截图，不公开应用源码。非 OpenAI / Google / Anthropic / DeepSeek 官方项目；相关图形标识归各自版权方所有。
