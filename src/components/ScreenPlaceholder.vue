<template>
  <div class="screen-placeholder">
    <div class="placeholder-header">
      <span class="screen-code">{{ code }}</span>
      <h2 class="screen-title">{{ title }}</h2>
      <span class="screen-module">{{ module }}</span>
    </div>
    <div class="placeholder-body">
      <div class="placeholder-icon">🚧</div>
      <p class="placeholder-msg">개발 예정 화면입니다.</p>
      <p class="placeholder-sub">{{ code }} · {{ title }}</p>
    </div>
  </div>
</template>

<script setup>
defineProps({
  code:   { type: String, required: true },
  title:  { type: String, required: true },
  module: { type: String, default: '' }
})
</script>

<style scoped>
.screen-placeholder {
  display: flex;
  flex-direction: column;
  height: 100%;
  background: #fff;
  border: 1px solid #dde4ee;
  border-radius: 2px;
}
.placeholder-header {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 16px;
  background: #1e3a5f;
  color: #fff;
  border-bottom: 2px solid #2a6099;
}
.screen-code {
  font-size: 11px;
  background: rgba(255,255,255,0.15);
  padding: 2px 8px;
  border-radius: 10px;
  color: #7ecbff;
  font-weight: 700;
  letter-spacing: 1px;
}
.screen-title {
  font-size: 14px;
  font-weight: 700;
  flex: 1;
}
.screen-module {
  font-size: 11px;
  color: #7a9ec5;
}
.placeholder-body {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 10px;
  color: #999;
}
.placeholder-icon {
  font-size: 48px;
}
.placeholder-msg {
  font-size: 16px;
  color: #777;
  font-weight: 600;
}
.placeholder-sub {
  font-size: 12px;
  color: #bbb;
}
</style>
