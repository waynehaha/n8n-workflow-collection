# n8n README

## 这里公开我的n8n工作流

#### **n8n 智能新品监控助手工作流**（消息提醒工作流）

![](image/image_r4husm7rpx.png)

## 核心功能

自动监控你关心的产品/主题，发现新消息时通过邮件通知你。

## 工作流程

1. **定时触发**：每周自动运行一次（也支持 Webhook 手动触发）
2. **监控主题**：预设了两个示例主题（哈弗H5混动版、两轮增程摩托车）
3. **搜索信息**：通过 SerpAPI 搜索最近一周的相关新闻
4. **AI 分析**：使用 DeepSeek AI 智能判断是否有值得关注的新消息
5. **智能通知**：只有发现新消息时才发送精美的 HTML 邮件报告

## 特点

- 🤖 AI 驱动：自动过滤无效信息，只推送真正有价值的更新
- 📧 智能通知：无新消息时不打扰，避免邮件轰炸
- 🎨 精美报告：HTML 格式邮件，清晰展示分析结果
- 🔧 易扩展：可轻松添加更多监控主题

# 配置产品监控工作流

## 🔧 必需配置

工作流需要配置以下 API Keys 才能正常工作：

### 1. SerpAPI（搜索功能）

**获取 API Key**：
1. 访问：https://serpapi.com/
2. 注册账号
3. 在 Dashboard 找到 API Key
4. 免费额度：100 次/月

**在 n8n 中配置**：
1. 打开工作流
2. 点击"搜索最新信息"节点
3. 找到 `api_key` 参数
4. 将 `YOUR_SERPAPI_KEY` 替换为你的实际 API Key

### 2. DeepSeek API（AI 分析）

**获取 API Key**：
1. 访问：https://platform.deepseek.com/
2. 注册账号
3. 创建 API Key
4. 价格便宜：约 ¥1/百万 tokens

**在 n8n 中配置**：
1. 打开工作流
2. 点击"DeepSeek AI 分析"节点
3. 找到 `Authorization` header
4. 将 `Bearer YOUR_DEEPSEEK_API_KEY` 中的 `YOUR_DEEPSEEK_API_KEY` 替换为你的实际 API Key

### 3. Gmail SMTP（邮件通知）

**获取应用专用密码**：
1. 访问：https://myaccount.google.com/security
2. 开启"两步验证"
3. 搜索"应用专用密码"
4. 生成新密码（选择"邮件"和"其他设备"）
5. 保存生成的 16 位密码

**在 n8n 中配置**：
1. 点击右上角头像 → Settings → Credentials
2. 点击"Add Credential"
3. 搜索并选择"SMTP"
4. 填写信息：
   - **Name**: Gmail SMTP
   - **User**: 你的 Gmail 地址
   - **Password**: 应用专用密码（16位）
   - **Host**: smtp.gmail.com
   - **Port**: 587
   - **SSL/TLS**: 启用
5. 保存

**配置邮件地址**：
1. 打开工作流
2. 点击"发送邮件通知"节点
3. 修改 `fromEmail` 和 `toEmail` 为你的邮箱地址

## 📋 完整配置步骤

### 步骤 1：打开工作流

1. 访问 http://localhost:5678
2. 使用你的账号密码登录
3. 点击对应的监控工作流

### 步骤 2：配置搜索节点

1. 点击"搜索最新信息"节点
2. 在 Query Parameters 中找到 `api_key`
3. 替换为你的 SerpAPI Key
4. 点击"Execute Node"测试

### 步骤 3：配置 AI 节点

1. 点击"DeepSeek AI 分析"节点
2. 在 Headers 中找到 `Authorization`
3. 修改为：`Bearer sk-你的实际key`
4. 点击"Execute Node"测试

### 步骤 4：配置邮件节点

1. 先在 Settings → Credentials 中添加 Gmail SMTP 凭证
2. 点击"发送邮件通知"节点
3. 修改 `fromEmail` 和 `toEmail`
4. 在 Credentials 下拉框中选择刚创建的"Gmail SMTP"
5. 点击"Execute Node"测试

### 步骤 5：测试整个工作流

1. 点击工作流右上角的"Execute Workflow"
2. 查看每个节点的执行结果
3. 检查是否收到邮件

### 步骤 6：激活工作流

1. 确认测试成功后
2. 打开右上角的"Active"开关
3. 工作流将按设定的时间自动执行

## 🐛 故障排查

### 问题 1：邮件内容为空

**原因**：API Keys 未配置或配置错误

**解决**：
1. 检查 SerpAPI Key 是否正确
2. 检查 DeepSeek API Key 是否正确
3. 手动执行工作流，查看每个节点的输出

### 问题 2：搜索节点失败

**可能原因**：
- SerpAPI Key 错误
- 免费额度用完
- 网络问题

**解决**：
1. 登录 SerpAPI 查看剩余额度
2. 检查 API Key 是否正确
3. 查看节点错误信息

### 问题 3：AI 分析失败

**可能原因**：
- DeepSeek API Key 错误
- 账户余额不足
- API 格式错误

**解决**：
1. 登录 DeepSeek 查看余额
2. 检查 Authorization header 格式：`Bearer sk-xxx`
3. 查看节点错误信息

### 问题 4：邮件发送失败

**可能原因**：
- SMTP 凭证配置错误
- 未使用应用专用密码
- Gmail 安全设置

**解决**：
1. 确认使用的是应用专用密码，不是账户密码
2. 检查 SMTP 配置（smtp.gmail.com:587）
3. 确认 Gmail 两步验证已开启

## 💰 费用估算

### 每周执行一次的成本

| 服务 | 用量 | 费用 |
|------|------|------|
| SerpAPI | 4次/月 | 免费（100次/月额度） |
| DeepSeek | ~1000 tokens/次 | ¥0.004/次，约 ¥0.02/月 |
| Gmail | 4封/月 | 免费 |

**总计**：几乎免费（每月不到 ¥0.1）

## 📝 配置检查清单

完成配置后，检查以下项目：

- [ ] SerpAPI Key 已配置
- [ ] DeepSeek API Key 已配置
- [ ] Gmail SMTP 凭证已添加
- [ ] 邮件地址已修改
- [ ] 手动测试成功
- [ ] 收到测试邮件
- [ ] 工作流已激活

## 🎯 下一步

配置完成后：
1. 等待定时任务自动执行
2. 或者手动执行测试
3. 根据需要调整搜索关键词和执行频率

## 📞 需要帮助？

如果遇到问题：
1. 查看 n8n 执行日志
2. 检查每个节点的输出
3. 参考 n8n 官方文档：https://docs.n8n.io/
