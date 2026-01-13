# OpenCode Configuration

OpenCode AI 的配置文件集合，包含模型提供商设置和插件配置。

## 文件说明

### opencode.json
主配置文件，包含：
- **模型设置**: 默认使用 Claude Opus 4.5
- **提供商配置**:
  - Anthropic: Claude 系列模型
  - OpenAI: GPT 系列模型
  - Gemini: 包含多个 Gemini 模型变体
    - Gemini 2.5 Flash
    - Gemini 2.5 Pro
    - Gemini 3 Flash Preview
    - Gemini 3 Pro Preview
    - Antigravity Claude Opus 4.5 Thinking
- **插件**:
  - oh-my-opencode
  - opencode-antigravity-auth@beta

### oh-my-opencode.json
Oh-My-OpenCode 插件的代理配置文件，定义了不同角色的 AI 代理：
- **librarian**: 使用 GLM-4.7-free 模型
- **explore**: 使用 Grok Code 模型
- **oracle**: 使用 GPT-5.2 模型
- **frontend-ui-ux-engineer**: 使用 Gemini 3 Pro Preview
- **document-writer**: 使用 Gemini 3 Flash
- **multimodal-looker**: 使用 Gemini 3 Flash

## 使用方法

1. 确保已安装 OpenCode AI CLI
2. 将配置文件放置在适当的配置目录
3. 根据需要填写 API Key
4. 运行 OpenCode 命令即可使用配置

## 注意事项

- 请妥善保管 API Key，不要将其提交到公开仓库
- 配置中的 baseURL 指向自定义 API 接口地址
- 不同模型有不同的上下文长度和输出限制

## License

此配置文件仅供个人使用。
