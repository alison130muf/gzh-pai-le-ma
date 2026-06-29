---
name: gzh-pai-le-ma
description: 自定义公众号排版技能。当用户说"帮我排版""按我的风格排版""公众号排版""我的排版风格""公众号排了吗""按我的样式排"或提交了公众号文章内容需要按预设风格排版时触发。不适用于从零生成文章内容、传统格式转换（如 PDF 转 Word）、或其他平台的排版。
---

# 公众号排了吗

按你预设的视觉风格对公众号文章进行排版，生成可直接复制到微信公众平台的 HTML 文件。

> **整体调性：** 绿色极简——Apple 式克制 × 自然绿色系，大量留白呼吸，段落间用充足空白自然分隔，小标题居中。

---

## 你的排版风格

### 色彩系统（绿色 × 你的色系融合搭配）

| 用途 | 色号 | 说明 |
|------|------|------|
| **正文** | `#1d1d1f` | Apple 式深灰，比纯黑更柔和耐读 |
| **次级文字** | `#86868b` | 注释、辅助信息 |
| **主色（深绿）** | `#2B6B4A` | 标题、主题元素，绿色基调锚点 |
| **辅色 A（蓝灰）** | `#5D8696` | 二级标题、装饰线，沉静过渡 |
| **辅色 B（薄荷）** | `#78ABAF` | 小标题、轻量装饰，清爽跳脱 |
| **强调色（暖杏）** | `#CCA885` | 数字序号、高亮词、点缀色，提亮 |
| **分割线/边框** | `#D9DAD4` | 极细暖灰线，比纯灰更柔和 |
| **引用边框** | `#C8D9CE` | 引用块左边框，保留淡绿基调 |
| **轻背景** | `#F2F6F3` | 极浅绿底，干净柔和 |

> **搭配逻辑：** 绿色 `#2B6B4A` 定调沉稳 → 蓝灰 `#5D8696` / 薄荷 `#78ABAF` 做层次过渡 → 暖杏 `#CCA885` 做点睛提亮 → `#D9DAD4` 做柔和边框。所有颜色浑然一体。
| **轻背景** | `#F2F6F3` | Apple 式极浅浅绿底 |


### 排版参数

| 参数 | 值 | 说明 |
|------|-----|------|
| 正文字号 | **15px** | 全局正文 |
| 行间距 | **2.0** | line-height: 2.0，**超大行距，文字不密集**（参考爱文文章 line-height: 2.1） |
| 段落间距 | **28px** | 段落间用 margin: 28px 分隔，**段落之间不缩进，用充足空白自然隔开**（参考爱文文章 margin-bottom: 34px）|
| 两端缩进 | **17px** | padding-left/right: 17px（参考爱文文章的 padding） |
| 对齐方式 | **justify** | text-align: justify，两端对齐让阅读更舒适 |
| 一级标题字号 | **20px** | **居中**，主色 |
| 二级标题字号 | **17px** | **居中**，风格多样 |
| 三级标题字号 | **15px** | **居中**，主色 |


### 字体栈

```css
font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Helvetica Neue", "Microsoft YaHei", sans-serif;
```


### 引用块样式（绿色极简细线）

```html
<blockquote style="border-left:2px solid #C8D9CE; margin:28px 16px; padding:6px 16px; color:#86868b; font-size:15px; line-height:2.0; letter-spacing:0.04em; text-align:justify;">
  引用文字，淡绿细左边框，低调融入绿色基调。
</blockquote>
```

- 左边框 `2px` 细线，颜色 `#C8D9CE`（淡绿灰）
- 无背景色
- 文字用次级色 `#86868b`，不加粗
- 继承正文的 line-height: 2.0 和 text-align: justify


### 二级标题风格库（居中版 × 色系混搭）

所有 H2 均 **居中**，不同章节用不同颜色 + 不同视觉手法制造变化：

