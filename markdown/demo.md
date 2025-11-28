# Markdown 语法完整参考手册

本文档包含了 Markdown 的各种语法示例，从最常用到高级用法，供学习和参考使用。

---

## 一、标题（Headings）

```markdown
# 一级标题

## 二级标题

### 三级标题

#### 四级标题

##### 五级标题

###### 六级标题
```

**效果展示：**

# 一级标题

## 二级标题

### 三级标题

#### 四级标题

##### 五级标题

###### 六级标题

---

## 二、文本样式（Text Formatting）

### 2.1 粗体和斜体

```markdown
**粗体文本**
**这也是粗体**

_斜体文本_
_这也是斜体_

**_粗斜体_**
**_粗斜体_**

~~删除线~~
```

**效果：**

**粗体文本**
**这也是粗体**

_斜体文本_
_这也是斜体_

**_粗斜体_**
**_粗斜体_**

~~删除线~~

### 2.2 高亮和下划线

```markdown
==高亮文本==（部分编辑器支持）

<u>下划线文本</u>（使用 HTML 标签）
```

---

## 三、列表（Lists）

### 3.1 无序列表

```markdown
- 项目一
- 项目二
  - 子项目 2.1
  - 子项目 2.2
- 项目三

* 使用星号
* 也可以

- 使用加号
- 同样可以
```

**效果：**

- 项目一
- 项目二
  - 子项目 2.1
  - 子项目 2.2
- 项目三

### 3.2 有序列表

```markdown
1. 第一项
2. 第二项
3. 第三项
   1. 子项目 3.1
   2. 子项目 3.2
4. 第四项
```

**效果：**

1. 第一项
2. 第二项
3. 第三项
   1. 子项目 3.1
   2. 子项目 3.2
4. 第四项

### 3.3 任务列表（GitHub Flavored Markdown）

```markdown
- [x] 已完成任务
- [ ] 未完成任务
- [ ] 待办事项
  - [x] 子任务已完成
  - [ ] 子任务未完成
```

**效果：**

- [x] 已完成任务
- [ ] 未完成任务
- [ ] 待办事项
  - [x] 子任务已完成
  - [ ] 子任务未完成

---

## 四、链接（Links）

```markdown
[内联链接](https://www.example.com)

[带标题的链接](https://www.example.com "鼠标悬停显示的标题")

[引用式链接][reference]

[reference]: https://www.example.com

直接显示链接：<https://www.example.com>

自动链接：https://www.example.com
```

**效果：**

