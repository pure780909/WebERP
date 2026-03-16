<template>
  <header class="app-header">
    <!-- 상단 툴바 -->
    <div class="header-toolbar">
      <div class="toolbar-logo">
        <span class="logo-text">Y-ERP</span>
      </div>
      <div class="toolbar-buttons">
        <button
          v-for="btn in toolbarButtons"
          :key="btn.id"
          class="toolbar-btn"
          :class="{ danger: btn.danger }"
          :title="btn.label"
        >
          <span class="btn-icon">{{ btn.icon }}</span>
          <span class="btn-label">{{ btn.label }}</span>
        </button>
      </div>
      <div class="header-right">
        <div class="search-box">
          <input
            v-model="searchQuery"
            type="text"
            placeholder="검색할 메뉴를 입력하세요..."
            class="search-input"
          />
          <button class="search-btn">🔍</button>
        </div>
        <div class="user-info">
          <span class="user-company">{{ currentUser.company }}</span>
          <span class="user-divider">|</span>
          <span class="user-name">{{ currentUser.name }}</span>
          <span class="user-divider">|</span>
          <button class="header-link">가수변경</button>
          <button class="header-link">회사변경</button>
          <button class="header-link">부가기능 ▾</button>
        </div>
        <button class="chatbot-toggle-btn" @click="$emit('toggle-chatbot')" title="챗봇">
          💬
        </button>
      </div>
    </div>

    <!-- 브레드크럼 / 현재위치 -->
    <div class="header-nav">
      <span class="nav-home">🏠 메인 화면</span>
      <span class="nav-sep">›</span>
      <span class="nav-current">전체 메뉴</span>
      <span v-if="currentPage" class="nav-sep">›</span>
      <span v-if="currentPage" class="nav-current active">{{ currentPage }}</span>
    </div>
  </header>
</template>

<script setup>
import { ref } from 'vue'

const props = defineProps({
  currentUser: Object,
  currentPage: String
})
defineEmits(['toggle-chatbot'])

const searchQuery = ref('')

const toolbarButtons = [
  { id: 'close',   label: '닫기',   icon: '✕' , danger: false },
  { id: 'code',    label: '코드',   icon: '📋', danger: false },
  { id: 'help',    label: '도움말', icon: '❓', danger: false },
  { id: 'delete',  label: '삭제',   icon: '🗑', danger: true  },
  { id: 'print',   label: '인쇄',   icon: '🖨', danger: false },
  { id: 'search',  label: '조회',   icon: '🔍', danger: false },
  { id: 'excel',   label: '엑셀',   icon: '📗', danger: false },
  { id: 'find',    label: '찾기',   icon: '🔎', danger: false },
  { id: 'split',   label: '화면분리',icon: '⊞', danger: false },
  { id: 'sign',    label: '전자결재',icon: '✍', danger: false },
  { id: 'manual',  label: '매뉴얼', icon: '📖', danger: false },
  { id: 'market',  label: '마켓',   icon: '🛒', danger: false },
]
</script>

<style scoped>
.app-header {
  background: #1e3a5f;
  color: #fff;
  user-select: none;
  box-shadow: 0 2px 6px rgba(0,0,0,0.3);
  z-index: 100;
}

.header-toolbar {
  display: flex;
  align-items: center;
  height: 48px;
  padding: 0 8px;
  gap: 4px;
  background: linear-gradient(180deg, #2a4a73 0%, #1e3a5f 100%);
}

.toolbar-logo {
  min-width: 80px;
  padding: 0 8px;
}
.logo-text {
  font-size: 18px;
  font-weight: 700;
  color: #7ecbff;
  letter-spacing: 1px;
}

.toolbar-buttons {
  display: flex;
  align-items: center;
  gap: 2px;
  flex: 1;
  overflow: hidden;
}

.toolbar-btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  background: transparent;
  border: none;
  color: #d0e8ff;
  cursor: pointer;
  padding: 4px 8px;
  border-radius: 4px;
  min-width: 46px;
  font-size: 11px;
  gap: 2px;
  transition: background 0.15s;
}
.toolbar-btn:hover {
  background: rgba(255,255,255,0.15);
}
.toolbar-btn.danger {
  color: #ff9090;
}
.btn-icon {
  font-size: 14px;
  line-height: 1;
}
.btn-label {
  font-size: 10px;
  white-space: nowrap;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-left: auto;
}

.search-box {
  display: flex;
  align-items: center;
  background: rgba(255,255,255,0.12);
  border: 1px solid rgba(255,255,255,0.25);
  border-radius: 16px;
  overflow: hidden;
  height: 28px;
}
.search-input {
  background: transparent;
  border: none;
  color: #fff;
  padding: 0 10px;
  width: 200px;
  font-size: 12px;
  outline: none;
}
.search-input::placeholder {
  color: rgba(255,255,255,0.5);
}
.search-btn {
  background: transparent;
  border: none;
  color: #fff;
  padding: 0 8px;
  cursor: pointer;
  font-size: 13px;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 12px;
  color: #b8d4f0;
}
.user-company {
  color: #7ecbff;
  font-weight: 600;
}
.user-name {
  color: #fff;
  font-weight: 600;
}
.user-divider {
  color: rgba(255,255,255,0.3);
}
.header-link {
  background: transparent;
  border: none;
  color: #b8d4f0;
  cursor: pointer;
  font-size: 11px;
  padding: 2px 4px;
  border-radius: 2px;
  transition: color 0.15s;
}
.header-link:hover {
  color: #fff;
}

.chatbot-toggle-btn {
  background: rgba(255,255,255,0.15);
  border: 1px solid rgba(255,255,255,0.3);
  color: #fff;
  border-radius: 50%;
  width: 32px;
  height: 32px;
  cursor: pointer;
  font-size: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.15s;
}
.chatbot-toggle-btn:hover {
  background: rgba(255,255,255,0.25);
}

/* 브레드크럼 */
.header-nav {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 4px 12px;
  background: #163050;
  font-size: 12px;
  color: #7a9ec5;
  border-top: 1px solid rgba(255,255,255,0.08);
}
.nav-home {
  cursor: pointer;
  color: #7ecbff;
}
.nav-home:hover {
  color: #fff;
}
.nav-sep {
  color: rgba(255,255,255,0.3);
}
.nav-current {
  color: #a0bdd8;
}
.nav-current.active {
  color: #fff;
  font-weight: 600;
}
</style>