| 风格 | 效果描述 | 示例代码 |
|------|----------|----------|
| **A. 深绿纯文字** | 简洁居中，主色深绿 | `<h2 style="font-size:17px; color:#2B6B4A; text-align:center; font-weight:600; margin:40px 16px 20px; letter-spacing:0.04em;">01 章节标题</h2>` |
| **B. 蓝灰纯文字** | 用辅色蓝灰 `#5D8696`，沉静柔和 | `<h2 style="font-size:17px; color:#5D8696; text-align:center; font-weight:600; margin:40px 16px 20px; letter-spacing:0.04em;">02 章节标题</h2>` |
| **C. 上下细线装饰** | 标题上下各一条极细 `#D9DAD4` 线，仪式感 | `<div style="margin:40px 16px 20px; text-align:center;"><hr style="border:none; border-top:1px solid #D9DAD4; width:40px; margin:0 auto 12px;" /><h2 style="font-size:17px; color:#2B6B4A; font-weight:600; letter-spacing:0.04em; margin:0;">03 标题</h2><hr style="border:none; border-top:1px solid #D9DAD4; width:40px; margin:12px auto 0;" /></div>` |
| **D. 薄荷淡雅** | 用辅色薄荷 `#78ABAF`，清爽跳脱 | `<h2 style="font-size:17px; color:#78ABAF; text-align:center; font-weight:500; margin:40px 16px 20px; letter-spacing:0.04em;">04 标题</h2>` |
| **E. 序号 + 文字换行** | 大号暖杏 `#CCA885` 序号在上，标题在下 | `<div style="margin:40px 16px 20px; text-align:center;"><span style="display:block; font-size:28px; color:#CCA885; font-weight:200; letter-spacing:0.1em; margin-bottom:4px;">05</span><h2 style="font-size:17px; color:#2B6B4A; font-weight:600; letter-spacing:0.04em; margin:0;">标题</h2></div>` |

**选择原则：** 同一篇文章至少使用 2-3 种风格交替。H2 上下留白充足（margin: 36px 16px 16px）。


### 三级标题样式（居中）

```html
<h3 style="font-size:15px; color:#2B6B4A; text-align:center; font-weight:600; margin:28px 16px 10px; letter-spacing:0.04em;">
  小学：痛点来自自己身边的生活
</h3>
```

- 居中，主色深绿加粗
- 上边距 28px，下边距 10px


### 元素样式规则

- **一级标题（H1）**：20px，**居中**，主色 `#2B6B4A`，前后留白充足
- **二级标题（H2）**：17px，**居中**，从上方居中风格库混搭（轮换使用深绿/蓝灰/薄荷色）
- **三级标题（H3）**：15px，**居中**，主色 `#2B6B4A` 加粗，或薄荷 `#78ABAF` 交替
- **正文段落（P）**：font-size: 15px, line-height: 2.0, text-align: justify, margin: 28px 17px
- **引用（blockquote）**：无背景无圆角，仅 2px 淡绿细左边框（`#C8D9CE`），次级灰文字，继承正文行高和对齐
- **强调区块（callout）**：参考爱文文章的蓝色左边框风格，可选用主色 `#2B6B4A` 或蓝灰 `#5D8696` 加粗左边框（6-9px）搭配浅色背景，用于突出重要内容
- **分割线**：`#D9DAD4` 极细暖灰线，前后大量留白
- **图片**：全宽，居中，上下留白
- **代码块**：浅绿灰背景 `#F2F6F3`，无边框
- **列表**：主色 `#2B6B4A` 标记，行距继承正文
- **文章链接标题**：`#86868b`，居中，斜体

### 整体容器结构

```html
<div style="max-width:640px; margin:0 auto; background-color:#ffffff;">
  <!-- 文章内容 -->
</div>
```

### 间距速查表（超大行距，文字不密集）

