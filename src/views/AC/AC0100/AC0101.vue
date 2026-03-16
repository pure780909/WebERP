<template>
  <div class="screen-wrap">

    <!-- ① 화면 타이틀 + 액션 버튼 -->
    <div class="screen-titlebar">
      <span class="screen-name">▶ 일반전표입력</span>
      <div class="action-buttons">
        <button v-for="b in actionBtns" :key="b.label"
          class="act-btn" :class="{ danger: b.danger }">
          {{ b.label }}<span v-if="b.drop"> ▾</span>
        </button>
      </div>
      <div class="side-controls">
        <div class="side-row">
          <label class="chk-label"><input type="checkbox" v-model="isClosed"> 마감</label>
          <label class="chk-label"><input type="checkbox" v-model="isGeneral"> 일반형전표</label>
        </div>
        <div class="side-row">
          <button class="ctrl-btn">공통</button>
          <button class="ctrl-btn approve">✔ 승인</button>
          <button class="ctrl-btn">연동</button>
        </div>
        <div class="side-row">
          <button class="ctrl-btn sm">공통</button>
          <button class="ctrl-btn sm">소공통</button>
          <button class="ctrl-btn sm">□공통</button>
          <button class="ctrl-btn sm">번호수정</button>
        </div>
      </div>
    </div>

    <!-- ② 조회 조건 -->
    <div class="cond-area">
      <div class="cond-row">
        <span class="cond-label">전표일자</span>
        <input class="inp w40" v-model="cond.year" maxlength="4"> 년
        <input class="inp w25" v-model="cond.month" maxlength="2"> 월
        <input class="inp w25" v-model="cond.day" maxlength="2"> 일
        <span class="cond-label ml">사업장</span>
        <input class="inp w80" v-model="cond.company">
        <button class="help-btn">?</button>
        <span class="cond-label ml">수정전표번호</span>
        <input class="inp w70" v-model="cond.revNo">
        <span class="cond-label ml red">작성자(조회용)</span>
        <input class="inp w60" v-model="cond.writer">
        <button class="help-btn">?</button>
      </div>
      <div class="cond-row">
        <span class="cond-label">발생주체</span>
        <input class="inp w30" v-model="cond.orgCode">
        <input class="inp w50" v-model="cond.orgName" placeholder="전체">
        <span class="cond-label ml">연동구분</span>
        <input class="inp w30" v-model="cond.linkCode">
        <input class="inp w50" v-model="cond.linkName" placeholder="전체">
        <span class="cond-label ml">전표상태</span>
        <input class="inp w30" v-model="cond.statusCode">
        <input class="inp w50" v-model="cond.statusName" placeholder="전체">
        <span class="cond-label ml">적요</span>
        <input class="inp w140" v-model="cond.remark">
      </div>
      <div class="cond-row">
        <span class="cond-label">현금잔액</span>
        <input class="inp w90 text-right red" :value="cashBalance.toLocaleString()" readonly>
        <span class="cond-label ml">대차차액</span>
        <input class="inp w90 text-right" :value="diffBalance.toLocaleString()" readonly>
      </div>
    </div>

    <!-- ③ 상단 그리드 -->
    <div class="grid-wrap upper-grid">
      <table class="erp-grid">
        <colgroup>
          <col style="width:26px">
          <col style="width:26px">
          <col style="width:52px">
          <col style="width:38px">
          <col style="width:44px">
          <col style="width:130px">
          <col style="width:44px">
          <col style="width:150px">
          <col style="width:52px">
          <col>
          <col style="width:88px">
          <col style="width:88px">
          <col style="width:52px">
          <col style="width:60px">
          <col style="width:60px">
        </colgroup>
        <thead>
          <tr>
            <th><input type="checkbox" @change="toggleAll"></th>
            <th>일</th><th>번호</th><th>구분</th><th>코드</th>
            <th>계정과목</th><th>코드</th><th>거래처명</th><th>번호</th>
            <th>적요</th><th>차변</th><th>대변</th>
            <th>전표상태</th><th>작성자</th><th>전자결재</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(row, idx) in upperRows" :key="idx"
            :class="{ selected: selectedRow === idx, 'new-row': row.isNew }"
            @click="selectRow(idx)">
            <td class="center"><input type="checkbox" v-model="row.checked"></td>
            <td class="center">{{ row.day }}</td>
            <td class="center">{{ row.no }}</td>
            <td class="center">{{ row.type }}</td>
            <td class="center" :class="{ 'code-active': selectedRow === idx && idx === 0 }">
              <input class="grid-inp center" v-model="row.code" maxlength="4">
            </td>
            <td>
              <span class="account-parts">
                <span v-for="p in row.accountParts" :key="p" class="ap">{{ p }}</span>
              </span>
            </td>
            <td class="center"><input class="grid-inp center" v-model="row.trCode"></td>
            <td><input class="grid-inp" v-model="row.trName"></td>
            <td class="center"><input class="grid-inp center" v-model="row.trNo"></td>
            <td><input class="grid-inp" v-model="row.remark"></td>
            <td class="right"><span v-if="row.debit">{{ row.debit.toLocaleString() }}</span></td>
            <td class="right"><span v-if="row.credit">{{ row.credit.toLocaleString() }}</span></td>
            <td class="center status-approve">{{ row.status }}</td>
            <td class="center">{{ row.writer }}</td>
            <td class="center">{{ row.elec }}</td>
          </tr>
          <tr class="empty-row" @click="addRow"><td colspan="15"></td></tr>
        </tbody>
      </table>
      <div class="grid-sum">
        <span class="sum-label">합계</span>
        <span class="sum-filler"></span>
        <span class="sum-value">{{ totalDebit.toLocaleString() }}</span>
        <span class="sum-value">{{ totalCredit.toLocaleString() }}</span>
        <span class="sum-tail"></span>
      </div>
    </div>

    <!-- ④ 하단 부가정보 -->
    <div class="sub-info">
      <div class="sub-row">
        <span class="cond-label">카드등사용여부</span>
        <input class="inp w100" v-model="sub.cardYn">
        <span class="cond-label ml">명세서제출구분</span>
        <input class="inp w100" v-model="sub.statementYn">
        <span class="cond-label ml">부서/사원</span>
        <input class="inp w80" v-model="sub.dept">
        <button class="help-btn">?</button>
      </div>
      <div class="sub-row">
        <span class="cond-label">프로젝트</span>
        <input class="inp w110" v-model="sub.project">
        <button class="help-btn">?</button>
        <span class="cond-label ml">자금항목</span>
        <input class="inp w110" v-model="sub.fundItem">
        <button class="help-btn">?</button>
        <span class="cond-label ml">승인자</span>
        <input class="inp w70" v-model="sub.approver">
        <span class="cond-label ml">결재상태</span>
        <input class="inp w60 bg-gray" v-model="sub.approveStatus">
      </div>
    </div>

    <!-- ⑤ 하단 탭 -->
    <div class="bottom-tabs">
      <div class="tab-list">
        <button v-for="tab in bottomTabs" :key="tab.id"
          class="btab" :class="{ active: activeBottomTab === tab.id }"
          @click="activeBottomTab = tab.id">
          {{ tab.label }}
        </button>
      </div>
    </div>

    <!-- ⑥ 탭 컨텐츠 -->
    <div class="lower-panel">

      <!-- 전표 탭 -->
      <div v-if="activeBottomTab === 'voucher'" class="grid-wrap lower-grid">
        <table class="erp-grid">
          <colgroup>
            <col style="width:32px"><col style="width:32px">
            <col style="width:38px"><col style="width:44px">
            <col style="width:100px"><col style="width:44px">
            <col style="width:90px"><col style="width:38px">
            <col style="width:78px"><col style="width:38px">
            <col style="width:78px"><col style="width:38px">
            <col style="width:78px">
            <col style="width:82px"><col style="width:82px">
            <col style="width:34px"><col style="width:78px">
          </colgroup>
          <thead>
            <tr>
              <th>반제</th><th>연동</th><th>구분</th><th>코드</th>
              <th>계정과목</th><th>번호</th><th>적요</th>
              <th>코드</th><th>부서/사원</th>
              <th>코드</th><th>프로젝트</th>
              <th>코드</th><th>사업장</th>
              <th>차변</th><th>대변</th>
              <th>코드</th><th>자금항목</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(row, idx) in lowerRows" :key="idx"
              :class="{ selected: selectedLower === idx }"
              @click="selectedLower = idx">
              <td class="center">{{ row.cancel }}</td>
              <td class="center">{{ row.link }}</td>
              <td class="center">{{ row.type }}</td>
              <td class="center code-cell">{{ row.code }}</td>
              <td>
                <span class="account-parts">
                  <span v-for="p in row.accountParts" :key="p" class="ap">{{ p }}</span>
                </span>
              </td>
              <td class="center">{{ row.no }}</td>
              <td>{{ row.remark }}</td>
              <td class="center">{{ row.deptCode }}</td>
              <td>{{ row.dept }}</td>
              <td class="center">{{ row.projCode }}</td>
              <td>{{ row.proj }}</td>
              <td class="center">{{ row.compCode }}</td>
              <td>{{ row.company }}</td>
              <td class="right">{{ row.debit ? row.debit.toLocaleString() : '' }}</td>
              <td class="right">{{ row.credit ? row.credit.toLocaleString() : '' }}</td>
              <td class="center">{{ row.fundCode }}</td>
              <td>{{ row.fundItem }}</td>
            </tr>
          </tbody>
        </table>
        <div class="grid-sum">
          <span class="sum-label">합계</span>
          <span class="sum-filler"></span>
          <span class="sum-value">{{ lowerDebit.toLocaleString() }}</span>
          <span class="sum-value">{{ lowerCredit.toLocaleString() }}</span>
          <span class="sum-tail"></span>
        </div>
      </div>

      <!-- 거래처등록 탭 -->
      <div v-else-if="activeBottomTab === 'trade'" class="trade-panel">
        <!-- 좌측: 거래처 목록 -->
        <div class="trade-left">
          <table class="erp-grid">
            <colgroup>
              <col style="width:70px">
              <col>
            </colgroup>
            <thead>
              <tr><th>코드</th><th>거래처</th></tr>
            </thead>
            <tbody>
              <tr v-for="(row, idx) in tradeRows" :key="idx"
                :class="{ selected: selectedTrade === idx }"
                @click="selectedTrade = idx">
                <td class="center">{{ row.code }}</td>
                <td>{{ row.name }}</td>
              </tr>
              <tr class="empty-row"><td colspan="2"></td></tr>
            </tbody>
          </table>
        </div>
        <!-- 우측: 거래처 정보 -->
        <div class="trade-right">
          <div class="trade-form">
            <div class="tf-row">
              <span class="tf-label">거래처구분</span>
              <select class="inp w90"><option></option><option>법인</option><option>개인</option></select>
              <span class="tf-label ml">거래처유형</span>
              <select class="inp w90"><option></option><option>매출처</option><option>매입처</option></select>
              <span class="tf-label ml">사업자등록번호</span>
              <input class="inp w120" v-model="tradeForm.bizNo">
            </div>
            <div class="tf-row">
              <span class="tf-label">대표자성명</span>
              <input class="inp w120" v-model="tradeForm.ceo">
              <span class="tf-label ml">주민번호</span>
              <input class="inp w120" v-model="tradeForm.ssn">
            </div>
            <div class="tf-row">
              <span class="tf-label">주민기재분</span>
              <input class="inp w80" v-model="tradeForm.ssnYn">
              <span class="tf-label ml">전화번호</span>
              <input class="inp w60" v-model="tradeForm.tel1"> -
              <input class="inp w50" v-model="tradeForm.tel2"> -
              <input class="inp w60" v-model="tradeForm.tel3">
            </div>
            <div class="tf-row">
              <span class="tf-label">업&nbsp;&nbsp;&nbsp;태</span>
              <input class="inp w120" v-model="tradeForm.bizType">
              <span class="tf-label ml">종&nbsp;&nbsp;&nbsp;목</span>
              <input class="inp w120" v-model="tradeForm.bizItem">
            </div>
            <div class="tf-row">
              <span class="tf-label">주&nbsp;&nbsp;&nbsp;소</span>
              <input class="inp w200" v-model="tradeForm.addr">
              <button class="help-btn">?</button>
            </div>
          </div>
        </div>
      </div>

      <!-- 적요등록 탭 -->
      <div v-else-if="activeBottomTab === 'remark'" class="remark-panel">
        <table class="erp-grid remark-grid">
          <colgroup>
            <col style="width:34px"><col style="width:46%">
            <col style="width:34px"><col>
          </colgroup>
          <tbody>
            <tr v-for="n in 6" :key="n">
              <td class="center remark-no">{{ n }}</td>
              <td><input class="grid-inp" v-model="remarkList[n-1]"></td>
              <td class="center remark-no">{{ n + 6 }}</td>
              <td><input class="grid-inp" v-model="remarkList[n+5]"></td>
            </tr>
          </tbody>
        </table>
      </div>

      <!-- 메모 탭 -->
      <div v-else-if="activeBottomTab === 'memo'" class="memo-panel">
        <div v-for="(m, idx) in memoList" :key="idx" class="memo-col">
          <div class="memo-title">{{ m.title }}</div>
          <textarea class="memo-area" v-model="m.content"></textarea>
        </div>
      </div>

      <!-- 관리항목 탭 -->
      <div v-else-if="activeBottomTab === 'manage'" class="grid-wrap lower-grid">
        <table class="erp-grid">
          <colgroup>
            <col style="width:60px">
            <col style="width:160px">
            <col style="width:100px">
            <col>
          </colgroup>
          <thead>
            <tr>
              <th>코드</th><th>관리항목명</th><th>내역코드</th><th>내역명</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(row, idx) in manageRows" :key="idx"
              :class="{ selected: selectedManage === idx }"
              @click="selectedManage = idx">
              <td class="center code-cell">{{ row.code }}</td>
              <td>{{ row.name }}</td>
              <td class="center"><input class="grid-inp center" v-model="row.detailCode"></td>
              <td><input class="grid-inp" v-model="row.detailName"></td>
            </tr>
            <tr class="empty-row"><td colspan="4"></td></tr>
          </tbody>
        </table>
      </div>

    </div>

  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const actionBtns = [
  { label: '복사[F4]',         drop: true  },
  { label: '검색[F6]',         drop: true  },
  { label: '카드매출[F7]',     drop: false },
  { label: '번호수정[S+F7]',   drop: false },
  { label: '삭제데이터[C+F5]', drop: true, danger: true },
  { label: '전표삽입[C+F9]',   drop: false },
  { label: '품의등록',         drop: false },
  { label: '기타',             drop: true  },
]

