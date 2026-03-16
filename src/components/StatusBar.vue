<template>
  <div class="status-bar">
    <span class="status-item company">{{ info.company }}</span>
    <span class="status-sep">|</span>
    <span class="status-item">{{ info.fiscalYear }}</span>
    <span class="status-sep">|</span>
    <span class="status-item">{{ info.currentYear }}</span>
    <span class="status-spacer"></span>
    <span class="status-item user">{{ info.user }}</span>
    <span class="status-sep">|</span>
    <span class="status-item time">{{ currentTime }}</span>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

defineProps({ info: Object })

const currentTime = ref('')

function updateTime() {
  currentTime.value = new Date().toLocaleString('ko-KR', {
    year: 'numeric', month: '2-digit', day: '2-digit',
    hour: '2-digit', minute: '2-digit', second: '2-digit'
  })
}

let timer
onMounted(() => {
  updateTime()
  timer = setInterval(updateTime, 1000)
})
onUnmounted(() => clearInterval(timer))
</script>

<style scoped>
.status-bar {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 3px 10px;
  background: #1a2b3c;
  color: #7a9ec5;
  font-size: 11px;
  border-top: 1px solid #0d1e2c;
  flex-shrink: 0;
}
.status-item {
  white-space: nowrap;
}
.status-item.company {
  color: #7ecbff;
  font-weight: 600;
}
.status-item.user {
  color: #b8d4f0;
}
.status-item.time {
  color: #a0b8d0;
}
.status-sep {
  color: rgba(255,255,255,0.2);
}
.status-spacer {
  flex: 1;
}
</style>
