<template>
  <div class="theme-switcher">
    <button 
      @click="toggleDropdown" 
      class="theme-toggle-btn"
      :title="`当前主题: ${currentThemeLabel}`"
      aria-label="选择主题"
    >
      <span class="theme-icon">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <circle cx="12" cy="12" r="3"></circle>
          <path d="M12 1v6m0 6v6m5.2-13.2l-4.2 4.2m0 6l4.2 4.2M23 12h-6m-6 0H1m18.2 5.2l-4.2-4.2m0-6l4.2-4.2"></path>
        </svg>
      </span>
      <span class="theme-label">{{ currentThemeLabel }}</span>
      <span class="dropdown-arrow">
        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <polyline points="6 9 12 15 18 9"></polyline>
        </svg>
      </span>
    </button>
    
    <!-- Theme Dropdown Menu -->
    <div v-if="showDropdown" class="theme-dropdown" @click="(e) => e.stopPropagation()">
      <div 
        v-for="theme in themes" 
        :key="theme.id"
        class="theme-option"
        :class="{ active: currentTheme === theme.id }"
        @click="selectTheme(theme.id)"
      >
        <div class="theme-option-header">
          <span class="theme-option-icon">{{ theme.icon }}</span>
          <span class="theme-option-name">{{ theme.name }}</span>
          <span v-if="currentTheme === theme.id" class="check-icon">✓</span>
        </div>
        <div class="theme-option-desc">{{ theme.description }}</div>
        <div class="theme-option-colors">
          <div 
            v-for="color in theme.colors" 
            :key="color"
            class="color-dot"
            :style="{ background: color }"
          ></div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const THEME_KEY = 'system-vault-theme'
const THEMES = {
  DEFAULT: 'default',
  AURORA: 'aurora',
  ELEGANT_SCHOLAR: 'elegant-scholar'
}

const themes = [
  {
    id: THEMES.DEFAULT,
    name: 'VitePress 默认',
    icon: '📘',
    description: 'VitePress 原生主题',
    colors: ['#3c8772', '#42b983', '#35495e']
  },
  {
    id: THEMES.AURORA,
    name: '极光主题',
    icon: '🌌',
    description: '渐变色彩 + 流动美学',
    colors: ['#667eea', '#764ba2', '#f093fb', '#4facfe']
  },
  {
    id: THEMES.ELEGANT_SCHOLAR,
    name: '优雅学院风',
    icon: '📖',
    description: '温暖舒适 + 阅读优先',
    colors: ['#6b7c4d', '#d97706', '#faf8f5', '#2c2416']
  }
]

const currentTheme = ref(THEMES.DEFAULT)
const showDropdown = ref(false)

const currentThemeLabel = computed(() => {
  const theme = themes.find(t => t.id === currentTheme.value)
  return theme ? theme.name : 'VitePress 默认'
})

const applyTheme = (theme) => {
  console.log('[ThemeSwitcher] Applying theme:', theme)
  const html = document.documentElement
  
  // Remove all theme classes
  html.classList.remove('theme-default', 'theme-aurora', 'theme-elegant-scholar')
  
  // Add new theme class (only if not default)
  if (theme !== THEMES.DEFAULT) {
    html.classList.add(`theme-${theme}`)
    console.log('[ThemeSwitcher] Added class:', `theme-${theme}`)
  } else {
    console.log('[ThemeSwitcher] Using default theme (no class added)')
  }
  
  // Save to localStorage
  localStorage.setItem(THEME_KEY, theme)
  
  currentTheme.value = theme
  console.log('[ThemeSwitcher] Current theme updated to:', theme)
  console.log('[ThemeSwitcher] HTML classes:', html.className)
}

const selectTheme = (themeId) => {
  console.log('[ThemeSwitcher] Theme selected:', themeId)
  applyTheme(themeId)
  showDropdown.value = false
}

const toggleDropdown = (event) => {
  console.log('[ThemeSwitcher] Toggle dropdown clicked!')
  console.log('[ThemeSwitcher] Current showDropdown:', showDropdown.value)
  showDropdown.value = !showDropdown.value
  console.log('[ThemeSwitcher] New showDropdown:', showDropdown.value)
  if (event) {
    event.stopPropagation()
  }
}

const closeDropdown = (event) => {
  console.log('[ThemeSwitcher] Document clicked, closing dropdown')
  if (showDropdown.value) {
    showDropdown.value = false
  }
}

const loadSavedTheme = () => {
  console.log('[ThemeSwitcher] Loading saved theme...')
  const savedTheme = localStorage.getItem(THEME_KEY)
  console.log('[ThemeSwitcher] Saved theme from localStorage:', savedTheme)
  
  if (savedTheme && Object.values(THEMES).includes(savedTheme)) {
    applyTheme(savedTheme)
  } else {
    // Default to VitePress default theme
    applyTheme(THEMES.DEFAULT)
  }
}