const isClosed  = ref(false)
const isGeneral = ref(false)

const cond = ref({
  year: '2022', month: '03', day: '12',
  company: '당산사업장', revNo: '', writer: '이재윤',
  orgCode: '', orgName: '', linkCode: '', linkName: '',
  statusCode: '', statusName: '', remark: ''
})
const cashBalance = ref(-10000)
const diffBalance = ref(0)

const selectedRow = ref(0)
const upperRows = ref([
  {
    checked: false, day: 12, no: '00001', type: '출금',
    code: '0103', accountParts: ['보','통','예','금'],
    trCode: '', trName: '거래처', trNo: '', remark: '',
    debit: 10000, credit: 0, status: '승인', writer: '이재윤', elec: '', isNew: false
  },
  {
    checked: false, day: 12, no: '', type: '출금',
    code: '0103', accountParts: ['보','통','예','금'],
    trCode: '', trName: '', trNo: '', remark: '',
    debit: 0, credit: 0, status: '승인', writer: '이재윤', elec: '', isNew: false
  },
])

function selectRow(idx) { selectedRow.value = idx }
function toggleAll(e)   { upperRows.value.forEach(r => r.checked = e.target.checked) }
function addRow() {
  upperRows.value.push({
    checked: false, day: Number(cond.value.day), no: '', type: '',
    code: '', accountParts: [], trCode: '', trName: '', trNo: '', remark: '',
    debit: 0, credit: 0, status: '', writer: cond.value.writer, elec: '', isNew: true
  })
  selectedRow.value = upperRows.value.length - 1
}

