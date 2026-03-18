# obsidian-ai-summary
使用 AI 模型自动为笔记生成摘要，并写入笔记属性。属性。 
Use an AI model to automatically generate summaries for notes and write them into the note properties.

# 安装方法
1. 在 Obsidian vault 中找到 .obsidian/plugins/ 目录
2. 新建文件夹 ai-summary
3. 将 main.js、manifest.json、styles.css 三个文件复制进去
4. 在 Obsidian「设置 → 第三方插件」中关闭「安全模式」，然后启用 AI Summary

# 使用方式
1. 设置 API：进入「设置 → AI 摘要插件设置」，填写：
API 地址：例如 https://api.deepseek.com/v1/chat/completions
API Token：你的 DeepSeek / OpenAI / 其他兼容模型的密钥
模型名称：deepseek-chat（或任意兼容模型）
生成摘要：打开任意笔记，有两种方式触发：

2. 点击左侧工具栏的 🤖 图标
命令面板（Ctrl+P）搜索「为当前笔记生成 AI 摘要」
查看结果：摘要自动写入笔记 frontmatter 的 摘要 字段
