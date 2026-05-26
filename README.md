# Windows 上 Codex 桌面端登录/本地配置排障记录

> 免责声明：这是一次个人排障案例记录，不是 OpenAI 官方教程，也不代表 OpenAI 对本问题给出了官方排障结论。不同版本、账号状态、网络环境和客户端类型可能导致完全不同的结果。

## 背景

我之前在 Windows 上使用 Codex 桌面端时遇到登录/本地配置问题。排障早期，我把注意力过多放在 VPN、代理、网络连通性上，并重复做了一些低收益动作。

后来复盘发现，真正应该更早检查的是一些低成本基础变量：登录流程到底由哪个浏览器处理、系统默认浏览器是什么、Chrome 和 Edge 的登录状态是否一致、ChatGPT 网页端是否已经正常登录、账号/session 是否异常，以及是否有精确错误页面或截图。

## 环境

本案例的环境可以按下面格式补充：

- 系统：Windows <YOUR_WINDOWS_VERSION>
- 客户端：Codex 桌面端 <YOUR_CODEX_VERSION>
- 安装来源：<Microsoft Store / 官方下载 / 其他>
- 默认浏览器：<Edge / Chrome / 其他>
- 常用浏览器：<Edge / Chrome / 其他>
- VPN/代理：<关闭 / 全局 / 规则 / TUN / 系统代理 / 其他>
- ChatGPT 网页端登录状态：<正常 / 异常 / 未确认>

## 已脱敏案例环境

- 系统：Windows
- 客户端：Codex 桌面端
- 浏览器变量：Edge / Chrome 均参与过排查
- 网络环境：存在 VPN/代理变量
- 关键经验：不要在未确认默认浏览器、实际认证浏览器和 ChatGPT 网页端登录态前，反复修改网络配置

## 问题表现

当时的表现可以概括为：

- Codex 桌面端登录流程无法顺利完成。
- 登录过程中可能跳转到浏览器，也可能没有明显跳转。
- 不确定登录流程最终由 Edge 还是 Chrome 处理。
- ChatGPT 网页端、Codex 桌面端和本地 session 状态之间可能不一致。
- 早期没有及时保存精确错误页面、错误文案或截图，导致排障路径变长。

建议把真实现象补充为可复现步骤：

1. 打开 Codex 桌面端。
2. 点击登录或继续使用 ChatGPT。
3. 记录打开的是哪个浏览器。
4. 记录浏览器中的完整错误页面、地址栏域名和错误文案。
5. 记录 Codex 桌面端是否卡住、返回错误、还是登录成功但状态不同步。

## 我一开始尝试了什么

早期我主要围绕网络方向排查，例如：

- 反复切换 VPN/代理模式。
- 怀疑代理规则、系统代理或网络出口。
- 多次重试登录流程。
- 关注网络是否能访问 ChatGPT 或 OpenAI 相关页面。
- 可能尝试重启客户端、浏览器或系统。

这些动作并非一定无用，但在没有先确认基础变量之前，容易把排障引向高成本方向。

## 我漏掉了什么

我一开始没有足够早地确认：

- Windows 默认浏览器到底是什么。
- Codex 登录流程实际调用的是 Edge、Chrome，还是系统默认浏览器。
- Chrome 中 ChatGPT 网页端是否已经能正常登录。
- Edge 和 Chrome 的 ChatGPT 登录状态是否不同。
- 当前账号是否存在 session、风控、验证、组织或订阅状态差异。
- VPN/代理模式是否只影响某个浏览器，还是影响全局系统流量。
- 是否有精确错误页面、错误文案或截图可供比对。

## 关键发现

关键教训不是“某个浏览器一定能修复 Codex 登录”，而是：

> 在深入修改网络、系统或客户端配置之前，应该先检查低成本、可观察、可复现的基础变量。

尤其要先确认登录链路：

- Codex 桌面端发起登录。
- Windows 选择某个浏览器处理认证流程。
- 浏览器里已有或新建 ChatGPT session。
- 认证结果再回传到本地客户端。

这个链路里任何一环不同，都可能让问题看起来像“网络问题”，但实际可能是浏览器、默认应用、账号 session 或回调状态不一致。

## 什么是本案例中的“本地认证环境污染”