const totalDebit  = computed(() => upperRows.value.reduce((s, r) => s + (r.debit  || 0), 0))
const totalCredit = computed(() => upperRows.value.reduce((s, r) => s + (r.credit || 0), 0))

const sub = ref({
  cardYn: '', statementYn: '', dept: '',
  project: '', fundItem: '', approver: '이재윤', approveStatus: ''
})

const bottomTabs = [
  { id: 'voucher', label: '전표' },
  { id: 'trade',   label: '거래처등록' },
  { id: 'remark',  label: '적요등록' },
  { id: 'memo',    label: '메모' },
  { id: 'manage',  label: '관리항목' },
]
const activeBottomTab = ref('voucher')

const selectedLower = ref(0)
const lowerRows = ref([
  {
    cancel: '', link: '', type: '출금', code: '0103',
    accountParts: ['보','통','예','금'], no: '', remark: '',
    deptCode: '', dept: '', projCode: '', proj: '',
    compCode: '0100', company: '당산사업장',
    debit: 10000, credit: 0, fundCode: '', fundItem: ''
  },
  {
    cancel: '', link: '', type: '출금', code: '0101',
    accountParts: ['현','금'], no: '', remark: '',
    deptCode: '', dept: '', projCode: '', proj: '',
    compCode: '0100', company: '당산사업장',
    debit: 0, credit: 10000, fundCode: '', fundItem: ''
  },
])

