<template>
  <div class="erp-layout">
    <!-- 헤더 -->
    <AppHeader
      :current-user="currentUser"
      @toggle-chatbot="toggleChatbot"
    />

    <div class="erp-body">
      <!-- 좌측 사이드바 -->
      <LeftSidebar
        :menus="menuTree"
        @menu-click="openTab"
      />

      <!-- 메인 컨텐츠 -->
      <main class="erp-main">
        <!-- 탭바 -->
        <TabBar
          :tabs="openTabs"
          :active-tab="activeTab"
          @change="setActiveTab"
          @close="closeTab"
          @close-others="closeOthers"
          @close-all="closeAll"
        />

        <!-- 컨텐츠 영역: KeepAlive로 최대 MAX_TABS개만 캐싱 (LRU) -->
        <div class="erp-content">
          <KeepAlive :max="MAX_CACHED_TABS">
            <component
              :is="activeTab === 'main' ? Dashboard : getTabComponent(activeTab)"
              :key="activeTab"
              class="tab-screen"
            />
          </KeepAlive>
        </div>
      </main>

      <!-- 우측 챗봇 패널 -->
      <ChatbotPanel
        :visible="chatbotVisible"
        @close="chatbotVisible = false"
      />
    </div>

    <!-- 하단 상태바 -->
    <StatusBar :info="statusInfo" />
  </div>
</template>

<script setup>
import { ref, defineAsyncComponent } from 'vue'
import AppHeader from './components/AppHeader.vue'
import LeftSidebar from './components/LeftSidebar.vue'
import TabBar from './components/TabBar.vue'
import ChatbotPanel from './components/ChatbotPanel.vue'
import StatusBar from './components/StatusBar.vue'
import Dashboard from './components/Dashboard.vue'

// 동시에 메모리에 유지할 최대 탭 수 (LRU: 초과 시 가장 오래된 것 자동 해제)
const MAX_CACHED_TABS = 10
// 탭을 이 이상 열면 경고
const MAX_OPEN_TABS = 15

const currentUser = ref({ name: '이재윤', company: '당산사업장', role: '관리자' })
const chatbotVisible = ref(false)
const activeTab = ref('main')

const openTabs = ref([
  { id: 'main', label: '메인', closable: false }
])

const menuTree = ref([
  {
    id: 'AC', label: '회계관리', icon: '📊',
    children: [
      {
        id: 'AC0100', label: '전표입력',
        children: [
          { id: 'AC0101', label: '일반전표입력' },
          { id: 'AC0102', label: '매입매출전표입력' },
          { id: 'AC0103', label: '전표승인' },
          { id: 'AC0104', label: '업무용승용차운행기록부' },
        ]
      },
      {
        id: 'AC0200', label: '전표입력(자동부)',
        children: [
          { id: 'AC0201', label: '자동전표관리' },
        ]
      },
      {
        id: 'AC0300', label: '자금관리',
        children: [
          { id: 'AC0301', label: '자금관리' },
        ]
      },
      {
        id: 'AC0400', label: '결산관리',
        children: [
          { id: 'AC0401', label: '결산관리' },
        ]
      },
    ]
  },
  {
    id: 'HR', label: '인사급여', icon: '👥',
    children: [
      { id: 'HR0100', label: '직원관리', children: [{ id: 'HR0101', label: '직원관리' }] },
      { id: 'HR0200', label: '급여관리', children: [{ id: 'HR0201', label: '급여관리' }] },
      { id: 'HR0300', label: '근태관리', children: [{ id: 'HR0301', label: '근태관리' }] },
    ]
  },
  {
    id: 'PM', label: '영업관리', icon: '💼',
    children: [
      { id: 'PM0100', label: '수주관리', children: [{ id: 'PM0101', label: '수주관리' }] },
      { id: 'PM0200', label: '출하관리', children: [{ id: 'PM0201', label: '출하관리' }] },
      { id: 'PM0300', label: '매출관리', children: [{ id: 'PM0301', label: '매출관리' }] },
    ]
  },
  {
    id: 'PU', label: '구매/자재', icon: '📦',
    children: [
      { id: 'PU0100', label: '발주관리', children: [{ id: 'PU0101', label: '발주관리' }] },
      { id: 'PU0200', label: '입고관리', children: [{ id: 'PU0201', label: '입고관리' }] },
      { id: 'PU0300', label: '매입관리', children: [{ id: 'PU0301', label: '매입관리' }] },
    ]
  },
  {
    id: 'PD', label: '생산관리', icon: '🏭',
    children: [
      { id: 'PD0100', label: '생산계획', children: [{ id: 'PD0101', label: '생산계획' }] },
      { id: 'PD0200', label: '작업지시', children: [{ id: 'PD0201', label: '작업지시' }] },
      { id: 'PD0300', label: '생산실적', children: [{ id: 'PD0301', label: '생산실적' }] },
    ]
  },
])