这里的“本地认证环境污染”不是指系统中毒，也不是指某个浏览器一定损坏，而是指 Codex 桌面端登录所依赖的本地认证链路中，可能存在配置、缓存或登录状态不一致。

在本案例中，Codex 桌面端登录需要通过浏览器完成 ChatGPT/OpenAI 认证流程。这个流程可能受到以下因素影响：

- Codex 桌面端本地配置；
- Windows 默认浏览器；
- 实际被调用的认证浏览器；
- Edge / Chrome 中不同的 ChatGPT 登录态；
- 浏览器缓存、cookie、旧 session 或异常验证状态；
- VPN/代理模式；
- 桌面端是否能正确接收浏览器认证回调。

当这些状态不一致时，问题可能表现得像网络故障，但实际排查重点可能是本地认证链路状态混乱。更准确地说，本案例可以理解为：

> 本地配置、浏览器缓存/旧登录态、默认浏览器和登录认证回调链路之间状态不一致，导致 Codex 桌面端登录认证流程无法正常闭环。

因此，排障思路不是一开始就重装 Codex 或反复切换 VPN，而是先清理和确认认证链路：

1. 确认 ChatGPT 网页端是否能正常登录。
2. 确认 Codex 登录时实际调用的浏览器。
3. 确认 Windows 默认浏览器。
4. 检查 Edge 和 Chrome 中是否存在旧 session 或异常登录态。
5. 必要时清理对应浏览器的 ChatGPT/OpenAI 登录状态。
6. 再重新发起 Codex 桌面端登录。
7. 最后才检查 VPN、代理、客户端日志和重装方案。

## 最终根因

本案例最终不是单纯 VPN 问题，也不是 OpenAI 账号本身损坏。更准确地说，本案例中的最终根因可以分成两层：

- Codex CLI 登录失败的关键原因：`%USERPROFILE%\.codex\config.toml` 或 `%USERPROFILE%\.codex\.env` 中存在旧配置/污染配置，导致 `codex login --device-auth` 的认证流程无法正常开始。
- Codex Desktop 登录失败的关键原因：`%LOCALAPPDATA%\OpenAI` 中存在旧缓存/污染缓存。CLI 登录成功后，桌面端仍然失败；重命名该目录后，桌面端重新生成干净缓存并成功登录。

这只能说明本案例中的修复点是本地 Codex 配置和桌面端缓存污染，不能推导为所有 Codex 登录问题的通用根因。

## 最终修复步骤

CLI 修复路径：

1. 备份并禁用 `%USERPROFILE%\.codex\config.toml`。
2. 备份并禁用 `%USERPROFILE%\.codex\.env`。
3. 删除 `%USERPROFILE%\.codex\auth.json`。
4. 重新运行 `codex login --device-auth`。

Desktop 修复路径：

1. 关闭 Codex / OpenAI 相关进程。
2. 重命名 `%LOCALAPPDATA%\OpenAI`，例如改为 `%LOCALAPPDATA%\OpenAI.bad-before-codex-desktop-login`。
3. 重新打开 Codex Desktop 并登录。

## 哪些排查不是最终根因

本案例中，下面这些方向都排查过，帮助缩小了范围，但不是最终解决点：

- VPN/代理模式；
- 浏览器切换；
- Cookie 或网页端登录态；
- WinHTTP；
- DNS；
- `HTTP_PROXY`、`HTTPS_PROXY`、`ALL_PROXY`；
- TUN/虚拟网卡；
- Node/npm 安装。

这些排查有助于排除问题，但不应被写成最终根因。本案例最终能闭环，是因为先清理了 Codex CLI 的旧配置/污染配置，再清理了桌面端的旧缓存/污染缓存。

## 我的绕过方法 / 我的排障路径

本案例中的有效排障路径是：

1. 先确认 Windows 默认浏览器。
2. 再确认 Codex 登录流程实际打开的是 Edge 还是 Chrome。
3. 在被调用的浏览器中，单独打开 ChatGPT 网页端并确认能正常登录。
4. 如果 Chrome 和 Edge 的状态不同，分别检查两个浏览器里的 ChatGPT 登录状态。
5. 如果网页端登录异常，先处理网页端账号/session 问题。
6. 如果浏览器登录正常，再回到 Codex 桌面端重新发起登录。
7. 如果浏览器无法被拉起，把它作为一个独立现象记录下来，再去查官方文档、GitHub Issues、GitHub Discussions 或 Release Notes。不要直接把 CLI 或其他客户端的绕过方式等同于桌面端通用修复。