const lowerDebit  = computed(() => lowerRows.value.reduce((s, r) => s + (r.debit  || 0), 0))
const lowerCredit = computed(() => lowerRows.value.reduce((s, r) => s + (r.credit || 0), 0))

// ── 거래처등록 탭 ──────────────────────────────────────
const selectedTrade = ref(null)
const tradeRows = ref([])
const tradeForm = ref({
  bizNo: '', ceo: '', ssn: '', ssnYn: '',
  tel1: '', tel2: '', tel3: '',
  bizType: '', bizItem: '', addr: ''
})

// ── 적요등록 탭 ──────────────────────────────────────
const remarkList = ref([
  '보통예금 현금입금', '보통예금 현금인출',
  '', '', '', '',
  '', '', '', '', '', ''
])

// ── 메모 탭 ──────────────────────────────────────────
const memoList = ref([
  { title: '메모 타이틀1', content: '5456' },
  { title: '메모 타이틀2', content: '11121' },
  { title: '메모 타이틀3', content: '12122323' },
])

// ── 관리항목 탭 ───────────────────────────────────────
const selectedManage = ref(0)
const manageRows = ref([
  { code: 'N03', name: '자금예정일자', detailCode: '', detailName: '' },
  { code: 'M06', name: '사용자정의4',  detailCode: '', detailName: '' },
])
</script>

