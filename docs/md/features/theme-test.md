# 主题测试页面

这是一个用于测试主题系统的页面。

## 测试步骤

1. 点击导航栏右侧的主题切换按钮
2. 选择不同的主题
3. 观察页面样式变化

## 主题效果预览

### 标题样式测试

# 一级标题
## 二级标题
### 三级标题
#### 四级标题

### 文本样式测试

这是一段普通文本。Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.

**粗体文本** 和 *斜体文本* 以及 `行内代码`。

### 链接测试

[这是一个链接](#) - 悬停查看效果

### 代码块测试

```javascript
// JavaScript 代码示例
function greet(name) {
  console.log(`Hello, ${name}!`);
  return `Welcome to ${name}'s world`;
}

const result = greet('System Vault');
```

```python
# Python 代码示例
def calculate_sum(numbers):
    """计算数字列表的总和"""
    total = sum(numbers)
    return total

numbers = [1, 2, 3, 4, 5]
print(f"Sum: {calculate_sum(numbers)}")
```

### 列表测试

**无序列表：**
- 第一项
- 第二项
  - 子项 2.1
  - 子项 2.2
- 第三项

**有序列表：**
1. 第一步
2. 第二步
3. 第三步

### 引用块测试

> 这是一段引用文本。
> 
> 引用可以包含多个段落。
> 
> — 作者名

### 表格测试

| 主题名称 | 特点 | 适用场景 |
|---------|------|---------|
| VitePress 默认 | 简洁专业 | 技术文档 |
| 极光主题 | 绚丽现代 | 创意项目 |
| 优雅学院风 | 温暖舒适 | 知识管理 |

### 提示框测试

::: tip 提示
这是一个提示框，用于显示有用的信息。
:::

::: warning 警告
这是一个警告框，用于提示需要注意的内容。
:::

::: danger 危险
这是一个危险提示框，用于显示重要警告。
:::

::: info 信息
这是一个信息框，用于显示补充说明。
:::

### 分隔线测试

---

### 图片测试

![示例图片](https://via.placeholder.com/600x300/667eea/ffffff?text=Theme+Test+Image)

## 主题切换检查清单

切换到每个主题后，检查以下内容：

- [ ] 标题颜色和样式是否正确
- [ ] 代码块样式是否美观
- [ ] 链接悬停效果是否正常
- [ ] 表格样式是否清晰
- [ ] 提示框颜色是否正确
- [ ] 整体配色是否协调
- [ ] 文字可读性是否良好

## 调试信息

打开浏览器控制台（F12），查看主题切换的日志输出：

- 应该看到 `[ThemeSwitcher] Theme selected: xxx`
- 应该看到 `[ThemeSwitcher] Applying theme: xxx`
- 应该看到 `[ThemeSwitcher] HTML classes: xxx`

如果没有看到这些日志，说明主题切换器可能没有正常工作。

## 快捷键测试

- 按 `Ctrl + K` (Windows) 或 `Cmd + K` (Mac) 应该打开主题选择器
- 按 `ESC` 应该关闭主题选择器

---

**测试完成后，请报告发现的任何问题！** 🔍