const statusInfo = ref({
  company: '[1000]테스트회사-104_DB1',
  fiscalYear: '회계년도 : 12기  2022년 1월 1일부터 ~ 2022년 12월 31일까지',
  currentYear: '원년도 : 2025년',
  user: '이재윤 (heartbeat)',
  time: '2025/03/12 14:39:04'
})

function openTab(menu) {
  const exists = openTabs.value.find(t => t.id === menu.id)
  if (!exists) {
    // 최대 탭 수 초과 시 가장 오래된 탭(메인 제외) 자동 닫기
    if (openTabs.value.length >= MAX_OPEN_TABS) {
      const oldest = openTabs.value.find(t => t.closable)
      if (oldest) closeTab(oldest.id)
    }
    openTabs.value.push({ id: menu.id, label: menu.label, closable: true })
  }
  activeTab.value = menu.id
}

function setActiveTab(tabId) {
  activeTab.value = tabId
}

function closeTab(tabId) {
  const idx = openTabs.value.findIndex(t => t.id === tabId)
  if (idx !== -1) {
    openTabs.value.splice(idx, 1)
    if (activeTab.value === tabId) {
      activeTab.value = openTabs.value[Math.max(0, idx - 1)]?.id || 'main'
    }
  }
}

function closeOthers(tabId) {
  // 메인 탭과 현재 탭만 남기고 나머지 닫기
  openTabs.value = openTabs.value.filter(t => !t.closable || t.id === tabId)
  activeTab.value = tabId
}

function closeAll() {
  // 메인 탭만 남기고 모두 닫기
  openTabs.value = openTabs.value.filter(t => !t.closable)
  activeTab.value = 'main'
}

function toggleChatbot() {
  chatbotVisible.value = !chatbotVisible.value
}

// 화면 코드 → AsyncComponent 캐시 (매 렌더링마다 새로 생성하면 KeepAlive 무력화됨)
const screenComponents = {
  AC0101: defineAsyncComponent(() => import('./views/AC/AC0100/AC0101.vue')),
  AC0102: defineAsyncComponent(() => import('./views/AC/AC0100/AC0102.vue')),
  AC0103: defineAsyncComponent(() => import('./views/AC/AC0100/AC0103.vue')),
  AC0104: defineAsyncComponent(() => import('./views/AC/AC0100/AC0104.vue')),
  AC0201: defineAsyncComponent(() => import('./views/AC/AC0200/AC0201.vue')),
  AC0301: defineAsyncComponent(() => import('./views/AC/AC0300/AC0301.vue')),
  AC0401: defineAsyncComponent(() => import('./views/AC/AC0400/AC0401.vue')),
  HR0101: defineAsyncComponent(() => import('./views/HR/HR0100/HR0101.vue')),
  HR0201: defineAsyncComponent(() => import('./views/HR/HR0200/HR0201.vue')),
  HR0301: defineAsyncComponent(() => import('./views/HR/HR0300/HR0301.vue')),
  PM0101: defineAsyncComponent(() => import('./views/PM/PM0100/PM0101.vue')),
  PM0201: defineAsyncComponent(() => import('./views/PM/PM0200/PM0201.vue')),
  PM0301: defineAsyncComponent(() => import('./views/PM/PM0300/PM0301.vue')),
  PU0101: defineAsyncComponent(() => import('./views/PU/PU0100/PU0101.vue')),
  PU0201: defineAsyncComponent(() => import('./views/PU/PU0200/PU0201.vue')),
  PU0301: defineAsyncComponent(() => import('./views/PU/PU0300/PU0301.vue')),
  PD0101: defineAsyncComponent(() => import('./views/PD/PD0100/PD0101.vue')),
  PD0201: defineAsyncComponent(() => import('./views/PD/PD0200/PD0201.vue')),
  PD0301: defineAsyncComponent(() => import('./views/PD/PD0300/PD0301.vue')),
}

function getTabComponent(tabId) {
  return screenComponents[tabId] ?? null
}
</script>

<style scoped>
.erp-layout {
  display: flex;
  flex-direction: column;
  height: 100vh;
  overflow: hidden;
}

.erp-body {
  display: flex;
  flex: 1;
  overflow: hidden;
}

.erp-main {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  background: #fff;
}

.erp-content {
  flex: 1;
  overflow: auto;
  padding: 10px;
  background: #f5f5f5;
}

.screen-content {
  background: #fff;
  height: 100%;
  padding: 16px;
  border: 1px solid #ddd;
  border-radius: 2px;
}
</style>
