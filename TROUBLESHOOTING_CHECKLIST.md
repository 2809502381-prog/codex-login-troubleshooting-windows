# Codex / OpenAI 桌面端登录问题排查清单

这份清单用于 Windows 上 Codex / OpenAI 桌面端登录问题的初步排查。它不是官方流程，也不是通用修复方案。

## 基础确认

1. 确认客户端类型。

   先确认你遇到问题的是哪一种：

   - Codex 桌面端
   - Codex CLI
   - IDE 插件
   - ChatGPT / Codex 网页版

   不同客户端的登录方式、配置位置和错误原因可能不同。

2. 确认 Windows 系统版本。

   记录：

   ```text
   Windows 版本：<YOUR_WINDOWS_VERSION>
   系统架构：<x64 / ARM64>
   是否为公司或学校托管设备：<是 / 否>
   ```

3. 确认默认浏览器。

   在 Windows 设置中检查默认浏览器：

   ```text
   默认浏览器：<Edge / Chrome / Firefox / 其他>
   ```

4. 确认登录流程是 Edge 还是 Chrome 在处理。

   点击 Codex 桌面端登录后，观察实际打开的是哪个浏览器：

   ```text
   实际打开的浏览器：<Edge / Chrome / 其他 / 没有打开>
   ```

   如果没有浏览器打开，记录 Codex 桌面端是否卡住、报错或返回登录页。

5. 确认 Chrome 里的 ChatGPT 网页端能否正常登录。

   在 Chrome 中单独打开 ChatGPT 网页端，确认：

   ```text
   Chrome 中 ChatGPT 登录状态：<正常 / 异常 / 未测试>
   ```

   如果 Codex 实际打开的是 Edge，也同样检查 Edge 中的 ChatGPT 登录状态。

6. 确认账号状态。

   检查：

   - 是否能正常登录 ChatGPT 网页端。
   - 是否需要手机、邮箱、二次验证或其他安全验证。
   - 是否切错账号。
   - 是否处于公司、学校或组织账号环境。
   - 是否有订阅、权限、地区或风控相关提示。

7. 确认 VPN/代理模式。

   记录当前模式：

   ```text
   VPN/代理状态：<关闭 / 全局 / 规则 / TUN / 系统代理 / 浏览器插件>
   ```

   注意区分：

   - 浏览器代理。
   - 系统代理。
   - VPN 客户端。
   - TUN 模式。
   - 只对某个浏览器生效的代理插件。

8. 确认精确报错信息或错误截图。

   在继续修改配置前，先保存可复现证据：

   - 错误页面标题。
   - 错误文案。
   - 发生错误的浏览器。
   - Codex 桌面端当前状态。
   - 是否出现回调失败、页面空白、登录挂起或循环登录。

   截图发布前必须打码，不能包含邮箱、账号、token、cookie、付款信息、私人 URL 或代理信息。

## 查已知问题

9. 深度修复前，先查官方文档、GitHub Issues、GitHub Discussions、Release Notes 或社区已验证方案。

   搜索时建议带上：

   ```text
   Codex Windows login <YOUR_ERROR_MESSAGE>
   Codex desktop app browser does not open Windows
   Codex login hangs Windows
   Codex GitHub Issues auth Windows
   Codex release notes Windows login
   ```

   优先看：

   - OpenAI 官方文档。
   - OpenAI Help Center。
   - openai/codex GitHub Issues。
   - openai/codex GitHub Discussions。
   - Release Notes。
   - 有复现步骤和版本号的社区方案。

   不要把没有来源的博客或短视频当成确定结论。

## 最后再做高成本操作

10. 最后才考虑重装、改系统设置、改深层网络配置。

   在做这些操作前，先确认已经记录：

   - 当前 Codex 版本。
   - 当前 Windows 版本。
   - 默认浏览器。
   - 实际处理登录的浏览器。
   - Chrome / Edge 的 ChatGPT 网页端登录状态。
   - VPN/代理模式。
   - 精确错误信息或截图。

   高成本操作包括：

   - 重装 Codex。
   - 删除本地配置目录。
   - 清理浏览器全部数据。
   - 修改注册表。
   - 改系统默认应用关联。
   - 改 VPN/TUN/证书/系统代理深层配置。

   每次只改一个变量，改完立即复测并记录结果。

## 记录模板

```text
日期：<YYYY-MM-DD>
Codex 客户端类型：<桌面端 / CLI / IDE 插件 / 网页版>
Codex 版本：<YOUR_CODEX_VERSION>
Windows 版本：<YOUR_WINDOWS_VERSION>
默认浏览器：<YOUR_DEFAULT_BROWSER>
实际登录浏览器：<ACTUAL_AUTH_BROWSER>
Chrome ChatGPT 状态：<OK / ERROR / NOT_TESTED>
Edge ChatGPT 状态：<OK / ERROR / NOT_TESTED>
账号状态：<OK / NEEDS_VERIFICATION / UNKNOWN>
VPN/代理模式：<YOUR_PROXY_MODE>
精确错误：<YOUR_ERROR_MESSAGE>
已尝试动作：<WHAT_YOU_TRIED>
最终结果：<RESULT>
```
