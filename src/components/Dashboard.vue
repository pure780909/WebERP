<template>
  <div class="dashboard">
    <h2 class="dash-title">대시보드</h2>

    <!-- 요약 카드 -->
    <div class="summary-cards">
      <div
        v-for="card in summaryCards"
        :key="card.id"
        class="summary-card"
        :style="{ borderTopColor: card.color }"
      >
        <div class="card-icon" :style="{ color: card.color }">{{ card.icon }}</div>
        <div class="card-body">
          <div class="card-label">{{ card.label }}</div>
          <div class="card-value">{{ card.value }}</div>
          <div class="card-sub" :class="card.trend">
            {{ card.trend === 'up' ? '▲' : '▼' }} {{ card.change }}
          </div>
        </div>
      </div>
    </div>

    <!-- 빠른 메뉴 -->
    <div class="quick-section">
      <h3 class="section-title">빠른 메뉴</h3>
      <div class="quick-menus">
        <button
          v-for="item in quickMenus"
          :key="item.id"
          class="quick-menu-btn"
        >
          <span class="qm-icon">{{ item.icon }}</span>
          <span class="qm-label">{{ item.label }}</span>
        </button>
      </div>
    </div>

    <!-- 최근 전표 -->
    <div class="recent-section">
      <h3 class="section-title">최근 전표</h3>
      <table class="recent-table">
        <thead>
          <tr>
            <th>일자</th>
            <th>번호</th>
            <th>구분</th>
            <th>계정과목</th>
            <th>적요</th>
            <th>차변</th>
            <th>대변</th>
            <th>상태</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="row in recentVouchers" :key="row.id">
            <td>{{ row.date }}</td>
            <td>{{ row.no }}</td>
            <td>{{ row.type }}</td>
            <td>{{ row.account }}</td>
            <td>{{ row.desc }}</td>
            <td class="num">{{ row.debit.toLocaleString() }}</td>
            <td class="num">{{ row.credit.toLocaleString() }}</td>
            <td><span class="status-badge" :class="row.status">{{ row.statusLabel }}</span></td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script setup>
const summaryCards = [
  { id: 1, icon: '📈', label: '이번달 매출',  value: '₩124,500,000', change: '12.5% 전월대비', color: '#2196f3', trend: 'up' },
  { id: 2, icon: '📉', label: '이번달 매입',  value: '₩89,200,000',  change: '3.2% 전월대비',  color: '#f44336', trend: 'down' },
  { id: 3, icon: '💰', label: '현금잔액',     value: '₩35,300,000',  change: '9.3% 전월대비',  color: '#4caf50', trend: 'up' },
  { id: 4, icon: '📋', label: '미결 전표',    value: '7건',           change: '전일대비 -2건',  color: '#ff9800', trend: 'down' },
]

const quickMenus = [
  { id: 1, icon: '📝', label: '일반전표입력' },
  { id: 2, icon: '🧾', label: '매입매출전표' },
  { id: 3, icon: '🔍', label: '전표조회' },
  { id: 4, icon: '📊', label: '합계잔액시산표' },
  { id: 5, icon: '💳', label: '자금일보' },
  { id: 6, icon: '👤', label: '급여관리' },
]

const recentVouchers = [
  { id: 1, date: '03/12', no: '00001', type: '출금', account: '보통예금', desc: '거래처 지급', debit: 10000, credit: 0, status: 'approved', statusLabel: '승인' },
  { id: 2, date: '03/12', no: '00002', type: '입금', account: '외상매출금', desc: '매출대금 수취', debit: 0, credit: 500000, status: 'approved', statusLabel: '승인' },
  { id: 3, date: '03/11', no: '00015', type: '대체', account: '급여', desc: '3월 급여 지급', debit: 3200000, credit: 0, status: 'pending', statusLabel: '미승인' },
  { id: 4, date: '03/11', no: '00014', type: '출금', account: '복리후생비', desc: '식대', debit: 150000, credit: 0, status: 'approved', statusLabel: '승인' },
]
</script>

<style scoped>
.dashboard {
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.dash-title {
  font-size: 16px;
  font-weight: 700;
  color: #1e3a5f;
  border-bottom: 2px solid #2a4a73;
  padding-bottom: 8px;
}

/* 요약 카드 */
.summary-cards {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
}
.summary-card {
  background: #fff;
  border: 1px solid #e0e8f0;
  border-top: 3px solid #2196f3;
  border-radius: 4px;
  padding: 14px;
  display: flex;
  gap: 12px;
  align-items: flex-start;
  box-shadow: 0 1px 4px rgba(0,0,0,0.06);
}
.card-icon {
  font-size: 24px;
}
.card-body {
  flex: 1;
}
.card-label {
  font-size: 11px;
  color: #888;
  margin-bottom: 4px;
}
.card-value {
  font-size: 16px;
  font-weight: 700;
  color: #1e3a5f;
  margin-bottom: 4px;
}
.card-sub {
  font-size: 11px;
}
.card-sub.up { color: #4caf50; }
.card-sub.down { color: #f44336; }

/* 빠른 메뉴 */
.section-title {
  font-size: 13px;
  font-weight: 700;
  color: #1e3a5f;
  margin-bottom: 10px;
  padding-left: 8px;
  border-left: 3px solid #2a4a73;
}
.quick-menus {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
.quick-menu-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 8px 14px;
  background: #fff;
  border: 1px solid #c0d0e0;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
  color: #1e3a5f;
  transition: all 0.15s;
  font-family: inherit;
}
.quick-menu-btn:hover {
  background: #e8f0fa;
  border-color: #2a4a73;
  box-shadow: 0 2px 6px rgba(30,58,95,0.12);
}
.qm-icon {
  font-size: 16px;
}

/* 최근 전표 테이블 */
.recent-table {
  width: 100%;
  border-collapse: collapse;
  background: #fff;
  font-size: 12px;
  box-shadow: 0 1px 4px rgba(0,0,0,0.06);
}
.recent-table th {
  background: #1e3a5f;
  color: #b8d4f0;
  padding: 7px 10px;
  text-align: left;
  font-weight: 600;
  font-size: 11px;
  white-space: nowrap;
}
.recent-table td {
  padding: 6px 10px;
  border-bottom: 1px solid #eef2f6;
  color: #333;
}
.recent-table tr:hover td {
  background: #f0f6ff;
}
.recent-table td.num {
  text-align: right;
  font-family: monospace;
}

.status-badge {
  display: inline-block;
  padding: 2px 8px;
  border-radius: 10px;
  font-size: 11px;
  font-weight: 600;
}
.status-badge.approved {
  background: #e8f5e9;
  color: #2e7d32;
}
.status-badge.pending {
  background: #fff8e1;
  color: #f57f17;
}
</style>
