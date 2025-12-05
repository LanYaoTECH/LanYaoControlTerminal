<template>
  <div class="app-container">
    <!-- 侧边栏导航 -->
    <a-layout-sider 
      :width="240" 
      class="app-aside" 
      :collapsed="!isSidebarOpen" 
      :collapsible="true" 
      @collapse="onSidebarCollapse" 
      @expand="onSidebarExpand"
      :trigger="null"
    >
      <div class="logo">
        <h1>澜鳐控制终端</h1>
      </div>
      <a-menu
        :default-selected-keys="[activeMenu]"
        mode="vertical"
        theme="dark"
        @select="handleMenuSelect"
      >
        <a-menu-item key="/device-control">
          <template #icon>
            <icon name="devices" />
          </template>
          <span>设备控制</span>
        </a-menu-item>
        <a-menu-item key="/device-manage">
          <template #icon>
            <icon name="settings" />
          </template>
          <span>设备管理</span>
        </a-menu-item>
        <a-menu-item key="/logs">
          <template #icon>
            <icon name="file-text" />
          </template>
          <span>日志管理</span>
        </a-menu-item>
        <a-menu-item key="/gateway">
          <template #icon>
            <icon name="wifi" />
          </template>
          <span>网关管理</span>
        </a-menu-item>
        <a-menu-item key="/user">
          <template #icon>
            <icon name="user" />
          </template>
          <span>用户管理</span>
        </a-menu-item>
      </a-menu>
      
      <!-- 无用户信息区域 -->
    </a-layout-sider>

    <!-- 主内容区域 -->
    <a-layout>
      <!-- 自定义标题栏 -->
      <a-layout-header class="custom-titlebar">
        <div class="titlebar-left">
          <a-button
            type="text"
            icon="menu"
            size="large"
            @click="toggleSidebar"
            class="sidebar-toggle-btn"
          />
          <div class="logo-mini" v-if="!isSidebarOpen">
            <h2>澜鳐</h2>
          </div>
        </div>
        <div class="titlebar-center">
          <div class="breadcrumb">
            <span class="breadcrumb-item">{{ currentPageTitle }}</span>
          </div>
        </div>
        <div class="titlebar-right">
          <a-button
            type="text"
            icon="refresh"
            size="large"
            class="header-btn"
            @click="$router.go(0)"
          />
          <a-button
            type="text"
            icon="setting"
            size="large"
            class="header-btn"
          />
        </div>
      </a-layout-header>

      <!-- 内容区域 -->
      <a-layout-content class="app-main">
        <router-view />
      </a-layout-content>
    </a-layout>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import Icon from '@arco-design/web-vue/es/icon'

// 路由
const route = useRoute()
const router = useRouter()

// 侧边栏状态
const isSidebarOpen = ref(true)

// 无需用户状态

// 计算当前激活的菜单
const activeMenu = computed(() => {
  return route.path
})

// 计算当前页面标题
const currentPageTitle = computed(() => {
  return route.meta.title || '澜鳐控制终端'
})

// 切换侧边栏
const toggleSidebar = () => {
  console.log('Toggle sidebar called, current state:', isSidebarOpen.value)
  isSidebarOpen.value = !isSidebarOpen.value
  console.log('New sidebar state:', isSidebarOpen.value)
}

// 侧边栏折叠事件
const onSidebarCollapse = () => {
  console.log('Sidebar collapsed event')
  isSidebarOpen.value = false
}

// 侧边栏展开事件
const onSidebarExpand = () => {
  console.log('Sidebar expanded event')
  isSidebarOpen.value = true
}

// 处理菜单选择
const handleMenuSelect = (key: any) => {
  console.log('Menu select called with:', key)
  // 如果key是对象，获取其中的key属性
  const menuKey = typeof key === 'string' ? key : key.key
  console.log('Navigating to:', menuKey)
  router.push(menuKey)
}
</script>

<style>
/* 全局样式重置 */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body {
  width: 100%;
  height: 100%;
  overflow: hidden;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  font-size: 14px;
  line-height: 1.5;
  color: #1d2129;
  background-color: #f0f2f5;
}

#app {
  width: 100%;
  height: 100%;
  overflow: hidden;
}

/* 全局CSS变量定义 - 统一排版规范 */
:root {
  /* 主色调 */
  --primary-color: #165dff;
  --primary-hover-color: #4080ff;
  --primary-active-color: #0947d0;
  
  /* 辅助色 */
  --success-color: #00b42a;
  --warning-color: #ff7d00;
  --error-color: #f53f3f;
  --info-color: #86909c;
  
  /* 中性色 */
  --neutral-1: #1d2129;
  --neutral-2: #4e5969;
  --neutral-3: #86909c;
  --neutral-4: #c9cdd4;
  --neutral-5: #e5e6eb;
  --neutral-6: #f2f3f5;
  --neutral-7: #f7f8fa;
  --neutral-8: #ffffff;
  
  /* 字体大小 */
  --font-size-extra-small: 12px;
  --font-size-small: 13px;
  --font-size-base: 14px;
  --font-size-medium: 16px;
  --font-size-large: 18px;
  --font-size-extra-large: 20px;
  --font-size-super-large: 24px;
  
  /* 字体粗细 */
  --font-weight-normal: 400;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --font-weight-bold: 700;
  
  /* 行高 */
  --line-height-base: 1.5;
  --line-height-large: 1.8;
  
  /* 间距 */
  --spacing-extra-small: 4px;
  --spacing-small: 8px;
  --spacing-medium: 12px;
  --spacing-large: 16px;
  --spacing-extra-large: 20px;
  --spacing-super-large: 24px;
  --spacing-ultra-large: 32px;
  
  /* 圆角 */
  --border-radius-small: 4px;
  --border-radius-base: 6px;
  --border-radius-large: 8px;
  
  /* 阴影 */
  --shadow-small: 0 2px 8px rgba(0, 0, 0, 0.08);
  --shadow-medium: 0 4px 16px rgba(0, 0, 0, 0.12);
  --shadow-large: 0 8px 24px rgba(0, 0, 0, 0.16);
  
  /* 过渡动画 */
  --transition-base: all 0.3s ease;
}
</style>