let keyboardHandler = null

onMounted(() => {
  loadSavedTheme()
  
  // Close dropdown when clicking outside
  document.addEventListener('click', closeDropdown)
  
  // Add keyboard shortcut (Ctrl/Cmd + K) to toggle dropdown
  keyboardHandler = (e) => {
    if ((e.ctrlKey || e.metaKey) && e.key === 'k') {
      e.preventDefault()
      toggleDropdown()
    }
    // ESC to close dropdown
    if (e.key === 'Escape' && showDropdown.value) {
      showDropdown.value = false
    }
  }
  
  window.addEventListener('keydown', keyboardHandler)
})

onUnmounted(() => {
  document.removeEventListener('click', closeDropdown)
  if (keyboardHandler) {
    window.removeEventListener('keydown', keyboardHandler)
  }
})
</script>

<style scoped>
.theme-switcher {
  position: relative;
  display: inline-flex;
  align-items: center;
}

.theme-toggle-btn {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem 1rem;
  background: var(--vp-c-bg-soft);
  border: 1px solid var(--vp-c-border);
  border-radius: 8px;
  color: var(--vp-c-text-1);
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  font-size: 0.875rem;
  font-weight: 500;
  outline: none;
  user-select: none;
}

.theme-toggle-btn:hover {
  background: var(--vp-c-bg-elv);
  border-color: var(--vp-c-brand-1);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.theme-toggle-btn:active {
  transform: translateY(0);
}

.theme-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 20px;
  height: 20px;
  color: var(--vp-c-brand-1);
}

.theme-icon svg {
  width: 100%;
  height: 100%;
}

.theme-label {
  font-family: 'Inter', sans-serif;
  white-space: nowrap;
}

.dropdown-arrow {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 16px;
  height: 16px;
  color: var(--vp-c-text-2);
  transition: transform 0.3s ease;
}

.theme-toggle-btn:hover .dropdown-arrow {
  color: var(--vp-c-brand-1);
}

/* Theme Dropdown */
.theme-dropdown {
  position: absolute;
  top: calc(100% + 0.5rem);
  right: 0;
  background: var(--vp-c-bg-elv);
  border: 1px solid var(--vp-c-border);
  border-radius: 12px;
  padding: 0.5rem;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
  z-index: 1000;
  min-width: 280px;
  animation: dropdown-appear 0.2s ease;
}

@keyframes dropdown-appear {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.theme-option {
  padding: 1rem;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s ease;
  margin-bottom: 0.5rem;
  border: 2px solid transparent;
}

.theme-option:last-child {
  margin-bottom: 0;
}

.theme-option:hover {
  background: var(--vp-c-bg-soft);
  border-color: var(--vp-c-brand-1);
}

.theme-option.active {
  background: var(--vp-c-brand-soft);
  border-color: var(--vp-c-brand-1);
}

.theme-option-header {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 0.5rem;
}

.theme-option-icon {
  font-size: 1.25rem;
}

.theme-option-name {
  font-weight: 600;
  color: var(--vp-c-text-1);
  flex: 1;
}

.check-icon {
  color: var(--vp-c-brand-1);
  font-weight: 700;
  font-size: 1.125rem;
}

.theme-option-desc {
  font-size: 0.75rem;
  color: var(--vp-c-text-2);
  margin-bottom: 0.75rem;
  line-height: 1.4;
}

.theme-option-colors {
  display: flex;
  gap: 0.375rem;
}

.color-dot {
  width: 1.25rem;
  height: 1.25rem;
  border-radius: 50%;
  border: 2px solid var(--vp-c-bg-elv);
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s ease;
}

.theme-option:hover .color-dot {
  transform: scale(1.1);
}

/* Mobile Responsive */
@media (max-width: 768px) {
  .theme-label {
    display: none;
  }
  
  .theme-toggle-btn {
    padding: 0.5rem;
  }
  
  .dropdown-arrow {
    display: none;
  }
  
  .theme-dropdown {
    right: auto;
    left: 50%;
    transform: translateX(-50%);
    min-width: 260px;
  }
}

/* Animations */
@keyframes theme-switch {
  0% {
    transform: rotate(0deg) scale(1);
  }
  50% {
    transform: rotate(180deg) scale(1.2);
  }
  100% {
    transform: rotate(360deg) scale(1);
  }
}

.theme-toggle-btn:active .theme-icon {
  animation: theme-switch 0.6s ease;
}
</style>
