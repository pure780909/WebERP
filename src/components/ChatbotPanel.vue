<template>
  <transition name="slide">
    <aside v-if="visible" class="chatbot-panel">
      <!-- 패널 헤더 -->
      <div class="chatbot-header">
        <span class="chatbot-title">💬 AI 어시스턴트</span>
        <div class="chatbot-header-actions">
          <button class="chatbot-btn" title="새 대화">+</button>
          <button class="chatbot-btn" @click="$emit('close')" title="닫기">✕</button>
        </div>
      </div>

      <!-- 메시지 영역 -->
      <div class="chatbot-messages" ref="messagesEl">
        <div
          v-for="msg in messages"
          :key="msg.id"
          class="message"
          :class="msg.role"
        >
          <div class="message-avatar">
            {{ msg.role === 'assistant' ? '🤖' : '👤' }}
          </div>
          <div class="message-content">
            <div class="message-text">{{ msg.content }}</div>
            <div class="message-time">{{ msg.time }}</div>
          </div>
        </div>

        <div v-if="isLoading" class="message assistant">
          <div class="message-avatar">🤖</div>
          <div class="message-content">
            <div class="typing-indicator">
              <span></span><span></span><span></span>
            </div>
          </div>
        </div>
      </div>

      <!-- 입력 영역 -->
      <div class="chatbot-input-area">
        <div class="input-wrapper">
          <textarea
            v-model="inputText"
            placeholder="질문을 입력하세요... (Shift+Enter 줄바꿈)"
            class="chatbot-textarea"
            rows="2"
            @keydown.enter.exact.prevent="sendMessage"
          ></textarea>
          <button
            class="send-btn"
            :disabled="!inputText.trim() || isLoading"
            @click="sendMessage"
          >
            ▶
          </button>
        </div>
        <div class="input-hint">Enter: 전송 · Shift+Enter: 줄바꿈</div>
      </div>
    </aside>
  </transition>
</template>

<script setup>
import { ref, nextTick } from 'vue'

defineProps({ visible: Boolean })
defineEmits(['close'])

const inputText = ref('')
const isLoading = ref(false)
const messagesEl = ref(null)

const messages = ref([
  {
    id: 1,
    role: 'assistant',
    content: '안녕하세요! ERP 시스템 관련 궁금한 점을 질문해 주세요.',
    time: new Date().toLocaleTimeString('ko-KR', { hour: '2-digit', minute: '2-digit' })
  }
])

async function sendMessage() {
  const text = inputText.value.trim()
  if (!text || isLoading.value) return

  messages.value.push({
    id: Date.now(),
    role: 'user',
    content: text,
    time: new Date().toLocaleTimeString('ko-KR', { hour: '2-digit', minute: '2-digit' })
  })
  inputText.value = ''
  isLoading.value = true

  await nextTick()
  scrollToBottom()

  // TODO: 실제 API 연동 시 여기에 fetch 호출
  setTimeout(() => {
    messages.value.push({
      id: Date.now() + 1,
      role: 'assistant',
      content: '네, 확인하겠습니다. 해당 기능에 대해 안내해 드리겠습니다.',
      time: new Date().toLocaleTimeString('ko-KR', { hour: '2-digit', minute: '2-digit' })
    })
    isLoading.value = false
    nextTick(() => scrollToBottom())
  }, 1000)
}

function scrollToBottom() {
  if (messagesEl.value) {
    messagesEl.value.scrollTop = messagesEl.value.scrollHeight
  }
}
</script>

<style scoped>
.chatbot-panel {
  width: 280px;
  min-width: 280px;
  background: #fff;
  border-left: 1px solid #d0d8e4;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  box-shadow: -2px 0 8px rgba(0,0,0,0.08);
}

.chatbot-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 12px;
  background: #1e3a5f;
  color: #fff;
  flex-shrink: 0;
}
.chatbot-title {
  font-size: 13px;
  font-weight: 600;
  color: #7ecbff;
}
.chatbot-header-actions {
  display: flex;
  gap: 4px;
}
.chatbot-btn {
  background: rgba(255,255,255,0.15);
  border: 1px solid rgba(255,255,255,0.25);
  color: #fff;
  width: 26px;
  height: 26px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 13px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.15s;
}
.chatbot-btn:hover {
  background: rgba(255,255,255,0.25);
}

.chatbot-messages {
  flex: 1;
  overflow-y: auto;
  padding: 12px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  background: #f8fafc;
}

.message {
  display: flex;
  gap: 8px;
  align-items: flex-start;
}
.message.user {
  flex-direction: row-reverse;
}
.message-avatar {
  font-size: 18px;
  flex-shrink: 0;
}
.message-content {
  max-width: 80%;
}
.message-text {
  padding: 8px 10px;
  border-radius: 8px;
  font-size: 12px;
  line-height: 1.5;
}
.message.assistant .message-text {
  background: #fff;
  border: 1px solid #e0e8f0;
  color: #333;
  border-radius: 2px 8px 8px 8px;
}
.message.user .message-text {
  background: #1e3a5f;
  color: #fff;
  border-radius: 8px 2px 8px 8px;
}
.message-time {
  font-size: 10px;
  color: #aaa;
  margin-top: 3px;
  text-align: right;
}
.message.assistant .message-time {
  text-align: left;
}

/* 타이핑 인디케이터 */
.typing-indicator {
  display: flex;
  gap: 4px;
  padding: 10px 14px;
  background: #fff;
  border: 1px solid #e0e8f0;
  border-radius: 2px 8px 8px 8px;
}
.typing-indicator span {
  width: 6px;
  height: 6px;
  background: #aaa;
  border-radius: 50%;
  animation: bounce 1.2s infinite;
}
.typing-indicator span:nth-child(2) { animation-delay: 0.2s; }
.typing-indicator span:nth-child(3) { animation-delay: 0.4s; }
@keyframes bounce {
  0%, 60%, 100% { transform: translateY(0); }
  30% { transform: translateY(-6px); }
}

/* 입력 영역 */
.chatbot-input-area {
  padding: 10px;
  border-top: 1px solid #e0e8f0;
  background: #fff;
  flex-shrink: 0;
}
.input-wrapper {
  display: flex;
  gap: 6px;
  align-items: flex-end;
}
.chatbot-textarea {
  flex: 1;
  border: 1px solid #c0d0e0;
  border-radius: 6px;
  padding: 7px 10px;
  font-size: 12px;
  font-family: inherit;
  resize: none;
  outline: none;
  transition: border-color 0.15s;
  line-height: 1.4;
}
.chatbot-textarea:focus {
  border-color: #2a4a73;
}
.send-btn {
  background: #1e3a5f;
  border: none;
  color: #fff;
  width: 34px;
  height: 34px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.15s;
  flex-shrink: 0;
}
.send-btn:hover:not(:disabled) {
  background: #2a4a73;
}
.send-btn:disabled {
  background: #b0bec8;
  cursor: not-allowed;
}
.input-hint {
  font-size: 10px;
  color: #aaa;
  margin-top: 4px;
  text-align: right;
}

/* 슬라이드 애니메이션 */
.slide-enter-active,
.slide-leave-active {
  transition: width 0.25s ease, min-width 0.25s ease;
}
.slide-enter-from,
.slide-leave-to {
  width: 0 !important;
  min-width: 0 !important;
}
</style>