<style scoped>
.screen-wrap {
  display: flex;
  flex-direction: column;
  height: 100%;
  background: #fff;
  font-size: 12px;
  color: #222;
  overflow: hidden;
}

/* 타이틀바 */
.screen-titlebar {
  display: flex;
  align-items: flex-start;
  gap: 6px;
  padding: 4px 6px;
  background: #f0f3f7;
  border-bottom: 1px solid #c8d4e0;
  flex-shrink: 0;
}
.screen-name {
  font-size: 13px;
  font-weight: 700;
  color: #1e3a5f;
  white-space: nowrap;
  padding-top: 4px;
  min-width: 120px;
}
.action-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 2px;
  flex: 1;
  padding-top: 2px;
}
.act-btn {
  padding: 2px 8px;
  background: #e8eef5;
  border: 1px solid #a8bcd0;
  border-radius: 2px;
  cursor: pointer;
  font-size: 11px;
  color: #1e3a5f;
  white-space: nowrap;
}
.act-btn:hover { background: #d0dcea; }
.act-btn.danger { color: #c00; border-color: #e8a0a0; background: #fdf0f0; }
.side-controls { display: flex; flex-direction: column; gap: 2px; min-width: 200px; }
.side-row { display: flex; align-items: center; gap: 3px; justify-content: flex-end; }
.chk-label { display: flex; align-items: center; gap: 3px; font-size: 11px; cursor: pointer; }
.ctrl-btn {
  padding: 2px 8px;
  background: #e0e8f2;
  border: 1px solid #a0b8d0;
  border-radius: 2px;
  cursor: pointer;
  font-size: 11px;
  color: #1e3a5f;
  font-family: inherit;
}
.ctrl-btn.approve { background: #e8f4e8; border-color: #7abf7a; color: #1a6b1a; font-weight: 700; }
.ctrl-btn.sm { font-size: 10px; padding: 1px 5px; }

/* 조회 조건 */
.cond-area {
  padding: 3px 6px;
  background: #f7f9fc;
  border-bottom: 1px solid #d0dae6;
  flex-shrink: 0;
}
.cond-row { display: flex; align-items: center; gap: 3px; height: 22px; }
.cond-label { font-size: 11px; color: #333; white-space: nowrap; padding: 0 2px; }
.cond-label.ml  { margin-left: 6px; }
.cond-label.red { color: #c00; font-weight: 700; }

.inp {
  height: 18px;
  border: 1px solid #b0c0d0;
  padding: 0 3px;
  font-size: 11px;
  font-family: inherit;
  background: #fff;
  outline: none;
}
.inp:focus { border-color: #4a7abf; background: #f0f6ff; }
.inp.text-right { text-align: right; }
.inp.red        { color: #c00; }
.inp.bg-gray    { background: #e8eef5; }
.w25  { width: 25px; }
.w30  { width: 30px; }
.w40  { width: 40px; }
.w50  { width: 50px; }
.w60  { width: 60px; }
.w70  { width: 70px; }
.w80  { width: 80px; }
.w90  { width: 90px; }
.w100 { width: 100px; }
.w110 { width: 110px; }
.w140 { width: 140px; }

.help-btn {
  width: 18px; height: 18px;
  background: #d8e8f8; border: 1px solid #a0bcd8;
  border-radius: 2px; font-size: 10px; cursor: pointer;
  color: #1e3a5f; display: flex; align-items: center; justify-content: center; flex-shrink: 0;
}

/* 그리드 */
.grid-wrap { overflow-x: auto; overflow-y: auto; border-bottom: 1px solid #c0cdd8; }
.upper-grid { flex: 2; min-height: 100px; max-height: 240px; }
.lower-grid { flex: 1; min-height: 80px; max-height: 160px; }

.erp-grid {
  width: 100%;
  border-collapse: collapse;
  font-size: 11px;
  table-layout: fixed;
  min-width: 900px;
}
.erp-grid thead tr {
  background: linear-gradient(180deg, #3a6694 0%, #2c527a 100%);
  color: #e8f0f8;
  position: sticky;
  top: 0;
  z-index: 2;
}
.erp-grid th {
  padding: 3px 3px;
  border-right: 1px solid #4a7aa8;
  border-bottom: 2px solid #1a3a5a;
  font-size: 11px;
  font-weight: 600;
  text-align: center;
  white-space: nowrap;
  overflow: hidden;
}
.erp-grid td {
  padding: 1px 3px;
  border-right: 1px solid #dde5ee;
  border-bottom: 1px solid #e8ecf2;
  height: 20px;
  overflow: hidden;
  white-space: nowrap;
}
.erp-grid tbody tr:nth-child(even) td { background: #fafbfe; }
.erp-grid tbody tr:hover td { background: #eef4fc; }
.erp-grid tbody tr.selected td { background: #c4d9f0 !important; }
.erp-grid tbody tr.empty-row td { height: 20px; background: #fafbfc; cursor: pointer; }
.erp-grid tbody tr.new-row td { background: #fffde8; }

.code-active { background: #1e5fa8 !important; }
.code-active input { background: transparent !important; color: #fff !important; }
.code-cell { font-weight: 600; }

.status-approve { color: #c00; font-weight: 700; }
.right  { text-align: right; }
.center { text-align: center; }

.account-parts { display: flex; gap: 2px; }
.ap { display: inline-block; min-width: 12px; text-align: center; }

.grid-inp {
  width: 100%; height: 18px;
  border: none; background: transparent;
  font-size: 11px; font-family: inherit;
  padding: 0 2px; outline: none;
}
.grid-inp:focus { background: #ddeeff; border: 1px solid #5588cc; }
.grid-inp.center { text-align: center; }

/* 합계 행 */
.grid-sum {
  display: flex;
  align-items: center;
  background: #dce6f0;
  border-top: 2px solid #a8bccc;
  padding: 2px 0;
  font-size: 11px;
  font-weight: 700;
  color: #1e3a5f;
  min-width: 900px;
}
.sum-label {
  width: 340px;
  text-align: center;
  border-right: 1px solid #b0bcc8;
  padding: 0 4px;
}
.sum-filler { flex: 1; border-right: 1px solid #b0bcc8; }
.sum-value {
  width: 88px;
  text-align: right;
  padding: 0 6px;
  border-right: 1px solid #b0bcc8;
  font-family: monospace;
}
.sum-tail { flex: 1; }

/* 하단 부가정보 */
.sub-info {
  padding: 3px 6px;
  background: #f7f9fc;
  border-top: 1px solid #d0dae6;
  border-bottom: 1px solid #d0dae6;
  flex-shrink: 0;
}
.sub-row { display: flex; align-items: center; gap: 3px; height: 22px; }

/* 하단 탭 */
.bottom-tabs {
  background: #e4eaf2;
  border-bottom: 2px solid #2c527a;
  flex-shrink: 0;
}
.tab-list { display: flex; gap: 1px; padding: 3px 6px 0; }
.btab {
  padding: 3px 16px;
  background: #d0daea;
  border: 1px solid #a8bcd0;
  border-bottom: none;
  border-radius: 3px 3px 0 0;
  cursor: pointer;
  font-size: 11px;
  color: #3a5a7a;
  font-family: inherit;
}
.btab:hover  { background: #c0d0e4; }
.btab.active {
  background: #fff;
  color: #1e3a5f;
  font-weight: 700;
  border-color: #2c527a;
  border-bottom-color: #fff;
}

/* 하단 패널 공통 */
.lower-panel {
  flex: 1;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}
.lower-grid {
  flex: 1;
  min-height: 80px;
  overflow: auto;
}

/* ── 거래처등록 탭 ── */
.trade-panel {
  display: flex;
  flex: 1;
  overflow: hidden;
  border-top: 1px solid #d0dae6;
}
.trade-left {
  width: 320px;
  min-width: 180px;
  border-right: 1px solid #c8d4e0;
  overflow: auto;
}
.trade-right {
  flex: 1;
  overflow: auto;
  padding: 8px 12px;
  background: #fafbfc;
}
.trade-form { display: flex; flex-direction: column; gap: 4px; }
.tf-row { display: flex; align-items: center; gap: 4px; height: 22px; }
.tf-label { font-size: 11px; color: #333; white-space: nowrap; min-width: 70px; text-align: right; padding-right: 4px; }
.tf-label.ml { margin-left: 10px; }
.w120 { width: 120px; }
.w200 { width: 200px; }

/* ── 적요등록 탭 ── */
.remark-panel {
  flex: 1;
  overflow: auto;
  border-top: 1px solid #d0dae6;
}
.remark-grid { min-width: 400px; }
.remark-no {
  background: #e8f0f8;
  font-weight: 700;
  color: #1e3a5f;
  border-right: 2px solid #b0c8e0 !important;
}

/* ── 메모 탭 ── */
.memo-panel {
  display: flex;
  flex: 1;
  gap: 0;
  overflow: hidden;
  border-top: 1px solid #d0dae6;
}
.memo-col {
  flex: 1;
  display: flex;
  flex-direction: column;
  border-right: 1px solid #d0dae6;
}
.memo-col:last-child { border-right: none; }
.memo-title {
  padding: 4px 8px;
  background: #2c527a;
  color: #e8f0f8;
  font-size: 11px;
  font-weight: 600;
  text-align: center;
  border-bottom: 1px solid #1a3a5a;
}
.memo-area {
  flex: 1;
  resize: none;
  border: none;
  padding: 6px 8px;
  font-size: 12px;
  font-family: 'Malgun Gothic', sans-serif;
  outline: none;
  background: #fff;
}
.memo-area:focus { background: #f0f6ff; }
</style>