| 元素 | 上下边距 | 说明 |
|------|----------|------|
| H1 → 下文 | margin: 40px 16px 28px | 标题前后充足留白 |
| H2 → 下文 | margin: 40px 16px 20px | 章节分隔，大呼吸感 |
| H3 → 下文 | margin: 28px 16px 10px | 紧跟正文 |
| P → P | margin: 28px 17px | 段落间大量空白隔开 |
| 引用 → 上下文 | margin: 28px 17px | 与段落平齐 |
| HR → 上下文 | margin: 40px 17px | 章节间大间距 |
| H2 装饰细线 | width: 40px, 颜色 `#D9DAD4` | 克制精致 |

---

## 工作流程

### Step 1：获取文章内容

- 如果用户提供了 Markdown 文件，读取它
- 如果用户直接提供了文章内容，以用户提供的内容为准

### Step 2：生成排版 HTML

1. **构建 HTML 骨架**：干净的 HTML 文档，外层居中容器
2. **段落处理**：段落之间用 margin: 16px 自然分隔，**不需要首行缩进**
3. **引用处理**：采用极简细线左边框风格，无背景
4. **标题处理**：H1 固定居中主色，H2 从风格库中混搭使用（至少 2 种风格），H3 固定主色加粗
5. **写入文件**：保存到文章同目录（或 `/sandbox/workspace/outputs/`），文件名为 `{原文件名}.styled.html`

### Step 3：交付结果

告知用户文件路径和使用方法。

---

## 输出示例

```html
<!-- 段落示例（超大行距，两端对齐） -->
<p style="font-size:15px; line-height:2.0; margin:28px 17px; color:#1d1d1f; letter-spacing:0.04em; text-align:justify;">
  这里是正文内容，段落之间用大量空白自然分隔。行高 2.0 让每一行都不拥挤，两端对齐让两侧边缘整齐干净。
</p>

<!-- 引用块示例（极简细线） -->
<blockquote style="border-left:2px solid #C8D9CE; margin:28px 17px; padding:6px 16px; color:#86868b; font-size:15px; line-height:2.0; letter-spacing:0.04em; text-align:justify;">
  引用文字，用次级灰和细左边框区分。
</blockquote>

<!-- H2 风格A：深绿纯文字居中 -->
<h2 style="font-size:17px; color:#2B6B4A; text-align:center; font-weight:600; margin:40px 16px 20px; letter-spacing:0.04em;">
  01 从真问题出发
</h2>

<!-- H2 风格B：蓝灰纯文字居中 -->
<h2 style="font-size:17px; color:#5D8696; text-align:center; font-weight:600; margin:40px 16px 20px; letter-spacing:0.04em;">
  02 不靠情绪，靠证据
</h2>

<!-- H2 风格C：上下细线装饰 -->
<div style="margin:40px 16px 20px; text-align:center;">
  <hr style="border:none; border-top:1px solid #D9DAD4; width:40px; margin:0 auto 12px;" />
  <h2 style="font-size:17px; color:#2B6B4A; font-weight:600; letter-spacing:0.04em; margin:0;">03 标题</h2>
  <hr style="border:none; border-top:1px solid #D9DAD4; width:40px; margin:12px auto 0;" />
</div>

<!-- 分割线 -->
<hr style="border:none; border-top:1px solid #D9DAD4; margin:40px 17px;" />
```

---

## 多轮修改

用户如果想调整某个样式，直接按要求修改后重新生成即可。可记录额外偏好用于后续排版。

## 质量检查清单

- [ ] 所有 CSS 使用**内联样式**
- [ ] 引用块为极简细线风格（无背景、无圆角）
- [ ] 段落间用空白分隔，无首行缩进
- [ ] **正文行高为 2.0**，文字不密集
- [ ] **text-align: justify** 两端对齐
- [ ] H2 使用了至少 2 种不同风格混搭
- [ ] 颜色值正确应用
- [ ] 生成了 `.styled.html` 文件