<style scoped>
.app-container {
  display: flex;
  height: 100vh;
  overflow: hidden;
  background-color: var(--neutral-6);
}

.app-aside {
  background-color: #001529;
  color: #fff;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  box-shadow: 2px 0 8px rgba(0, 0, 0, 0.1);
  transition: var(--transition-base);
}

.logo {
  padding: var(--spacing-super-large) var(--spacing-extra-large);
  text-align: center;
  border-bottom: 1px solid #1f2d3d;
  background: linear-gradient(135deg, #001529 0%, #001f3f 100%);
}

.logo h1 {
  margin: 0;
  font-size: var(--font-size-extra-large);
  font-weight: var(--font-weight-bold);
  letter-spacing: 0.5px;
}

/* 自定义标题栏样式 */
.custom-titlebar {
  display: flex;
  align-items: center;
  height: 64px;
  background-color: var(--neutral-8);
  border-bottom: 1px solid var(--neutral-5);
  box-shadow: var(--shadow-small);
  padding: 0 var(--spacing-super-large);
  z-index: 100;
  position: relative;
}

.titlebar-left {
  display: flex;
  align-items: center;
  gap: var(--spacing-large);
}

.sidebar-toggle-btn {
  border-radius: var(--border-radius-base);
  transition: var(--transition-base);
  font-size: 20px;
  color: var(--neutral-2);
}

.sidebar-toggle-btn:hover {
  background-color: var(--neutral-6);
  color: var(--primary-color);
  transform: scale(1.1);
}

.logo-mini {
  padding: var(--spacing-small) 0;
  transition: var(--transition-base);
}

.logo-mini:hover {
  opacity: 0.8;
}

.logo-mini h2 {
  margin: 0;
  font-size: var(--font-size-large);
  font-weight: var(--font-weight-bold);
  color: var(--neutral-1);
  letter-spacing: 0.5px;
  transition: var(--transition-base);
}

.titlebar-center {
  flex: 1;
  padding-left: var(--spacing-super-large);
}

.breadcrumb {
  display: flex;
  align-items: center;
  gap: var(--spacing-small);
}

.breadcrumb-item {
  font-size: var(--font-size-large);
  font-weight: var(--font-weight-semibold);
  color: var(--neutral-1);
  transition: var(--transition-base);
}

.breadcrumb-item:hover {
  color: var(--primary-color);
}

.titlebar-right {
  display: flex;
  align-items: center;
  gap: var(--spacing-small);
}

.header-btn {
  border-radius: var(--border-radius-base);
  transition: var(--transition-base);
  font-size: 20px;
  color: var(--neutral-2);
  position: relative;
}

.header-btn:hover {
  background-color: var(--neutral-6);
  color: var(--primary-color);
  transform: scale(1.1);
}

/* 添加按钮点击效果 */
.header-btn:active,
.sidebar-toggle-btn:active {
  transform: scale(0.95);
}

/* 为菜单添加平滑过渡 */
.a-menu {
  transition: var(--transition-base);
  background-color: #001529 !important;
}

/* 菜单项基础样式 */
.a-menu-item {
  transition: var(--transition-base) !important;
  color: #ffffff !important;
  background-color: transparent !important;
}

/* 菜单项悬停效果 */
.a-menu-item:hover {
  background-color: rgba(255, 255, 255, 0.15) !important;
  color: #ffffff !important;
}

/* 菜单项激活效果 */
.a-menu-item-selected {
  background-color: rgba(22, 93, 255, 0.4) !important;
  border-right: 3px solid var(--primary-color) !important;
  color: #ffffff !important;
}

/* 菜单项文字颜色 */
.a-menu-item span {
  color: inherit !important;
}

/* 深色主题下的菜单文字颜色 */
.a-menu-dark .a-menu-item {
  color: #ffffff !important;
}

.a-menu-dark .a-menu-item-selected {
  color: #ffffff !important;
  background-color: rgba(22, 93, 255, 0.4) !important;
}

.a-menu-dark .a-menu-item:hover {
  color: #ffffff !important;
  background-color: rgba(255, 255, 255, 0.15) !important;
}

/* 内容区域样式 */
.app-main {
  padding: var(--spacing-super-large);
  height: 100%;
  overflow-y: auto;
  background-color: var(--neutral-6);
}

/* 响应式设计 */
@media (max-width: 1200px) {
  .custom-titlebar {
    padding: 0 var(--spacing-large);
  }
  
  .app-main {
    padding: var(--spacing-large);
  }
}

@media (max-width: 768px) {
  .custom-titlebar {
    padding: 0 var(--spacing-medium);
    height: 56px;
  }
  
  .titlebar-center {
    padding-left: var(--spacing-large);
  }
  
  .breadcrumb-item {
    font-size: var(--font-size-medium);
  }
  
  .app-main {
    padding: var(--spacing-medium);
  }
}

@media (max-width: 480px) {
  .titlebar-right {
    display: none;
  }
  
  .logo-mini h2 {
    font-size: var(--font-size-medium);
  }
  
  .app-main {
    padding: var(--spacing-small);
  }
}
</style>