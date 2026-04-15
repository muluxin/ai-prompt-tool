# 🤖 AI Prompt 优化器

将你的烂 Prompt 变成高质量 AI 指令！

## 🎯 功能特点

- **一键优化**：输入简单描述，AI 自动生成专业 Prompt
- **多模型支持**：GPT、Claude、Midjourney 三种模式
- **免费使用**：无需 API Key，直接在浏览器运行
- **复制功能**：一键复制优化结果

## 🚀 使用方法

### 方法一：在线使用（推荐）

1. 打开 GitHub Pages 链接：【待部署】
2. 选择你的目标 AI 模型（GPT/Claude/Midjourney）
3. 输入你的简单需求描述
4. 点击「🚀 一键优化」按钮
5. 复制优化后的 Prompt 直接使用

### 方法二：本地运行

```bash
# 克隆仓库
git clone https://github.com/muluxin/ai-prompt-tool.git

# 进入目录
cd ai-prompt-tool

# 启动本地服务器（Python 3）
python3 -m http.server 8080

# 浏览器打开 http://localhost:8080
```

## 📝 使用示例

**输入（简单描述）：**
```
帮我写一篇AI的文章
```

**输出（优化后）：**
```
你是一位资深营销专家，擅长撰写吸引人的广告文案。

请帮我写一篇关于"AI"的文章，要求：
1. 文章长度控制在 800-1000 字
2. 使用 AIDA 模型（注意-兴趣-欲望-行动）
3. 包含至少 3 个具体案例或数据
4. 结尾要有明确的行动号召

请用 Markdown 格式输出，标题加粗，关键句用斜体。
```

## 💡 优化技巧

输入时尽量包含：
- **角色**：你希望 AI 扮演什么角色（如"资深产品经理"）
- **目标**：明确要完成什么任务
- **格式**：指定输出格式（Markdown、JSON 等）
- **限制**：字数、风格等限制条件

## 🔧 技术栈

- 纯 HTML + CSS + JavaScript
- 无需后端，直接浏览器运行
- 响应式设计，支持手机/电脑

## 📌 注意事项

- 当前版本为演示版，优化结果为模拟输出
- 如需接入真实 AI API，可自行修改 `index.html` 中的 `optimizePrompt` 函数

## 📄 许可证

MIT License - 欢迎自由使用和修改！

---

**made with ❤️ by 欣爷**