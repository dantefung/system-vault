# 主题切换问题诊断指南

## 🔍 问题诊断步骤

### 1. 检查主题切换器是否显示

打开 http://localhost:5173/

**预期结果：**
- 导航栏右侧应该有一个主题切换按钮（带有 🎨 图标）
- 按钮上显示当前主题名称（如"VitePress 默认"）

**如果看不到按钮：**
- 检查浏览器控制台是否有 JavaScript 错误
- 检查 `MyLayout.vue` 是否正确导入了 `ThemeSwitcher.vue`
- 刷新页面（Ctrl+R 或 Cmd+R）

### 2. 检查下拉菜单是否工作

点击主题切换按钮

**预期结果：**
- 应该出现一个下拉菜单
- 菜单中显示 3 个主题选项：
  - 📘 VitePress 默认
  - 🌌 极光主题
  - 📖 优雅学院风
- 当前主题应该有 ✓ 标记

**如果下拉菜单不出现：**
- 打开浏览器控制台（F12）
- 查看是否有 JavaScript 错误
- 检查 `showDropdown` 状态是否正确切换

### 3. 检查主题是否应用

点击下拉菜单中的某个主题选项

**预期结果：**
- 页面样式应该立即改变
- 浏览器控制台应该显示日志：
  ```
  [ThemeSwitcher] Theme selected: aurora
  [ThemeSwitcher] Applying theme: aurora
  [ThemeSwitcher] Added class: theme-aurora
  [ThemeSwitcher] Current theme updated to: aurora
  [ThemeSwitcher] HTML classes: theme-aurora
  ```

**如果样式没有改变：**
- 检查浏览器控制台的日志输出
- 检查 HTML 元素的 class 是否正确添加
  - 按 F12 打开开发者工具
  - 选择 Elements 标签
  - 查看 `<html>` 元素的 class 属性
- 检查 CSS 文件是否正确加载
  - 在 Network 标签中查看 `theme-aurora.css` 和 `theme-elegant-scholar.css` 是否加载成功

### 4. 检查 CSS 文件加载

打开浏览器开发者工具（F12） → Network 标签

**预期结果：**
- 应该看到以下 CSS 文件被加载：
  - `theme-aurora.css`
  - `theme-elegant-scholar.css`
- 状态码应该是 200（成功）

**如果 CSS 文件没有加载：**
- 检查 `theme/index.js` 中的导入语句
- 检查文件路径是否正确
- 重启开发服务器

### 5. 检查 LocalStorage

打开浏览器开发者工具（F12） → Application 标签 → Local Storage

**预期结果：**
- 应该看到一个键名为 `system-vault-theme` 的条目
- 值应该是当前选择的主题（如 `aurora`、`elegant-scholar` 或 `default`）

**如果 LocalStorage 没有保存：**
- 检查浏览器是否禁用了 LocalStorage
- 检查是否在隐私模式下浏览

## 🛠️ 常见问题解决方案

### 问题 1：主题切换器不显示

**解决方案：**
1. 检查 `MyLayout.vue` 是否正确导入：
   ```vue
   import ThemeSwitcher from './ThemeSwitcher.vue'
   ```

2. 检查是否正确添加到模板：
   ```vue
   <template #nav-bar-content-after>
     <ThemeSwitcher />
   </template>
   ```

3. 重启开发服务器：
   ```bash
   # 停止当前服务器（Ctrl+C）
   npm run dev
   ```

### 问题 2：点击主题选项没有反应

**解决方案：**
1. 检查浏览器控制台是否有错误
2. 确认 `selectTheme` 函数被正确调用
3. 检查 CSS 文件是否正确加载

### 问题 3：样式部分生效，部分不生效

**解决方案：**
1. 检查 CSS 选择器的优先级
2. 确认主题 class 正确添加到 `<html>` 元素
3. 清除浏览器缓存（Ctrl+Shift+Delete）

### 问题 4：刷新页面后主题丢失

**解决方案：**
1. 检查 `loadSavedTheme` 函数是否在 `onMounted` 中调用
2. 检查 LocalStorage 是否正常工作
3. 确认 `applyTheme` 函数正确保存主题到 LocalStorage

## 📋 调试检查清单

- [ ] 主题切换按钮是否显示
- [ ] 点击按钮是否显示下拉菜单
- [ ] 下拉菜单是否显示 3 个主题选项
- [ ] 点击主题选项是否关闭下拉菜单
- [ ] 页面样式是否改变
- [ ] 浏览器控制台是否有日志输出
- [ ] HTML 元素是否添加了正确的 class
- [ ] CSS 文件是否成功加载
- [ ] LocalStorage 是否保存了主题选择
- [ ] 刷新页面后主题是否保持

## 🔧 手动测试命令

在浏览器控制台中运行以下命令进行手动测试：

```javascript
// 1. 检查当前主题
console.log(localStorage.getItem('system-vault-theme'))

// 2. 手动切换到极光主题
document.documentElement.classList.remove('theme-default', 'theme-aurora', 'theme-elegant-scholar')
document.documentElement.classList.add('theme-aurora')
localStorage.setItem('system-vault-theme', 'aurora')

// 3. 手动切换到学院风主题
document.documentElement.classList.remove('theme-default', 'theme-aurora', 'theme-elegant-scholar')
document.documentElement.classList.add('theme-elegant-scholar')
localStorage.setItem('system-vault-theme', 'elegant-scholar')

// 4. 手动切换回默认主题
document.documentElement.classList.remove('theme-default', 'theme-aurora', 'theme-elegant-scholar')
localStorage.setItem('system-vault-theme', 'default')

// 5. 检查 HTML 元素的 class
console.log(document.documentElement.className)
```

## 📞 需要帮助？

如果以上步骤都无法解决问题，请提供以下信息：

1. 浏览器控制台的完整错误信息
2. Network 标签中 CSS 文件的加载状态
3. HTML 元素的 class 属性值
4. LocalStorage 中的 `system-vault-theme` 值
5. 具体的问题描述和复现步骤

---

**祝调试顺利！** 🐛🔨