可以记录为：

```text
默认浏览器：<Edge / Chrome / 其他>
实际处理登录的浏览器：<Edge / Chrome / 其他>
ChatGPT 网页端登录状态：<正常 / 异常>
Codex 桌面端登录结果：<成功 / 失败>
最终有效动作：<例如切换默认浏览器、清理某浏览器登录状态、重新登录网页端等>
```

## 通用排障原则

- 先确认客户端类型：桌面端、CLI、IDE 插件、网页版，不要混在一起排查。
- 先记录现象，再修改配置。
- 优先检查低成本变量：默认浏览器、登录浏览器、账号状态、网页端登录状态、精确错误信息。
- 修改 VPN/代理前，先确认问题是否只发生在某个浏览器或某个客户端。
- 每次只改一个变量，改完立即复测。
- 深度修复前，先查官方文档、GitHub Issues、GitHub Discussions、Release Notes 或社区已验证方案。
- 最后才考虑重装、修改系统设置、删除配置目录或调整深层网络配置。

## 这个方法可能适用的情况

这个排查思路可能适用于：

- Windows 上 Codex 桌面端登录流程异常。
- 登录过程中涉及浏览器跳转。
- Edge 和 Chrome 的登录状态不一致。
- ChatGPT 网页端能否登录尚未确认。
- 用户不确定默认浏览器或实际认证浏览器。
- 问题看起来像网络问题，但没有明确错误证据。

## 这个方法可能不适用的情况

这个方法不一定适用于：

- OpenAI 服务端故障或区域性服务异常。
- 账号被限制、需要额外验证或存在组织权限问题。
- 公司设备、企业代理、证书注入、终端安全软件限制登录回调。
- Codex 客户端版本存在已知 bug，且官方已有明确修复版本。
- CLI、IDE 插件或网页版的独立问题。
- 浏览器完全无法访问 ChatGPT 或系统网络本身不可用。

## 安全注意事项

发布排障记录前，必须删除或替换所有敏感信息：

- token、API key、OAuth code、device code。
- 代理订阅链接、代理节点地址、机场名称。
- cookie、session、浏览器本地存储内容。
- 邮箱、手机号、付款信息、账号 ID、组织 ID。
- 带有个人信息的截图。
- 私人日志、完整本地路径、私人 URL。

建议所有示例统一使用占位符：

```text
<YOUR_EMAIL>
<YOUR_TOKEN>
<YOUR_PROXY_URL>
<YOUR_ERROR_MESSAGE>
<YOUR_SCREENSHOT_REDACTED>
```

## 安全提醒

不要公开这些文件或内容：

- `%USERPROFILE%\.codex\auth.json`
- `%USERPROFILE%\.codex\.env`
- API key、token、设备码、Cookie；
- 代理订阅链接、代理节点、代理服务商后台链接；
- 真实邮箱、账号 ID、付款信息；
- 未脱敏的日志、截图或私人 URL。

`%USERPROFILE%\.codex\config.toml` 也需要谨慎处理。如果其中包含中转 URL、token、代理地址、账号相关配置或其他私有服务地址，不要原样公开。

## 参考资料与相关案例

我在整理这份个人记录前，先查了公开资料。公开资料中可以看到：

- [OpenAI Help Center 的 Codex 说明](https://help.openai.com/en/collections/14937394-codex) 可以作为 Codex 使用说明参考。
- [OpenAI Help Center: Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan) 提到使用 Codex 时需要用 ChatGPT 账号登录，并区分 Codex app、CLI、IDE extension、web 等入口。
- [openai/codex GitHub Issue #14148](https://github.com/openai/codex/issues/14148) 是一个相关登录问题案例：Windows App 点击 “Continue with ChatGPT” 后没有打开默认浏览器，登录挂起。它只能说明存在相近现象，不能证明我的问题与该 issue 是同一根因。
- GitHub Issues、GitHub Discussions、Release Notes 等适合用来查已知问题，但需要结合版本、系统、客户端类型和精确错误信息判断相关性。

这些资料只能作为排障背景，不能证明本案例中的具体做法适用于其他人的环境。
