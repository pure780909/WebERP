<template>
  <aside class="left-sidebar" :class="{ collapsed: isCollapsed }">
    <!-- 사이드바 토글 버튼 -->
    <button class="sidebar-toggle" @click="isCollapsed = !isCollapsed">
      {{ isCollapsed ? '▶' : '◀' }}
    </button>

    <div class="sidebar-inner" v-show="!isCollapsed">
      <!-- 회사 로고 -->
      <div class="sidebar-logo">
        <div class="logo-box">
          <span class="logo-icon">🏢</span>
          <span class="logo-name">Y-ERP</span>
        </div>
      </div>

      <!-- 즐겨찾기 -->
      <div class="sidebar-section">
        <div class="section-header">
          <span>⭐</span>
          <span>마이메뉴</span>
        </div>
      </div>

      <!-- 메뉴 트리 -->
      <div class="menu-tree">
        <div
          v-for="module in menus"
          :key="module.id"
          class="module-item"
        >
          <!-- 모듈 헤더 -->
          <div
            class="module-header"
            @click="toggleModule(module.id)"
          >
            <span class="module-icon">{{ module.icon }}</span>
            <span class="module-label">{{ module.label }}</span>
            <span class="module-arrow">{{ expandedModules.has(module.id) ? '▾' : '▸' }}</span>
          </div>

          <!-- 서브메뉴 -->
          <div v-if="expandedModules.has(module.id)" class="submenu">
            <template v-for="child in module.children" :key="child.id">
              <!-- 중메뉴 (하위 있는 경우) -->
              <div v-if="child.children" class="submenu-group">
                <div
                  class="submenu-header"
                  @click="toggleGroup(child.id)"
                >
                  <span class="submenu-arrow">{{ expandedGroups.has(child.id) ? '▾' : '▸' }}</span>
                  <span>{{ child.label }}</span>
                </div>
                <div v-if="expandedGroups.has(child.id)" class="submenu-items">
                  <div
                    v-for="item in child.children"
                    :key="item.id"
                    class="menu-item"
                    :class="{ active: activeMenuId === item.id }"
                    @click="selectMenu(item)"
                  >
                    <span class="menu-bullet">•</span>
                    {{ item.label }}
                  </div>
                </div>
              </div>

              <!-- 단일 메뉴 -->
              <div
                v-else
                class="menu-item flat"
                :class="{ active: activeMenuId === child.id }"
                @click="selectMenu(child)"
              >
                <span class="menu-bullet">•</span>
                {{ child.label }}
              </div>
            </template>
          </div>
        </div>
      </div>
    </div>
  </aside>
</template>

<script setup>
import { ref } from 'vue'

const props = defineProps({
  menus: Array
})
const emit = defineEmits(['menu-click'])

const isCollapsed = ref(false)
const expandedModules = ref(new Set(['accounting']))
const expandedGroups = ref(new Set(['acc-input']))
const activeMenuId = ref(null)

function toggleModule(id) {
  if (expandedModules.value.has(id)) {
    expandedModules.value.delete(id)
  } else {
    expandedModules.value.add(id)
  }
}

function toggleGroup(id) {
  if (expandedGroups.value.has(id)) {
    expandedGroups.value.delete(id)
  } else {
    expandedGroups.value.add(id)
  }
}

function selectMenu(item) {
  activeMenuId.value = item.id
  emit('menu-click', item)
}
</script>

<style scoped>
.left-sidebar {
  width: 200px;
  min-width: 200px;
  background: #1a2b3c;
  color: #c5d8ea;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  transition: width 0.2s, min-width 0.2s;
  position: relative;
  border-right: 1px solid #0d1e2c;
}
.left-sidebar.collapsed {
  width: 32px;
  min-width: 32px;
}

.sidebar-toggle {
  position: absolute;
  right: -12px;
  top: 50%;
  transform: translateY(-50%);
  z-index: 10;
  width: 24px;
  height: 40px;
  background: #2a4a73;
  border: 1px solid #3a6a9f;
  color: #7ecbff;
  cursor: pointer;
  border-radius: 0 4px 4px 0;
  font-size: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.sidebar-inner {
  display: flex;
  flex-direction: column;
  height: 100%;
  overflow: hidden;
}

.sidebar-logo {
  padding: 12px 10px;
  border-bottom: 1px solid rgba(255,255,255,0.08);
}
.logo-box {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 10px;
  background: rgba(255,255,255,0.06);
  border-radius: 6px;
  cursor: pointer;
}
.logo-icon {
  font-size: 18px;
}
.logo-name {
  font-size: 15px;
  font-weight: 700;
  color: #7ecbff;
  letter-spacing: 1px;
}

.sidebar-section {
  padding: 6px 10px;
  border-bottom: 1px solid rgba(255,255,255,0.05);
}
.section-header {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 6px 8px;
  font-size: 12px;
  color: #7a9ec5;
  cursor: pointer;
  border-radius: 4px;
  transition: background 0.15s;
}
.section-header:hover {
  background: rgba(255,255,255,0.06);
}

.menu-tree {
  flex: 1;
  overflow-y: auto;
  padding: 4px 0;
}

.module-item {
  border-bottom: 1px solid rgba(255,255,255,0.04);
}

.module-header {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 8px 12px;
  cursor: pointer;
  font-size: 12px;
  font-weight: 600;
  color: #b8d4f0;
  transition: background 0.15s;
}
.module-header:hover {
  background: rgba(255,255,255,0.08);
}
.module-icon {
  font-size: 14px;
}
.module-label {
  flex: 1;
}
.module-arrow {
  font-size: 10px;
  color: #6a8aa8;
}

.submenu {
  background: rgba(0,0,0,0.15);
}

.submenu-group {
  border-top: 1px solid rgba(255,255,255,0.04);
}

.submenu-header {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 6px 16px;
  font-size: 12px;
  color: #8fb8d8;
  cursor: pointer;
  transition: background 0.15s;
}
.submenu-header:hover {
  background: rgba(255,255,255,0.06);
  color: #c5d8ea;
}
.submenu-arrow {
  font-size: 9px;
}

.submenu-items {
  background: rgba(0,0,0,0.1);
}

.menu-item {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 5px 28px;
  font-size: 12px;
  color: #7a9ec5;
  cursor: pointer;
  transition: background 0.15s, color 0.15s;
}
.menu-item.flat {
  padding-left: 20px;
}
.menu-item:hover {
  background: rgba(126,203,255,0.1);
  color: #c5d8ea;
}
.menu-item.active {
  background: rgba(126,203,255,0.15);
  color: #7ecbff;
  font-weight: 600;
}
.menu-bullet {
  font-size: 10px;
  color: #4a7a9e;
}
.menu-item.active .menu-bullet {
  color: #7ecbff;
}
</style>
