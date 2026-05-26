# 安全注意事项

这份仓库如果发布到 GitHub，必须先做敏感信息检查。排障教程很容易不小心包含账号、网络、浏览器或本地环境信息。

## 绝对不能发布的内容

不要发布以下内容：

- OpenAI API key、token、OAuth code、device code。
- cookie、session、浏览器本地存储内容。
- 代理订阅链接、代理节点地址、代理服务商后台链接。
- 邮箱、手机号、账号 ID、组织 ID、付款信息。
- GitHub token、SSH 私钥、访问凭据。
- 带个人信息的截图，例如头像、邮箱、账号名、订单、账单、浏览器书签、地址栏私人 URL。
- 私人日志、完整调试日志、包含本机用户名或目录结构的日志。
- 公司、学校或家庭网络的内部地址、内网域名、证书信息。

## 提交前如何检查敏感信息

发布前建议至少检查：

1. 全文搜索这些关键词：

```text
sk-
token
cookie
session
authorization
bearer
oauth
code=
api_key
proxy
subscribe
email
phone
account
payment
```

2. 检查所有 Markdown 文件中的链接，确认没有私人 URL。
3. 检查所有代码块，确认没有真实命令输出里的账号信息。
4. 检查所有截图，确认已打码：

- 邮箱。
- 头像和用户名。
- 地址栏。
- 账号 ID 或组织 ID。
- 付款、订阅、发票信息。
- 代理节点或订阅信息。

5. 如果不确定某段日志能不能公开，先不要公开。

## 占位符示例

敏感信息应该替换成占位符：

```text
真实邮箱：<YOUR_EMAIL>
真实 token：<YOUR_TOKEN>
真实 API key：<YOUR_API_KEY>
真实代理订阅：<YOUR_PROXY_URL>
真实 cookie：<YOUR_COOKIE>
真实错误截图：<YOUR_SCREENSHOT_REDACTED>
真实账号 ID：<YOUR_ACCOUNT_ID>
```

## 建议不要上传的文件类型

除非已经确认不含敏感信息，否则不要上传：

- `.log`
- `.har`
- `.json`
- `.env`
- `.pem`
- `.key`
- `.pfx`
- `.txt` 调试记录
- 浏览器导出的诊断文件
- VPN/代理客户端配置文件
- 原始截图

## 发布前最后检查

发布前可以问自己：

- 这份内容能否让陌生人识别我的账号？
- 这份内容是否暴露了我的代理、网络或本地路径？
- 截图里是否还有邮箱、头像、订单、订阅或地址栏？
- 日志里是否有 token、cookie、session、code、账号 ID？
- 如果这份内容被搜索引擎收录，是否仍然安全？

只要有一个答案不确定，就先删掉或替换成占位符。