[内联链接](https://www.example.com)

[带标题的链接](https://www.example.com "鼠标悬停显示的标题")

---

## 五、图片（Images）

```markdown
![替代文本](image-url.jpg)

![带标题的图片](image-url.jpg "图片标题")

![引用式图片][image-ref]

[image-ref]: image-url.jpg

<!-- 调整图片大小（使用 HTML） -->
<img src="image-url.jpg" width="200" height="100" alt="图片描述">
```

---

## 六、代码（Code）

### 6.1 行内代码

```markdown
这是一段包含 `行内代码` 的文本。

使用 `console.log()` 打印日志。
```

**效果：**

这是一段包含 `行内代码` 的文本。

### 6.2 代码块

````markdown
```javascript
function greet(name) {
  console.log(`Hello, ${name}!`);
}

greet("World");
```

```python
def greet(name):
    print(f"Hello, {name}!")

greet("World")
```

```bash
echo "Hello World"
ls -la
```
````

**效果：**

```javascript
function greet(name) {
  console.log(`Hello, ${name}!`);
}

greet("World");
```

### 6.3 无语言标识的代码块

```markdown
    缩进四个空格也可以创建代码块
    这是第二行
```

---

## 七、引用（Blockquotes）

```markdown
> 这是一段引用文本
> 可以包含多行

> 嵌套引用：
>
> > 这是嵌套的引用
> >
> > > 可以多层嵌套

> **引用中可以使用其他 Markdown 语法**
>
> - 列表项 1
> - 列表项 2
```

**效果：**

> 这是一段引用文本
> 可以包含多行

> 嵌套引用：
>
> > 这是嵌套的引用

---

## 八、表格（Tables）

```markdown
| 表头 1   | 表头 2   | 表头 3   |
| -------- | -------- | -------- |
| 单元格 1 | 单元格 2 | 单元格 3 |
| 单元格 4 | 单元格 5 | 单元格 6 |

<!-- 对齐方式 -->

| 左对齐 | 居中对齐 | 右对齐 |
| :----- | :------: | -----: |
| 左     |    中    |     右 |
| Left   |  Center  |  Right |
```

**效果：**

| 表头 1   | 表头 2   | 表头 3   |
| -------- | -------- | -------- |
| 单元格 1 | 单元格 2 | 单元格 3 |
| 单元格 4 | 单元格 5 | 单元格 6 |

| 左对齐 | 居中对齐 | 右对齐 |
| :----- | :------: | -----: |
| 左     |    中    |     右 |
| Left   |  Center  |  Right |

---

## 九、分隔线（Horizontal Rules）

```markdown
---

---

---

---
```

**效果：**

---

---

## 十、脚注（Footnotes）

```markdown
这是一段带脚注的文本[^1]。

这是另一个脚注[^note]。

[^1]: 这是脚注的内容。
[^note]: 这是命名脚注的内容。
```

**效果：**

这是一段带脚注的文本[^1]。

[^1]: 这是脚注的内容。

---

## 十一、HTML 标签

Markdown 支持内嵌 HTML 标签：

```markdown
<div style="color: red;">
  红色文本
</div>

<details>
  <summary>点击展开</summary>
  
  这是折叠的内容
  
  - 列表项 1
  - 列表项 2
</details>

<kbd>Ctrl</kbd> + <kbd>C</kbd>

<mark>高亮文本</mark>
```

**效果：**

<details>
  <summary>点击展开</summary>
  
  这是折叠的内容
  
  - 列表项 1
  - 列表项 2
</details>

<kbd>Ctrl</kbd> + <kbd>C</kbd>

---

## 十二、转义字符（Escape Characters）

需要显示特殊字符时使用反斜杠转义：

```markdown
\* 星号
\_ 下划线
\# 井号
\+ 加号
\- 减号
\. 句点
\! 感叹号
\[ \] 方括号
\{ \} 花括号
\( \) 圆括号
\` 反引号
\\ 反斜杠
```

**效果：**

\* 星号
\# 井号

---

## 十三、表情符号（Emoji）

GitHub Flavored Markdown 支持表情符号：

```markdown
:smile: :heart: :thumbsup: :star: :fire:
:rocket: :100: :tada: :sparkles: :zap:
:eyes: :thinking: :bulb: :warning: :x:
```

**效果：**

:smile: :heart: :thumbsup: :star: :fire:
:rocket: :100: :tada: :sparkles: :zap:

---

## 十四、数学公式（Math）

使用 LaTeX 语法（需要支持的编辑器）：

```markdown
行内公式：$E = mc^2$

块级公式：

$$
\int_0^\infty e^{-x^2} dx = \frac{\sqrt{\pi}}{2}
$$

$$
f(x) = \frac{1}{\sqrt{2\pi}\sigma} e^{-\frac{(x-\mu)^2}{2\sigma^2}}
$$
```

**效果（需要 LaTeX 支持）：**

行内公式：$E = mc^2$

$$
\int_0^\infty e^{-x^2} dx = \frac{\sqrt{\pi}}{2}
$$

---

## 十五、图表（Mermaid）

部分平台支持 Mermaid 图表：

### 15.1 流程图

```mermaid
graph TD
    A[开始] --> B{判断条件}
    B -->|是| C[执行操作A]
    B -->|否| D[执行操作B]
    C --> E[结束]
    D --> E
```

### 15.2 序列图

```mermaid
sequenceDiagram
    participant A as 客户端
    participant B as 服务器
    A->>B: 发送请求
    B->>B: 处理请求
    B-->>A: 返回响应
```

### 15.3 甘特图

```mermaid
gantt
    title 项目进度
    dateFormat  YYYY-MM-DD
    section 阶段一
    任务1           :a1, 2024-01-01, 30d
    任务2           :after a1, 20d
    section 阶段二
    任务3           :2024-02-01, 15d
    任务4           :2024-02-15, 10d
```

---

## 十六、徽章（Badges）

使用 shields.io 创建徽章：

```markdown
![GitHub stars](https://img.shields.io/github/stars/username/repo?style=social)
![npm version](https://img.shields.io/npm/v/package-name)
![Build Status](https://img.shields.io/travis/username/repo)
![License](https://img.shields.io/badge/license-MIT-blue.svg)
```

---

## 十七、提示框（Alerts/Admonitions）

GitHub 支持的提示框语法：

```markdown
> [!NOTE]
> 这是一条提示信息。

> [!TIP]
> 这是一条小贴士。

> [!IMPORTANT]
> 这是重要信息。

> [!WARNING]
> 这是警告信息。

> [!CAUTION]
> 这是需要注意的信息。
```

**效果：**

> [!NOTE]
> 这是一条提示信息。

> [!TIP]
> 这是一条小贴士。

> [!IMPORTANT]
> 这是重要信息。

> [!WARNING]
> 这是警告信息。

> [!CAUTION]
> 这是需要注意的信息。

---

## 十八、定义列表（Definition Lists）

```markdown
术语 1
: 定义 1a
: 定义 1b

术语 2
: 定义 2
```

---

## 十九、缩略语（Abbreviations）

```markdown
HTML 是超文本标记语言

\*[HTML]: Hyper Text Markup Language
```

---

## 二十、目录（Table of Contents）

```markdown
# 目录

- [一、标题](#一标题headings)
- [二、文本样式](#二文本样式text-formatting)
- [三、列表](#三列表lists)
  - [3.1 无序列表](#31-无序列表)
  - [3.2 有序列表](#32-有序列表)
```

---

## 二十一、实用技巧

### 21.1 换行

```markdown
方式一：行尾添加两个空格  
然后换行

方式二：使用 <br> 标签<br>换行

方式三：空一行

自然换行
```

### 21.2 注释

```markdown
<!-- 这是注释，不会显示在页面上 -->

[comment]: # "这也是注释"
[//]: # "另一种注释方式"
```

### 21.3 锚点链接

```markdown
# 这是一个标题 {#custom-id}

[跳转到这个标题](#custom-id)
```

### 21.4 居中对齐

```markdown
<center>居中文本</center>

<div align="center">
  <img src="image.jpg" alt="居中图片">
</div>
```

### 21.5 字体颜色和大小

```markdown
<font color="red">红色文本</font>
<font color="#0000FF">蓝色文本</font>
<font size="5">大号文本</font>
<font face="微软雅黑">指定字体</font>
```

---

## 二十二、常用组合示例

### 22.1 README 文件示例结构

```markdown
# 项目名称

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Version](https://img.shields.io/badge/version-1.0.0-green.svg)

## 📖 简介

项目的简短描述...

## ✨ 特性

- ✅ 特性 1
- ✅ 特性 2
- ✅ 特性 3

## 🚀 快速开始

### 安装

\`\`\`bash
npm install package-name
\`\`\`

### 使用

\`\`\`javascript
import { something } from 'package-name';
\`\`\`

## 📝 文档

详细文档请访问 [官方文档](https://example.com)

## 🤝 贡献

欢迎贡献！请查看 [贡献指南](CONTRIBUTING.md)

## 📄 许可证

MIT © [Your Name]
```

### 22.2 技术博客文章结构

```markdown
# 文章标题

> 发布日期：2024-01-01 | 作者：张三 | 分类：技术

## 前言

文章引言...

## 目录

- [背景](#背景)
- [实现方案](#实现方案)
- [代码示例](#代码示例)
- [总结](#总结)

## 背景

问题描述...

## 实现方案

### 方案一

说明...

### 方案二

说明...

## 代码示例

\`\`\`javascript
// 代码
\`\`\`

## 总结

总结要点...

---

**参考资料：**

- [参考链接 1](https://example.com)
- [参考链接 2](https://example.com)
```

---

## 二十三、进阶技巧

### 23.1 嵌套代码块

使用不同数量的反引号：

`````markdown
````markdown
```javascript
const code = "nested";
```
````
`````

### 23.2 diff 语法高亮

```diff
- 删除的行
+ 添加的行
  普通的行
```

### 23.3 行号高亮（部分编辑器支持）

```javascript {2,4-6}
function example() {
  const a = 1; // 高亮
  const b = 2;
  const c = 3; // 高亮
  const d = 4; // 高亮
  const e = 5; // 高亮
}
```

---

## 二十四、Markdown 变体

### 24.1 CommonMark

标准化的 Markdown 规范

### 24.2 GitHub Flavored Markdown (GFM)

- 任务列表
- 表格
- 删除线
- 自动链接
- 表情符号

### 24.3 Markdown Extra

- 脚注
- 表格
- 定义列表
- 代码块围栏
- 特殊属性

---

## 📚 学习资源

- [Markdown 官方文档](https://www.markdownguide.org/)
- [GitHub Flavored Markdown 规范](https://github.github.com/gfm/)
- [CommonMark 规范](https://commonmark.org/)
- [Markdown 在线编辑器](https://dillinger.io/)

---

## 🎯 最佳实践

1. **保持简洁**：不要过度使用格式
2. **一致性**：在整个文档中保持风格统一
3. **可读性**：原始文本也应该易读
4. **兼容性**：考虑不同平台的支持
5. **语义化**：使用正确的标记表达意图

---

**最后更新：** 2024-11-29

**文档版本：** 1.0.0

---

_Happy Markdown Writing! 📝_
