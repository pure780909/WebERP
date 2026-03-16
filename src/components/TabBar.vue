<template>
  <div class="tab-bar" @click="closeMenu">
    <!-- 탭이 많을 때 경고 -->
    <div v-if="tabs.length >= 12" class="tab-warning">
      ⚠ 탭이 많습니다 ({{ tabs.length }}개). 불필요한 탭을 닫아주세요.
    </div>

    <div class="tabs-wrapper">
      <div
        v-for="tab in tabs"
        :key="tab.id"
        class="tab-item"
        :class="{ active: activeTab === tab.id }"
        @click="$emit('change', tab.id)"
        @contextmenu.prevent="openMenu($event, tab)"
      >
        <span class="tab-label">{{ tab.label }}</span>
        <button
          v-if="tab.closable"
          class="tab-close"
          @click.stop="$emit('close', tab.id)"
        >✕</button>
      </div>
    </div>

    <!-- 탭 우측 버튼들 -->
    <div class="tab-actions">
      <button class="tab-action-btn" title="새로고침" @click.stop="$emit('refresh')">↺</button>
      <button class="tab-action-btn" title="전체 닫기" @click.stop="$emit('close-all')">⊠</button>
    </div>

    <!-- 우클릭 컨텍스트 메뉴 -->
    <Teleport to="body">
      <div
        v-if="menu.visible"
        class="ctx-menu"
        :style="{ top: menu.y + 'px', left: menu.x + 'px' }"
        @click.stop
      >
        <button
          class="ctx-item"
          :disabled="!menu.tab?.closable"
          @click="handleClose"
        >
          <span class="ctx-icon">✕</span> 닫기
        </button>
        <div class="ctx-divider"></div>
        <button class="ctx-item" @click="handleCloseOthers">
          <span class="ctx-icon">◧</span> 이 창 제외하고 닫기
        </button>
        <button class="ctx-item" @click="handleCloseAll">
          <span class="ctx-icon">⊠</span> 모두 닫기
        </button>
      </div>
    </Teleport>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  tabs: Array,
  activeTab: String
})
const emit = defineEmits(['change', 'close', 'close-others', 'close-all', 'refresh'])

const menu = ref({ visible: false, x: 0, y: 0, tab: null })

function openMenu(e, tab) {
  // 화면 밖으로 나가지 않도록 위치 보정
  const menuWidth  = 200
  const menuHeight = 110
  const x = Math.min(e.clientX, window.innerWidth  - menuWidth  - 8)
  const y = Math.min(e.clientY, window.innerHeight - menuHeight - 8)
  menu.value = { visible: true, x, y, tab }
}

function closeMenu() {
  menu.value.visible = false
}

function handleClose() {
  if (menu.value.tab?.closable) emit('close', menu.value.tab.id)
  closeMenu()
}

function handleCloseOthers() {
  emit('close-others', menu.value.tab.id)
  closeMenu()
}

function handleCloseAll() {
  emit('close-all')
  closeMenu()
}

// 외부 클릭 시 메뉴 닫기
onMounted(()  => document.addEventListener('click', closeMenu))
onUnmounted(() => document.removeEventListener('click', closeMenu))
</script>

<style scoped>
.tab-warning {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  background: #fff3cd;
  color: #856404;
  border: 1px solid #ffc107;
  border-radius: 0 0 4px 4px;
  padding: 2px 10px;
  font-size: 11px;
  z-index: 10;
  white-space: nowrap;
}

.tab-bar {
  position: relative;
  display: flex;
  align-items: flex-end;
  background: #e8edf2;
  border-bottom: 2px solid #2a4a73;
  padding: 4px 8px 0;
  gap: 2px;
  min-height: 36px;
  flex-shrink: 0;
}

.tabs-wrapper {
  display: flex;
  align-items: flex-end;
  gap: 2px;
  flex: 1;
  overflow-x: auto;
  overflow-y: hidden;
}
.tabs-wrapper::-webkit-scrollbar { height: 3px; }

.tab-item {
  display: flex;
  align-items: center;
  gap: 4px;
  padding: 5px 12px;
  background: #d0d8e4;
  border: 1px solid #b0bec8;
  border-bottom: none;
  border-radius: 4px 4px 0 0;
  cursor: pointer;
  font-size: 12px;
  color: #555;
  white-space: nowrap;
  transition: background 0.15s;
  min-width: 60px;
  user-select: none;
}
.tab-item:hover  { background: #c0ccd8; }
.tab-item.active {
  background: #fff;
  color: #1e3a5f;
  font-weight: 600;
  border-color: #2a4a73;
  border-bottom-color: #fff;
  z-index: 1;
}

.tab-label {
  max-width: 120px;
  overflow: hidden;
  text-overflow: ellipsis;
}

.tab-close {
  background: transparent;
  border: none;
  color: #999;
  cursor: pointer;
  font-size: 10px;
  padding: 0 2px;
  border-radius: 2px;
  line-height: 1;
  display: flex;
  align-items: center;
  transition: color 0.15s, background 0.15s;
}
.tab-close:hover { color: #e55; background: rgba(255,0,0,0.08); }

.tab-actions {
  display: flex;
  align-items: center;
  gap: 4px;
  padding-bottom: 2px;
}
.tab-action-btn {
  background: transparent;
  border: 1px solid #b0bec8;
  color: #666;
  cursor: pointer;
  width: 24px;
  height: 24px;
  border-radius: 3px;
  font-size: 13px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.15s;
}
.tab-action-btn:hover { background: #c0ccd8; }
</style>

<!-- 컨텍스트 메뉴는 body에 Teleport되므로 scoped 제거 -->
<style>
.ctx-menu {
  position: fixed;
  z-index: 9999;
  background: #fff;
  border: 1px solid #c0cdd8;
  border-radius: 4px;
  box-shadow: 0 4px 16px rgba(0,0,0,0.18);
  min-width: 190px;
  padding: 4px 0;
  font-size: 13px;
}

.ctx-item {
  display: flex;
  align-items: center;
  gap: 8px;
  width: 100%;
  padding: 7px 16px;
  background: transparent;
  border: none;
  cursor: pointer;
  color: #222;
  font-size: 12px;
  font-family: 'Malgun Gothic', sans-serif;
  text-align: left;
  transition: background 0.1s;
}
.ctx-item:hover:not(:disabled) { background: #e8f0fa; color: #1e3a5f; }
.ctx-item:disabled { color: #bbb; cursor: not-allowed; }

.ctx-icon {
  font-size: 12px;
  width: 16px;
  text-align: center;
  color: #6a8aaa;
}
.ctx-item:hover:not(:disabled) .ctx-icon { color: #2a6099; }

.ctx-divider {
  height: 1px;
  background: #e8ecf2;
  margin: 3px 0;
}
</style>
