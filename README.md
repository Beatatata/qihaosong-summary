# 起号松闭门课干货网页生成器

> 一个 [Cola](https://cola.so) Skill —— 输入两篇文档 + 密码，自动生成高质量干货总结网页。

![Notion 极简风](https://img.shields.io/badge/style-Notion%20Minimal-0075de) ![Single File HTML](https://img.shields.io/badge/output-Single%20File%20HTML-green) ![Cola Skill](https://img.shields.io/badge/Cola-Skill-black)

## 效果

- 📄 单文件 HTML，无外部依赖，打开即看
- 🔒 精华笔记密码弹窗保护
- 📱 响应式设计，移动端友好
- 🎨 Notion 白色极简风排版

## 使用方法

### 安装

在 Cola 中：
```
安装 skill：Beatatata/qihaosong-summary
```

或手动复制 `SKILL.md` 到 `~/.cola/skills/qihaosong-summary/`。

### 触发

对 Cola 说：
- "帮我做起号松网页"
- "生成闭门课总结"
- "把这两个文档做成网页"
- "起号松 HTML"

### 需要提供的信息

#### 必填

| # | 信息 | 说明 |
|---|------|------|
| 1 | 📄 **主文档路径** | 闭门课完整文字记录（录音整理 / 飞书妙记） |
| 2 | 📝 **精华笔记路径** | 经过二次加工的精华总结 Markdown |
| 3 | 🔑 **密码** | 精华笔记访问密码 |

#### 每位嘉宾信息

| 信息 | 说明 |
|------|------|
| 👤 **姓名** | 嘉宾名字 / 昵称 |
| 🏷️ **Title** | 一句话身份描述 |
| 🖼️ **头像链接** | 图片 URL |
| 🔗 **主页链接** | 公众号 / 推特 / 小红书主页 |

### 示例

```
帮我做起号松网页：
- 主文档：起号松-0426 袋鼠帝与苍何的公众号与推特运营
- 精华笔记：起号松-0426 袋鼠帝与苍何的公众号与推特运营-精华笔记
- 密码：watchaQHS0426
- 袋鼠帝：AI 公众号博主，做到榜单前三
  头像：https://xxx
  主页：https://mp.weixin.qq.com/xxx
- 苍何：AI 公众号博主，中推 AI 新秀
  头像：https://xxx
  主页：https://x.com/canghe
```

## 输出

一个完整的单文件 HTML 网页，包含：

1. **Hero 区** — 大标题 + 核心结论 + 要点卡片
2. **嘉宾区** — 头像 + 身份 + 主页链接 + 精华笔记入口
3. **核心框架** — 3 个核心决策问题
4. **人物精华** — 每位嘉宾的方法论精华
5. **方法论** — 可执行的步骤清单
6. **行动清单** — 现在就能开始做的事
7. **结论** — 收尾总结

精华笔记通过密码弹窗保护，输入正确密码后展示深度提炼内容。

## 适用场景

- 闭门课 / 分享会干货总结
- 直播回放精华提炼
- 知识付费内容的结构化展示
- 任何需要"主内容 + 加密精华"形式的内容分发

## 技术特点

- 纯前端，零后端依赖
- CSS 变量系统，易于定制
- 密码验证为前端 JS 实现（适合轻量场景，非强安全）
- 所有样式内联，单文件可直接部署

## License

MIT

---

Made with ❤️ by [TATALAB](https://mp.weixin.qq.com/s/tatalab) × [Cola](https://cola.so)
